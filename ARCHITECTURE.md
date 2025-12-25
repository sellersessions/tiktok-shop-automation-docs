# Architecture: Code Patterns & Technical Design

**Date:** 2025-12-25
**Purpose:** Define agent architecture, code patterns, and implementation structure
**Based On:** Agent 10 (Workshop Launch Manager) proven pattern
**Status:** Ready for implementation

---

## Overview

The Crafty Kit Dashboard Agent will follow the same pattern as **Agent 10** (WordPress + ConvertKit automation):

1. **Persistent Browser Manager** - Maintains login sessions across multiple automation runs
2. **Data Extractors** - Platform-specific extraction modules (TikTok, QuickBooks, Amazon CSV)
3. **Data Assembler** - Combines data from all sources with calculations
4. **Output Formatter** - Exports to destination (Sheets, Notion, etc.)

---

## Directory Structure

```
Sub-Agents/Agent-XX-Crafty-Kit-Dashboard/
├── README.md                          # Agent overview & setup
├── requirements.txt                   # Python dependencies
├── config/
│   ├── __init__.py
│   ├── settings.py                    # Configuration (URLs, folder paths, etc.)
│   └── secrets.example.env            # Template for credentials
├── scripts/
│   ├── persistent_browser_manager.py  # (Adapted from Agent 10)
│   ├── agent_automation.py            # Main orchestration
│   ├── extractors/
│   │   ├── __init__.py
│   │   ├── tiktok_shop_extractor.py
│   │   ├── quickbooks_extractor.py
│   │   └── amazon_csv_parser.py
│   ├── assembler/
│   │   ├── __init__.py
│   │   ├── dashboard_assembler.py     # Combine all sources
│   │   └── calculations.py            # CM3%, margins, etc.
│   └── output/
│       ├── __init__.py
│       ├── google_sheets_output.py
│       ├── notion_output.py
│       └── csv_output.py
└── tests/
    ├── test_extractors.py
    ├── test_assembler.py
    └── test_integration.py
```

---

## Core Components

### 1. Persistent Browser Manager

**File:** `persistent_browser_manager.py` (Adapted from Agent 10)

#### Purpose
- Maintain separate browser profiles for each platform
- Store cookies, session tokens, 2FA state locally
- Reuse sessions across automation runs (no re-login needed each time)

#### Key Classes

```python
class PersistentBrowserManager:
    """
    Manages persistent browser profiles for TikTok, QuickBooks, Amazon (if direct).

    Each platform has its own profile directory:
    - ~/.playwright-profiles/tiktok_shop/
    - ~/.playwright-profiles/quickbooks_craftykit/
    - ~/.playwright-profiles/amazon_seller_central/ (if direct approach)
    """

    def __init__(self, profiles_dir='~/.playwright-profiles'):
        self.profiles_dir = profiles_dir
        self.browsers = {}
        self.contexts = {}
        self.profiles = {
            'tiktok': {'name': 'tiktok_shop', 'url': 'https://seller.tiktokshop.com'},
            'quickbooks': {'name': 'quickbooks_craftykit', 'url': 'https://quickbooks.intuit.com'},
        }

    def get_or_create_profile(self, platform_name):
        """
        Get existing profile or create new one.
        First run: Prompts user for login
        Subsequent runs: Reuses stored session
        """
        profile_path = os.path.join(self.profiles_dir, platform_name)
        if not os.path.exists(profile_path):
            return self._create_new_profile(platform_name)
        return profile_path

    def launch_browser(self, platform_name):
        """
        Launch browser with persistent profile.
        Returns page object ready for automation.
        """
        profile_path = self.get_or_create_profile(platform_name)
        browser = playwright.chromium.launch_persistent_context(
            user_data_dir=profile_path,
            headless=False  # Show browser so user can see what's happening
        )
        context = browser.new_context()
        page = context.new_page()
        return page, browser, context

    def close_all(self):
        """Close all browser instances after automation complete"""
        for context in self.contexts.values():
            context.close()
        for browser in self.browsers.values():
            browser.close()
```

#### Usage Example

```python
# First time - user logs in manually
manager = PersistentBrowserManager()
page, browser, context = manager.launch_browser('tiktok')
# Browser opens, user sees TikTok login page
# User logs in manually, 2FA verification complete
# Session saved to ~/.playwright-profiles/tiktok_shop/

# Second time - reuses saved session (no login needed)
manager = PersistentBrowserManager()
page, browser, context = manager.launch_browser('tiktok')
# Browser opens directly to TikTok dashboard (already logged in!)
```

