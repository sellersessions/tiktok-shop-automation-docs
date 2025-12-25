# Platform Access Assessment

**Date:** 2025-12-25
**Assessment Type:** Browser automation viability analysis

---

## 1️⃣ TikTok Shop - ✅ READY FOR AUTOMATION

### Overview
TikTok Shop dashboard is a modern web application with stable, accessible data. Browser automation is straightforward.

### Access Path
```
tiktok.com/shop/dashboard
    ↓
Email login (or phone/social)
    ↓
2FA code (SMS or authenticator)
    ↓
Dashboard accessible
```

### Data Available Without API
- ✅ Monthly performance (GMV, COGS, CM3%)
- ✅ Daily sales by SKU (Manage Orders section)
- ✅ Ad performance & spending
- ✅ Affiliate revenue & metrics
- ✅ Video engagement (organic uploads)
- ✅ Returns & disputes
- ✅ Product catalog & inventory

### Current State (From Video Transcript)
- Monthly tracker: White cells = auto-calculated, Blue cells = manual entry
- Daily sales: Exported from "Manage Orders" (2-day lag in analytics)
- P&L sheet: Exported from TikTok Finances → Overview → Statements
- Weekly metrics: Same structure, updated Mondays for Tuesday meetings

### Browser Automation Approach
| Step | Action | Playwright Method |
|------|--------|-------------------|
| 1 | Load dashboard | `page.goto('tiktok.com/shop/dashboard')` |
| 2 | Check login status | Look for login form or dashboard elements |
| 3 | Wait for session | If logged in via persistent profile, continue |
| 4 | Navigate to monthly | Click menu → Performance → Monthly view |
| 5 | Extract table data | Parse HTML table (GMV, COGS, CM3%, etc.) |
| 6 | Navigate to daily | Click menu → Orders → Manage Orders |
| 7 | Select date range | Choose month or custom range |
| 8 | Export/Parse orders | Get units by SKU by date |
| 9 | Extract affiliate data | Navigate to Affiliate section |
| 10 | Extract ad metrics | Navigate to Ads → Campaigns |

### Selectors to Map
- Monthly dashboard table rows
- Daily sales grid/list structure
- Affiliate revenue elements
- Ad spend & ROI cells
- Date range selectors

### Data Points to Extract
| Metric | Location | Type |
|--------|----------|------|
| GMV | Monthly dashboard | Number |
| COGS | Monthly dashboard | Number |
| CM3% | Monthly dashboard | Percentage |
| Units (daily) | Manage Orders | CSV/table |
| Affiliate revenue | Affiliate section | Number |
| Ad spend | Ads section | Number |
| ROAS by campaign | Campaign metrics | Percentage |

### Concerns
- ⚠️ TikTok occasionally changes UI elements
- ⚠️ 2FA required (but only once if stored)
- ⚠️ Analytics data has 2-day lag (by design)

### Risk Level: 🟢 LOW
- Clear UI patterns
- Stable selectors
- No API dependency
- Direct access to all data

### Recommendation
**✅ PROCEED WITH DIRECT BROWSER AUTOMATION**

---

## 2️⃣ Amazon Seller Central - ⚠️ HYBRID APPROACH RECOMMENDED

### Overview
Amazon Seller Central is technically straightforward for automation, but using personal login credentials for production automation introduces security/compliance concerns.

### Access Path (Direct)
```
sellercentral.amazon.com
    ↓
Email/username + password (or Amazon Business Account)
    ↓
MFA (SMS, app, or security key)
    ↓
Seller Central dashboard
```

### Data Available Without API
- ✅ Sales & Traffic reports (daily, weekly, monthly)
- ✅ Orders report (by order date or fulfillment date)
- ✅ Advertising console (campaigns, spend, ACOS)
- ✅ Inventory dashboard (stock levels)
- ✅ FBT shipping & fulfillment costs
- ✅ Returns & refunds
- ✅ Promotions & coupons
- ✅ Financial reports (revenue, fees, payouts)

