# Access Mapping: Exact Selectors & Data Extraction Points

**Date:** 2025-12-25
**Purpose:** Technical documentation of exact selectors, URLs, and data extraction logic
**Status:** Ready for implementation team to verify

---

## TikTok Shop Access Map

### 1️⃣ Monthly Performance Dashboard

#### Navigation Path
```
Entry: https://seller.tiktokshop.com/shop/dashboard
  ↓ Wait for dashboard to load
  ↓ Click "Performance" menu
  ↓ Select "Monthly" view
```

#### Key Selectors
| Data Point | CSS/XPath | Notes |
|------------|-----------|-------|
| Monthly metrics table | `.metrics-table tbody tr` | Rows: GMV, COGS, CM3%, etc. |
| GMV cell | First `<td>` with currency | Look for ¥ symbol |
| COGS cell | Row labeled "COGS" | Usually row 2 |
| CM3% cell | Row labeled "CM3" | Usually row 3, format: "XX.X%" |
| Month selector | `.date-picker` or month button | Navigate between months |

#### Data Points to Extract
```
monthly_data = {
    'period': 'November 2024',
    'gmv': 12450.00,
    'cogs': 4200.00,
    'cm3_percent': 66.25,
}
```

**Status:** ❓ Needs verification by team - user hasn't accessed TikTok Shop yet

---

### 2️⃣ Daily Sales (Manage Orders)

#### Navigation Path
```
https://seller.tiktokshop.com/shop/dashboard
  ↓ Click "Orders" → "Manage Orders"
  ↓ Set date range (MM/DD/YYYY format)
  ↓ Click Apply/Search
  ↓ View order grid by SKU and date
```

#### Key Selectors
| Data Point | CSS/XPath | Notes |
|------------|-----------|-------|
| Date range start | `[name='startDate']` | Format: YYYY-MM-DD |
| Date range end | `[name='endDate']` | Format: YYYY-MM-DD |
| Apply button | `button:contains('Search')` | Applies filter |
| Order grid | `.order-list` or `table.orders` | Main data container |
| SKU column | `th:contains('SKU')` | Identifies SKU column |
| Units column | `th:contains('Qty')` or 'Quantity' | Units sold |

#### Data Points to Extract
```
daily_sales = {
    'date': '2024-11-15',
    'orders': [
        {'sku': 'PAJAMAS-UNICORN-S', 'units': 5},
        {'sku': 'PAJAMAS-DINOSAUR-S', 'units': 0},
    ],
    'total_units': 8,
}
```

**Note:** TikTok has 2-day lag on analytics data (from transcript)

---

### 3️⃣ Affiliate Metrics

#### Navigation Path
```
https://seller.tiktokshop.com → Click "Growth" or "Affiliates"
  ↓ View creator performance table
```

#### Key Selectors
| Data Point | CSS/XPath | Notes |
|------------|-----------|-------|
| Affiliate table | `.affiliate-table` | List of creators |
| Creator name | Column 1 of table | Creator handle or name |
| Revenue | Column with "Revenue" header | Currency (¥) |
| Units | Column with "Units" header | Count |
| ROAS | Column with "ROAS" header | Return on ad spend |

#### Data Points to Extract
```
affiliate_data = {
    'period': 'November 2024',
    'total_affiliate_revenue': 8750.00,
    'affiliates': [
        {'creator_name': '@influencer.name', 'revenue': 3500.00, 'units': 28},
    ],
}
```

---

### 4️⃣ Ad Performance

#### Navigation Path
```
https://seller.tiktokshop.com → Click "Ads" or "Marketing"
  ↓ View campaign performance table
```

#### Key Selectors
| Data Point | CSS/XPath | Notes |
|------------|-----------|-------|
| Campaign table | `.campaign-table` | List of campaigns |
| Campaign name | Column 1 | Campaign title |
| Spend | Column "Spend" or "Budget" | Currency amount |
| ROAS | Column "ROAS" | Performance metric |

#### Data Points to Extract
```
ad_performance = {
    'total_ad_spend': 4200.00,
    'campaigns': [
        {'name': 'Pajamas - Unicorn', 'spend': 1500.00, 'roas': 3.2},
    ],
}
```

---

## QuickBooks Online Access Map

### 1️⃣ Profit & Loss Report

#### Navigation Path
```
https://quickbooks.intuit.com/reports/
  ↓ Click "Profit & Loss" or "Income Statement"
  ↓ Set date range
  ↓ Click "Run Report"
```