---

### 2. Data Extractors

**Location:** `scripts/extractors/`

Each platform has its own extractor module that inherits from a base class.

#### Base Extractor Class

```python
from abc import ABC, abstractmethod

class BaseExtractor(ABC):
    """
    Base class for all platform extractors.
    Defines interface that all extractors must implement.
    """

    def __init__(self, page):
        """page: Playwright page object (already logged in)"""
        self.page = page

    @abstractmethod
    def extract_data(self, **kwargs):
        """
        Extract data from platform.
        Must be implemented by subclass.
        """
        pass

    def _wait_for_element(self, selector, timeout=5000):
        """Helper: Wait for element to appear"""
        try:
            self.page.wait_for_selector(selector, timeout=timeout)
            return True
        except:
            return False

    def _extract_text(self, selector):
        """Helper: Extract text from element"""
        element = self.page.query_selector(selector)
        return element.text_content() if element else None

    def _extract_table_data(self, table_selector):
        """Helper: Extract all rows from table"""
        rows = []
        table = self.page.query_selector(table_selector)
        if not table:
            return rows

        for row in table.query_selector_all('tbody tr'):
            cells = [cell.text_content() for cell in row.query_selector_all('td')]
            rows.append(cells)
        return rows
```

#### TikTok Shop Extractor

```python
class TikTokShopExtractor(BaseExtractor):
    """
    Extract data from TikTok Shop dashboard.
    Handles: monthly performance, daily sales, affiliate metrics, ad performance.
    """

    def extract_data(self, data_type='all', month=None):
        """
        Extract specified data type from TikTok.

        data_type options:
        - 'monthly': Monthly performance metrics
        - 'daily': Daily sales by SKU
        - 'affiliates': Affiliate performance
        - 'ads': Ad campaign performance
        - 'all': All of above
        """
        results = {}

        if data_type in ['monthly', 'all']:
            results['monthly'] = self._extract_monthly_performance(month)

        if data_type in ['daily', 'all']:
            results['daily'] = self._extract_daily_sales()

        if data_type in ['affiliates', 'all']:
            results['affiliates'] = self._extract_affiliate_metrics()

        if data_type in ['ads', 'all']:
            results['ads'] = self._extract_ad_performance()

        return results

    def _extract_monthly_performance(self, month=None):
        """
        Navigate to Performance → Monthly view.
        Extract: GMV, COGS, CM3%, ad spend.
        """
        # Navigate to monthly view if not already there
        if self.page.url not in ['performance', 'monthly']:
            self.page.click('a:has-text("Performance")')
            self.page.click('button:has-text("Monthly")')

        # Wait for table to load
        if not self._wait_for_element('.metrics-table'):
            return None

        # Extract rows from metrics table
        rows = self._extract_table_data('.metrics-table')

        # Parse data from rows
        return {
            'period': self._extract_month_from_selector(),
            'gmv': self._parse_currency(rows[0][1]) if len(rows) > 0 else None,
            'cogs': self._parse_currency(rows[1][1]) if len(rows) > 1 else None,
            'cm3_percent': self._parse_percentage(rows[2][1]) if len(rows) > 2 else None,
        }

    def _extract_daily_sales(self, date_range=None):
        """
        Navigate to Orders → Manage Orders.
        Set date range, extract SKU × units sold.
        """
        # Navigate to manage orders
        self.page.click('a:has-text("Orders")')
        self.page.click('a:has-text("Manage Orders")')

        # Set date range if provided
        if date_range:
            self.page.fill('[name="startDate"]', date_range['start'])
            self.page.fill('[name="endDate"]', date_range['end'])
            self.page.click('button:has-text("Search")')

        # Wait for order grid/table
        self._wait_for_element('.order-list')

        # Extract order data
        daily_data = []
        for row in self.page.query_selector_all('.order-list tr'):
            cells = row.query_selector_all('td')
            if len(cells) >= 3:
                daily_data.append({
                    'sku': cells[0].text_content(),
                    'date': cells[1].text_content(),
                    'units': int(cells[2].text_content()),
                })

        return daily_data

    def _extract_affiliate_metrics(self):
        """Navigate to Affiliates section, extract performance."""
        self.page.click('a:has-text("Growth")')
        self._wait_for_element('.affiliate-table')

        affiliates = []
        for row in self.page.query_selector_all('.affiliate-table tr'):
            cells = row.query_selector_all('td')
            if len(cells) >= 4:
                affiliates.append({
                    'creator_name': cells[0].text_content(),
                    'revenue': self._parse_currency(cells[1].text_content()),
                    'units': int(cells[2].text_content()),
                    'roas': self._parse_percentage(cells[3].text_content()),
                })

        return affiliates

    def _extract_ad_performance(self):
        """Navigate to Ads section, extract campaign performance."""
        self.page.click('a:has-text("Ads")')
        self._wait_for_element('.campaign-table')

        campaigns = []
        for row in self.page.query_selector_all('.campaign-table tr'):
            cells = row.query_selector_all('td')
            if len(cells) >= 4:
                campaigns.append({
                    'campaign_name': cells[0].text_content(),
                    'spend': self._parse_currency(cells[1].text_content()),
                    'conversions': int(cells[2].text_content()),
                    'roas': self._parse_percentage(cells[3].text_content()),
                })

        return campaigns

    def _parse_currency(self, text):
        """Parse currency string (¥1,234.56) → 1234.56"""
        return float(text.replace('¥', '').replace(',', '').strip())

    def _parse_percentage(self, text):
        """Parse percentage string (66.25%) → 66.25"""
        return float(text.replace('%', '').strip())

    def _extract_month_from_selector(self):
        """Extract selected month from date picker"""
        # Implementation depends on actual UI
        pass
```