### Current State (From Video Transcript)
- Uses Titan Tools dashboard for Amazon metrics
- Luke (CEO) tracks monthly revenue, margins, YoY growth
- MCF costs manually entered from Titan to P&L sheet
- Shipping fees pulled from MCF or Titan
- No structured export to central location

### Browser Automation Approach - ⚠️ SECURITY CONCERN
| Step | Action | Problem |
|------|--------|---------|
| 1 | Store Amazon credentials | Personal login in automation system |
| 2 | Load Seller Central | Would work technically |
| 3 | Navigate to Business Reports | Would work technically |
| 4 | Extract sales/traffic data | Would work technically |
| 5 | Navigate to Advertising Console | Would work technically |
| 6 | Extract ad spend & ACOS | Would work technically |
| 7 | Navigate to FBT costs | Would work technically |
| 8 | Extract fulfillment fees | Would work technically |

**Issue:** Storing personal Amazon login = access to all seller data, payouts, financial records. If credentials leak, attacker has full access.

### ✅ RECOMMENDED APPROACH: CSV Export → Google Drive

#### How It Works
```
Amazon Seller Central
    ↓
User manually exports reports:
├─ Business Reports → Sales & Traffic → Export CSV
├─ Advertising Console → Campaign reports → Export CSV
└─ Fulfilled by Amazon → Fees & costs → Export CSV
    ↓
Google Drive folder (shared automation workspace)
    ↓
Playwright picks up CSVs from Google Drive
    ↓
Parser extracts data
    ↓
Dashboard assembled
```

**Advantages:**
- ✅ No personal credentials in automation
- ✅ Credentials owned by user, not system
- ✅ Easy audit trail (who exported what, when)
- ✅ Compliant with security best practices
- ✅ Can be scheduled (some platforms support automated CSV export)

**Setup Required:**
1. Create shared Google Drive folder
2. User logs into Amazon → Reports → Set up automatic downloads to folder
3. OR: User manually exports reports weekly/monthly
4. Playwright + Google Drive API picks up files
5. Parse CSVs and insert into dashboard

### Alternative: Amazon Business Account + API
- **If available:** Use Amazon Business Account with proper SP-API setup
- **Advantage:** More secure, official integration
- **Disadvantage:** Takes 2-4 weeks for Amazon approval
- **Cost:** Potential API fees (currently free tier available)

### Selectors to Map (If Direct Approach Chosen)
- Sales & Traffic report table
- Order metrics grid
- Advertising campaign performance rows
- FBT cost breakdown
- Date range selectors

### Data Points to Extract
| Metric | Location | Type |
|--------|----------|------|
| Revenue | Sales & Traffic | Number |
| Units sold | Sales & Traffic | Number |
| Ad spend | Advertising Console | Number |
| ACOS | Advertising Console | Percentage |
| Conversions | Advertising Console | Number |
| MCF/FBT costs | Fulfillment → Costs | Number |
| Return rate | Returns report | Percentage |

### Concerns
- 🔴 **HIGH:** Personal credentials = security risk
- 🟡 **MEDIUM:** Session expires frequently (requires re-login)
- 🟡 **MEDIUM:** Amazon blocks suspicious login patterns
- 🟡 **MEDIUM:** Financial data access = compliance requirements

### Risk Level: 🔴 MEDIUM-HIGH (Direct) / 🟢 LOW (CSV Approach)

### Recommendation
**⚠️ USE CSV EXPORT → GOOGLE DRIVE APPROACH**

**Reasoning:**
- Separates user credentials from automation
- Easier to audit and comply with security policies
- User has control over what data is shared
- Can be done immediately with tools you have
- No API approvals needed

---

## 3️⃣ QuickBooks Online - ✅ READY FOR AUTOMATION

### Overview
QuickBooks Online uses standard web interface with stable HTML elements. Browser automation is straightforward and appropriate for this use case.

### Access Path
```
quickbooks.intuit.com
    ↓
Email login
    ↓
2FA (SMS, email, or authenticator)
    ↓
QuickBooks dashboard
```