#### Key Selectors
| Data Point | CSS/XPath | Notes |
|------------|-----------|-------|
| Date range start | `[name='from_date']` | MM/DD/YYYY |
| Date range end | `[name='to_date']` | MM/DD/YYYY |
| Run button | `button:contains('Run Report')` | Generate report |
| P&L table | `.report-table` or `table.qbTable` | Main data |
| Total Revenue row | `tr:has(td:contains('Total Income'))` | Top line |
| Net Income row | `tr:has(td:contains('Net Income'))` | Bottom line |

#### Data Points to Extract
```
pl_report = {
    'period': '2024-11-01 to 2024-11-30',
    'total_revenue': 45000.00,
    'operating_expenses': 8500.00,
    'net_income': 23500.00,
}
```

**Status:** ✅ Standard QB interface - high confidence

---

### 2️⃣ General Ledger (Expense Categories)

#### Navigation Path
```
https://quickbooks.intuit.com/reports/
  ↓ Click "General Ledger"
  ↓ Filter by account (TikTok Ads, Shipping, MCF Costs, etc.)
  ↓ Set date range
  ↓ Click "Run Report"
```

#### Key Selectors
| Data Point | CSS/XPath | Notes |
|------------|-----------|-------|
| Date range start | `[name='from_date']` | MM/DD/YYYY |
| Date range end | `[name='to_date']` | MM/DD/YYYY |
| Account filter | `select[name='account']` or dropdown | Filter by expense type |
| Run button | `button:contains('Run Report')` | Generate GL |
| GL table | `.report-table` | Transaction rows |

#### Key Expense Accounts to Extract
```
TikTok Ads: Sum of debit card charges in "TikTok Advertising" account
Shipping Costs: Sum of USPS, UPS, FedEx charges
MCF/3PL Costs: Amazon fulfillment fees (manually entered or auto-synced)
```

#### Data Points to Extract
```
expenses_by_category = {
    'TikTok Ads': 2450.00,
    'Shipping': 1890.00,
    'MCF Costs': 3200.00,
}
```

---

## Amazon Seller Central - CSV Import Approach

### Expected CSV Files (No Selectors Needed)

Since we use CSV→Google Drive approach, create this folder structure:

```
Crafty-Kit-Automation/Amazon-Reports/
├── Sales-Reports/
│   ├── Sales-2024-11-01.csv
│   └── Sales-2024-12-01.csv
├── Advertising-Reports/
│   ├── Advertising-2024-11-01.csv
│   └── Advertising-2024-12-01.csv
└── FBT-Costs/
    ├── FBT-Costs-2024-11.csv
    └── FBT-Costs-2024-12.csv
```

### CSV File Formats (Expected Columns)

**Sales-Report CSV:**
```
Date, Revenue, Units Sold, Orders, Traffic, Conversion Rate
2024-11-01, 1250.00, 5, 4, 150, 2.67%
```

**Advertising-Report CSV:**
```
Campaign Name, Spend, Orders, ACOS, Revenue
Campaign A, 125.00, 3, 41.67%, 300.00
```

**FBT-Costs CSV:**
```
ASIN, Units, Cost Per Unit, Total Cost
B12345XYZ, 10, 2.50, 25.00
```

### CSV Parsing Logic

```python
def parse_amazon_sales_csv(file_path):
    """Parse Sales & Traffic CSV from Google Drive"""
    # Read CSV, extract date, revenue, units, orders

def parse_amazon_advertising_csv(file_path):
    """Parse Advertising Console CSV"""
    # Read CSV, extract campaign name, spend, ACOS

def parse_amazon_fbt_csv(file_path):
    """Parse FBT Costs CSV"""
    # Read CSV, sum total costs
```

---

## Data Flow Summary

```
TikTok Dashboard (Playwright)
  ├─ monthly_data
  ├─ daily_sales
  ├─ affiliate_data
  └─ ad_performance

QuickBooks (Playwright)
  ├─ pl_report
  ├─ gl_transactions
  └─ expenses_by_category

Amazon CSVs (Google Drive)
  ├─ sales_data
  ├─ advertising_data
  └─ fbt_costs

           ↓ Assemble Data ↓

Dashboard Output
  ├─ Revenue by source
  ├─ CM3% calculation
  ├─ Daily/Weekly/Monthly views
  ├─ Profit & Loss
  └─ Expense breakdown
```

---

## Implementation Checklist

Before mapping selectors, team should:
- [ ] Access TikTok Shop dashboard and take screenshots
- [ ] Screenshot each section (monthly, daily orders, affiliates, ads)
- [ ] Use browser DevTools to identify actual CSS classes/selectors
- [ ] Verify QuickBooks date inputs and report generation
- [ ] Create Google Drive folder structure for CSV imports
- [ ] Document any unexpected UI elements or variations

---

**Status:** Ready for team selector verification
**Next:** Create ARCHITECTURE.md for code patterns and implementation details