#### QuickBooks Extractor

```python
class QuickBooksExtractor(BaseExtractor):
    """
    Extract data from QuickBooks Online.
    Handles: P&L reports, General Ledger, expense categories.
    """

    def extract_data(self, start_date, end_date, data_type='all'):
        """
        Extract specified data from QuickBooks.

        start_date, end_date: Format 'MM/DD/YYYY'
        data_type: 'pl', 'gl', 'expenses', or 'all'
        """
        results = {}

        if data_type in ['pl', 'all']:
            results['pl'] = self._extract_profit_loss(start_date, end_date)

        if data_type in ['gl', 'all']:
            results['gl'] = self._extract_general_ledger(start_date, end_date)

        if data_type in ['expenses', 'all']:
            results['expenses'] = self._extract_expenses_by_category(start_date, end_date)

        return results

    def _extract_profit_loss(self, start_date, end_date):
        """
        Navigate to Reports → Profit & Loss.
        Set date range, extract P&L metrics.
        """
        # Navigate to P&L report
        self.page.click('a:has-text("Reports")')
        self.page.click('a:has-text("Profit & Loss")')

        # Set date range
        self.page.fill('[name="from_date"]', start_date)
        self.page.fill('[name="to_date"]', end_date)
        self.page.click('button:has-text("Run Report")')

        # Wait for report to generate
        self._wait_for_element('.report-table')

        # Extract key rows from P&L table
        rows = self._extract_table_data('.report-table')

        return {
            'period': f'{start_date} to {end_date}',
            'total_revenue': self._find_row_value(rows, 'Total Income'),
            'gross_profit': self._find_row_value(rows, 'Gross Profit'),
            'operating_expenses': self._find_row_value(rows, 'Total Expenses'),
            'net_income': self._find_row_value(rows, 'Net Income'),
        }

    def _extract_general_ledger(self, start_date, end_date):
        """
        Navigate to Reports → General Ledger.
        Extract transaction-level expense data.
        """
        self.page.click('a:has-text("Reports")')
        self.page.click('a:has-text("General Ledger")')

        self.page.fill('[name="from_date"]', start_date)
        self.page.fill('[name="to_date"]', end_date)
        self.page.click('button:has-text("Run Report")')

        self._wait_for_element('.report-table')

        # Extract all GL transactions
        transactions = []
        for row in self.page.query_selector_all('.report-table tbody tr'):
            cells = row.query_selector_all('td')
            if len(cells) >= 4:
                transactions.append({
                    'account': cells[0].text_content(),
                    'date': cells[1].text_content(),
                    'description': cells[2].text_content(),
                    'amount': self._parse_currency(cells[3].text_content()),
                })

        return transactions

    def _extract_expenses_by_category(self, start_date, end_date):
        """
        Extract expenses grouped by category (TikTok Ads, Shipping, MCF).
        """
        categories = ['TikTok Ads', 'Shipping', 'MCF Costs']
        expenses = {}

        for category in categories:
            # Set date range
            self.page.fill('[name="from_date"]', start_date)
            self.page.fill('[name="to_date"]', end_date)

            # Filter by account/category
            account_select = self.page.query_selector('select[name="account"]')
            if account_select:
                account_select.select_option(label=category)

            # Run report
            self.page.click('button:has-text("Run Report")')
            self._wait_for_element('.report-table')

            # Sum all amounts in report
            total = 0
            for row in self.page.query_selector_all('.report-table tbody tr'):
                cells = row.query_selector_all('td')
                if len(cells) >= 1:
                    amount = self._parse_currency(cells[-1].text_content())
                    total += amount

            expenses[category] = total

        return expenses

    def _find_row_value(self, rows, row_label):
        """Find value in row matching label"""
        for row in rows:
            if len(row) > 1 and row_label.lower() in row[0].lower():
                return self._parse_currency(row[1])
        return None

    def _parse_currency(self, text):
        """Parse currency to float"""
        return float(text.replace('$', '').replace(',', '').strip())
```