### Data Available Without API
- ✅ Profit & Loss report (customizable by date)
- ✅ Balance Sheet (snapshots by date)
- ✅ General Ledger (transaction-level detail)
- ✅ Expense reports (by category, date, vendor)
- ✅ Transaction lists (bills, expenses, payments)
- ✅ Tax reports & summaries
- ✅ Custom reports (user-created)

### Current State (From Video Transcript)
- Used for external ad spend (debit card charges)
- Used for 3PL/MCF costs (manually entered)
- Bookkeeper uses P&L export for accounting
- Integration point: TikTok expense categorization
- Data source: Bills, expenses, credit card transactions

### Browser Automation Approach
| Step | Action | Playwright Method |
|------|--------|-------------------|
| 1 | Load QB dashboard | `page.goto('quickbooks.intuit.com')` |
| 2 | Check login status | Look for login form or dashboard |
| 3 | Navigate to Reports | Click Reports menu |
| 4 | Select Profit & Loss | Choose P&L report |
| 5 | Set date range | Select month or custom range |
| 6 | Extract table | Parse P&L summary table |
| 7 | Navigate to General Ledger | Choose GL report |
| 8 | Filter by category | Select expense categories (ads, shipping, etc.) |
| 9 | Extract transactions | Parse transaction lines |
| 10 | Export to CSV (optional) | QB has built-in export |

### Selectors to Map
- Report menu items
- Date range inputs
- Table rows (P&L, GL, expenses)
- Category filter dropdowns
- Export buttons

### Data Points to Extract
| Metric | Report | Type |
|--------|--------|------|
| Total revenue | P&L | Number |
| COGS | P&L | Number |
| Operating expenses | P&L | Number |
| Net income | P&L | Number |
| Ad spend | GL filtered | Number |
| Shipping costs | GL filtered | Number |
| 3PL/MCF costs | GL filtered | Number |
| Tax expenses | P&L | Number |

### Concerns
- ⚠️ Depends on proper expense categorization in QB
- ⚠️ Uncategorized transactions won't be captured
- ⚠️ Category names must be consistent
- ⚠️ Transaction approval workflows might delay data

### Risk Level: 🟢 LOW
- Stable interface
- Low data sensitivity (already internal data)
- Reports are designed to be exported
- No external API calls needed

### Recommendation
**✅ PROCEED WITH DIRECT BROWSER AUTOMATION**

---

## Comparison Matrix

| Factor | TikTok | Amazon (Direct) | Amazon (CSV) | QuickBooks |
|--------|--------|-----------------|--------------|------------|
| **Readiness** | ✅ Ready | ⚠️ Works | ✅ Recommended | ✅ Ready |
| **Security** | 🟢 Good | 🔴 Risk | 🟢 Safe | 🟢 Good |
| **Setup Time** | 1-2 days | 1-2 days | 3-4 hours | 1-2 days |
| **Data Freshness** | Daily | Daily | Weekly+ | Daily |
| **Credentials Risk** | Low | High | None | Low |
| **API Dependency** | None | None | Google Drive API | None |
| **Maintenance** | Medium | High | Low | Low |

---

## Recommendation Summary

| Platform | Approach | Timeline | Owner |
|----------|----------|----------|-------|
| **TikTok** | Direct browser automation | Week 1-2 | [Team member] |
| **Amazon** | CSV export to Google Drive | Week 2-3 | [Team member] |
| **QuickBooks** | Direct browser automation | Week 1-2 | [Team member] |

**Overall Timeline:** 3-4 weeks to full integration
**Risk Level:** 🟢 LOW (with CSV approach for Amazon)
**Recommendation:** PROCEED

---

## Questions for Team

1. Should we proceed with CSV approach for Amazon?
2. Are TikTok Shop credentials available and accessible?
3. QuickBooks: Personal or business account?
4. Google Drive: Should we set up shared folder for CSV exports?
5. Who will do the initial selector mapping?