#### Amazon CSV Parser

```python
class AmazonCSVParser:
    """
    Parse CSV files from Google Drive (no Playwright needed).
    Handles: Sales, Advertising, FBT Costs CSVs.
    """

    def __init__(self, csv_folder_path):
        """csv_folder_path: Path to Crafty-Kit-Automation/Amazon-Reports/"""
        self.csv_folder = csv_folder_path

    def parse_all(self):
        """Parse all available CSV files"""
        return {
            'sales': self.parse_sales_csv(),
            'advertising': self.parse_advertising_csv(),
            'fbt_costs': self.parse_fbt_costs_csv(),
        }

    def parse_sales_csv(self):
        """
        Parse Sales & Traffic CSV.
        Expected columns: Date, Revenue, Units, Orders, etc.
        """
        import csv
        import os

        sales_file = os.path.join(self.csv_folder, 'Sales-Reports', 'latest.csv')
        if not os.path.exists(sales_file):
            return None

        data = []
        with open(sales_file, 'r') as f:
            reader = csv.DictReader(f)
            for row in reader:
                data.append({
                    'date': row.get('Date'),
                    'revenue': float(row.get('Revenue', 0)),
                    'units': int(row.get('Units', 0)),
                    'orders': int(row.get('Orders', 0)),
                })

        return data

    def parse_advertising_csv(self):
        """Parse Advertising Console CSV"""
        import csv
        import os

        ad_file = os.path.join(self.csv_folder, 'Advertising-Reports', 'latest.csv')
        if not os.path.exists(ad_file):
            return None

        data = []
        with open(ad_file, 'r') as f:
            reader = csv.DictReader(f)
            for row in reader:
                data.append({
                    'campaign': row.get('Campaign Name'),
                    'spend': float(row.get('Spend', 0)),
                    'acos': float(row.get('ACOS', '0').rstrip('%')),
                    'revenue': float(row.get('Revenue', 0)),
                })

        return data

    def parse_fbt_costs_csv(self):
        """Parse FBT Costs CSV and sum total"""
        import csv
        import os

        fbt_file = os.path.join(self.csv_folder, 'FBT-Costs', 'latest.csv')
        if not os.path.exists(fbt_file):
            return None

        total_cost = 0
        with open(fbt_file, 'r') as f:
            reader = csv.DictReader(f)
            for row in reader:
                total_cost += float(row.get('Total Cost', 0))

        return {'total_fbt_cost': total_cost}
```

---

### 3. Dashboard Assembler

**File:** `scripts/assembler/dashboard_assembler.py`

Combines data from all sources and performs calculations.

```python
from datetime import datetime

class DashboardAssembler:
    """
    Combines TikTok + QuickBooks + Amazon data.
    Performs CM3% and margin calculations.
    Validates data completeness.
    """

    def __init__(self):
        self.data = {
            'tiktok': {},
            'quickbooks': {},
            'amazon': {},
        }

    def assemble(self, tiktok_data, qb_data, amazon_data, period_start, period_end):
        """
        Assemble dashboard from all data sources.

        Args:
            tiktok_data: Output from TikTokShopExtractor
            qb_data: Output from QuickBooksExtractor
            amazon_data: Output from AmazonCSVParser
            period_start, period_end: Date range (YYYY-MM-DD)

        Returns:
            dict: Unified dashboard data with calculations
        """

        self.data['tiktok'] = tiktok_data
        self.data['quickbooks'] = qb_data
        self.data['amazon'] = amazon_data

        # Assemble dashboard by date/period
        dashboard = {
            'period': {
                'start': period_start,
                'end': period_end,
                'generated_at': datetime.now().isoformat(),
            },
            'summary': self._calculate_summary(),
            'by_channel': {
                'tiktok': self._format_tiktok_data(),
                'amazon': self._format_amazon_data(),
            },
            'financials': self._calculate_financials(),
            'metrics': self._calculate_key_metrics(),
        }

        return dashboard

    def _calculate_summary(self):
        """Calculate overall revenue, margins, CM3%"""
        tiktok_revenue = self.data['tiktok'].get('monthly', {}).get('gmv', 0)
        amazon_revenue = sum(item['revenue'] for item in self.data['amazon'].get('sales', []))
        total_revenue = tiktok_revenue + amazon_revenue

        # Get COGS from TikTok (manual entry) + Amazon (estimated)
        tiktok_cogs = self.data['tiktok'].get('monthly', {}).get('cogs', 0)
        amazon_cogs = total_revenue * 0.35  # Placeholder: estimate from QB

        # Get all expenses from QuickBooks
        total_expenses = sum(
            self.data['quickbooks'].get('expenses', {}).values()
        )

        # Calculate contribution margin
        total_costs = tiktok_cogs + amazon_cogs + total_expenses
        cm3_amount = total_revenue - total_costs
        cm3_percent = (cm3_amount / total_revenue * 100) if total_revenue > 0 else 0

        return {
            'total_revenue': round(total_revenue, 2),
            'total_cogs': round(tiktok_cogs + amazon_cogs, 2),
            'total_expenses': round(total_expenses, 2),
            'total_costs': round(total_costs, 2),
            'cm3_amount': round(cm3_amount, 2),
            'cm3_percent': round(cm3_percent, 2),
        }

    def _calculate_financials(self):
        """Detailed P&L from QuickBooks"""
        pl = self.data['quickbooks'].get('pl', {})
        return {
            'total_revenue': pl.get('total_revenue', 0),
            'cogs': pl.get('gross_profit', 0),
            'gross_margin_percent': self._calculate_margin_percent(
                pl.get('gross_profit', 0),
                pl.get('total_revenue', 0)
            ),
            'operating_expenses': pl.get('operating_expenses', 0),
            'net_income': pl.get('net_income', 0),
            'net_margin_percent': self._calculate_margin_percent(
                pl.get('net_income', 0),
                pl.get('total_revenue', 0)
            ),
        }

    def _calculate_key_metrics(self):
        """Key performance indicators"""
        tiktok = self.data['tiktok'].get('monthly', {})
        amazon_data = self.data['amazon'].get('sales', [])

        tiktok_units = sum(item.get('units', 0) for item in self.data['tiktok'].get('daily', []))
        amazon_units = sum(item.get('units', 0) for item in amazon_data)

        return {
            'tiktok_gmv': tiktok.get('gmv', 0),
            'tiktok_cm3_percent': tiktok.get('cm3_percent', 0),
            'tiktok_units_sold': tiktok_units,
            'amazon_revenue': sum(item.get('revenue', 0) for item in amazon_data),
            'amazon_units_sold': amazon_units,
            'affiliate_revenue': sum(item.get('revenue', 0) for item in self.data['tiktok'].get('affiliates', [])),
            'ad_spend_total': sum(item.get('spend', 0) for item in self.data['tiktok'].get('ads', [])),
        }

    def _format_tiktok_data(self):
        """Format TikTok data for output"""
        return self.data['tiktok']

    def _format_amazon_data(self):
        """Format Amazon data for output"""
        return {
            'sales': self.data['amazon'].get('sales', []),
            'advertising': self.data['amazon'].get('advertising', []),
            'fbt_costs': self.data['amazon'].get('fbt_costs', {}),
        }

    def _calculate_margin_percent(self, amount, total):
        """Calculate percentage"""
        return (amount / total * 100) if total > 0 else 0

    def validate_data(self):
        """Check for missing or incomplete data"""
        issues = []

        if not self.data['tiktok']:
            issues.append("⚠️ TikTok data missing")
        if not self.data['quickbooks']:
            issues.append("⚠️ QuickBooks data missing")
        if not self.data['amazon']:
            issues.append("⚠️ Amazon data missing")

        return {
            'valid': len(issues) == 0,
            'issues': issues,
        }
```

---

### 4. Main Orchestration

**File:** `scripts/agent_automation.py`

Coordinates all components and runs the full automation.

```python
import asyncio
from persistent_browser_manager import PersistentBrowserManager
from extractors.tiktok_shop_extractor import TikTokShopExtractor
from extractors.quickbooks_extractor import QuickBooksExtractor
from extractors.amazon_csv_parser import AmazonCSVParser
from assembler.dashboard_assembler import DashboardAssembler
from output.google_sheets_output import GoogleSheetsOutput

class CraftyKitDashboardAgent:
    """
    Main agent that orchestrates data extraction from all platforms.
    Runs on schedule (daily, weekly, or monthly).
    """

    def __init__(self, config_file='config/settings.py'):
        self.config = self._load_config(config_file)
        self.browser_manager = PersistentBrowserManager()

    async def run_full_extraction(self, period_start, period_end):
        """
        Main entry point for full data extraction.
        1. Extract TikTok data
        2. Extract QuickBooks data
        3. Parse Amazon CSVs
        4. Assemble dashboard
        5. Output to destination
        """

        print(f"Starting extraction for {period_start} to {period_end}")

        # Step 1: TikTok extraction
        print("📊 Extracting TikTok Shop data...")
        tiktok_page, _, _ = self.browser_manager.launch_browser('tiktok')
        tiktok_extractor = TikTokShopExtractor(tiktok_page)
        tiktok_data = tiktok_extractor.extract_data(data_type='all')
        print(f"✅ TikTok extraction complete")

        # Step 2: QuickBooks extraction
        print("💰 Extracting QuickBooks data...")
        qb_page, _, _ = self.browser_manager.launch_browser('quickbooks')
        qb_extractor = QuickBooksExtractor(qb_page)
        qb_data = qb_extractor.extract_data(
            start_date=period_start,
            end_date=period_end,
            data_type='all'
        )
        print(f"✅ QuickBooks extraction complete")

        # Step 3: Amazon CSV parsing
        print("📦 Parsing Amazon CSV files...")
        amazon_parser = AmazonCSVParser(self.config['amazon_csv_folder'])
        amazon_data = amazon_parser.parse_all()
        print(f"✅ Amazon data parsing complete")

        # Step 4: Assemble dashboard
        print("🔨 Assembling dashboard...")
        assembler = DashboardAssembler()
        dashboard = assembler.assemble(
            tiktok_data=tiktok_data,
            qb_data=qb_data,
            amazon_data=amazon_data,
            period_start=period_start,
            period_end=period_end
        )

        # Validate data
        validation = assembler.validate_data()
        if not validation['valid']:
            print("⚠️ Data validation warnings:")
            for issue in validation['issues']:
                print(f"  {issue}")
        else:
            print("✅ Data validation passed")

        print("✅ Dashboard assembly complete")

        # Step 5: Output to destination
        print("📤 Uploading to destination...")
        output = GoogleSheetsOutput(
            spreadsheet_id=self.config['google_sheets_id'],
            credentials_file=self.config['credentials_file']
        )
        output.write_dashboard(dashboard)
        print(f"✅ Dashboard uploaded successfully")

        # Cleanup
        self.browser_manager.close_all()

        return dashboard

    def _load_config(self, config_file):
        """Load configuration from file"""
        import importlib.util
        spec = importlib.util.spec_from_file_location("config", config_file)
        config = importlib.util.module_from_spec(spec)
        spec.loader.exec_module(config)
        return {
            'amazon_csv_folder': config.AMAZON_CSV_FOLDER,
            'google_sheets_id': config.GOOGLE_SHEETS_ID,
            'credentials_file': config.GOOGLE_CREDENTIALS_FILE,
        }

    def schedule_daily_run(self):
        """Run extraction daily at specified time"""
        # Using APScheduler or similar
        from apscheduler.schedulers.blocking import BlockingScheduler

        scheduler = BlockingScheduler()
        scheduler.add_job(
            self.run_full_extraction,
            'cron',
            hour=8,  # 8 AM daily
            minute=0,
            args=[self._yesterday(), self._yesterday()],
            id='daily_dashboard'
        )
        scheduler.start()

# Usage
if __name__ == '__main__':
    agent = CraftyKitDashboardAgent()

    # One-time run for November
    dashboard = asyncio.run(agent.run_full_extraction(
        period_start='2024-11-01',
        period_end='2024-11-30'
    ))

    print("\n" + "="*50)
    print("Dashboard Summary")
    print("="*50)
    print(f"Total Revenue: ${dashboard['summary']['total_revenue']}")
    print(f"CM3%: {dashboard['summary']['cm3_percent']}%")
    print(f"Generated: {dashboard['period']['generated_at']}")
```

---

## Configuration

**File:** `config/settings.py`

```python
# TikTok Shop
TIKTOK_URL = 'https://seller.tiktokshop.com/shop/dashboard'

# QuickBooks
QUICKBOOKS_URL = 'https://quickbooks.intuit.com'

# Google Drive (for Amazon CSVs)
AMAZON_CSV_FOLDER = '/path/to/Crafty-Kit-Automation/Amazon-Reports'

# Google Sheets (destination)
GOOGLE_SHEETS_ID = 'YOUR_SPREADSHEET_ID'
GOOGLE_CREDENTIALS_FILE = 'config/credentials.json'

# Browser profile locations
BROWSER_PROFILES_DIR = '~/.playwright-profiles'

# Logging
LOG_LEVEL = 'INFO'
LOG_FILE = 'logs/crafty_kit_dashboard.log'
```

---

## Dependencies

**File:** `requirements.txt`

```
playwright==1.40.0
google-auth-oauthlib==1.2.0
google-auth-httplib2==0.2.0
google-api-python-client==2.104.0
python-dotenv==1.0.0
apscheduler==3.10.4
requests==2.31.0
pandas==2.1.4
```

---

## Error Handling Strategy

### Session Expiration Detection

```python
def check_session_valid(page):
    """Check if user is still logged in"""
    if page.url.contains('/login'):
        return False
    if page.query_selector('[data-testid="login-form"]'):
        return False
    return True
```

### Selector Update Monitoring

```python
def monitor_selector_changes(page, selector_name, selector):
    """Alert if selector no longer matches"""
    if not page.query_selector(selector):
        log.warning(f"Selector '{selector_name}' may have changed")
        # Take screenshot for manual review
        page.screenshot(path=f"screenshots/{selector_name}_missing.png")
        return False
    return True
```

### Graceful Degradation

If a data source fails:
1. Log the error
2. Continue with other sources
3. Alert user to missing data
4. Return partial dashboard with available data

---

## Testing

**File:** `tests/test_integration.py`

```python
def test_full_extraction():
    """
    Integration test: Extract data, assemble, validate output.
    Runs against live dashboards (limited to non-destructive operations).
    """
    agent = CraftyKitDashboardAgent()

    # Run extraction
    dashboard = asyncio.run(agent.run_full_extraction(
        period_start='2024-11-01',
        period_end='2024-11-30'
    ))

    # Validate output structure
    assert 'summary' in dashboard
    assert 'cm3_percent' in dashboard['summary']
    assert dashboard['summary']['cm3_percent'] >= 0

    # Validate data completeness
    validation = validate_data(dashboard)
    assert validation['valid'], f"Validation failed: {validation['issues']}"

    print("✅ Integration test passed")
```

---

## Deployment

### Step 1: Create Agent Directory
```bash
mkdir -p Sub-Agents/Agent-XX-Crafty-Kit-Dashboard
cd Sub-Agents/Agent-XX-Crafty-Kit-Dashboard
```

### Step 2: Copy Agent 10 Template
```bash
cp Sub-Agents/Agent-10-Workshop-Launch-Manager/scripts/persistent_browser_manager.py scripts/
```

### Step 3: Install Dependencies
```bash
pip install -r requirements.txt
```

### Step 4: Configure Settings
```bash
cp config/secrets.example.env config/secrets.env
# Edit config/secrets.env with actual credentials
```

### Step 5: Run Initial Login
```bash
python scripts/agent_automation.py --first-run
# Browser opens, user logs in to TikTok and QuickBooks
# Sessions saved for future automated runs
```

### Step 6: Schedule Automation
```bash
# Add cron job or use APScheduler
python scripts/agent_automation.py --schedule daily
```

---

**Status:** Ready for implementation
**Next Steps:** Build extractors using actual selectors mapped in ACCESS-MAPPING.md