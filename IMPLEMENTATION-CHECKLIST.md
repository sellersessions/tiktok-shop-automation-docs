# Implementation Checklist

**Date:** 2025-12-25
**Status:** Ready for Team Review & Approval
**Owner:** [Assign owner]
**Target Start Date:** [Date to be confirmed]

---

## 📋 Pre-Implementation Phase (Week 0)

### Team Decision & Approvals
- [ ] **Decision:** Review PLATFORM-ASSESSMENT.md with team
- [ ] **Decision:** Review ALTERNATIVES.md - decide on Amazon approach
  - [ ] Option A: CSV → Google Drive (recommended)
  - [ ] Option B: Direct browser automation (not recommended)
  - [ ] Option C: SP-API (4-week wait)
- [ ] **Approval:** Manager/owner approves implementation plan
- [ ] **Assignment:** Assign team members to tasks
- [ ] **Schedule:** Confirm start date and timeline

### Access & Credentials
- [ ] **TikTok:** Confirm shop credentials available
  - [ ] Store credentials securely (password manager)
  - [ ] Test login works
  - [ ] Confirm 2FA method (SMS, app, etc.)
- [ ] **QuickBooks:** Confirm account access
  - [ ] Determine if personal or business account
  - [ ] Store credentials securely
  - [ ] Test login works
  - [ ] Confirm 2FA method
- [ ] **Amazon:** If CSV approach
  - [ ] Confirm seller account access
  - [ ] Identify who will do weekly exports
- [ ] **Amazon:** If direct automation approach
  - [ ] Store credentials securely
  - [ ] Accept security risk (document decision)

---

## 🔧 Infrastructure Setup (Week 1)

### Google Drive Setup (if CSV approach chosen)
- [ ] **Create shared folder:** `Crafty-Kit-Automation/Amazon-Reports/`
  - [ ] Add team members with edit access
  - [ ] Document folder purpose
- [ ] **Create subfolders:**
  - [ ] `Sales-Reports/`
  - [ ] `Advertising-Reports/`
  - [ ] `FBT-Costs/`
  - [ ] `Archive/`
- [ ] **Create instructions document:** "Weekly Amazon CSV Export Steps"
  - [ ] Step-by-step screenshots
  - [ ] Which reports to export
  - [ ] Naming convention (e.g., `Sales-2025-12-25.csv`)
- [ ] **Schedule first export:** Assign to [person]

### Browser Profile Setup
- [ ] **TikTok profile:**
  - [ ] Create persistent browser profile: `tiktok_shop`
  - [ ] Store in: `~/playwright-profiles/tiktok_shop/`
  - [ ] Document login method
- [ ] **QuickBooks profile:**
  - [ ] Create persistent browser profile: `quickbooks_craftykit`
  - [ ] Store in: `~/playwright-profiles/quickbooks_craftykit/`
  - [ ] Document login method
- [ ] **Amazon profile (if direct approach):**
  - [ ] Create persistent browser profile: `amazon_seller_central`
  - [ ] Store in: `~/playwright-profiles/amazon_seller_central/`
  - [ ] Document login method & security concerns

### Credential Storage
- [ ] **1Password / LastPass setup** (or your password manager)
  - [ ] Store TikTok login
  - [ ] Store QuickBooks login
  - [ ] Store Amazon login (if direct approach)
- [ ] **Document who has access** to each credential
- [ ] **Create rotation policy** (if needed)

---

## 🔍 Selector Mapping Phase (Week 1-2)

### TikTok Shop - Selectors to Map
- [ ] **Monthly Dashboard:**
  - [ ] Table row selector (GMV, COGS, CM3%, etc.)
  - [ ] Date dropdown selector
  - [ ] Navigation path to dashboard
  - [ ] Screenshot of layout
- [ ] **Daily Sales (Manage Orders):**
  - [ ] Order list/grid selector
  - [ ] SKU column selector
  - [ ] Units column selector
  - [ ] Date filter selectors
  - [ ] Screenshot of layout
- [ ] **Affiliate Metrics:**
  - [ ] Affiliate section navigation
  - [ ] Revenue row selector
  - [ ] Performance table selectors
  - [ ] Screenshot of layout
- [ ] **Ad Performance:**
  - [ ] Campaign list selector
  - [ ] Spend column selector
  - [ ] ROI/ROAS column selector
  - [ ] Screenshot of layout
- [ ] **Document:** Create `TIKTOK-SELECTORS.md` with all findings

### QuickBooks - Selectors to Map
- [ ] **Profit & Loss Report:**
  - [ ] P&L menu navigation
  - [ ] Date range input selectors
  - [ ] Run/Generate button selector
  - [ ] P&L table row selectors (income, expenses, net)
  - [ ] Screenshot of layout
- [ ] **General Ledger:**
  - [ ] GL menu navigation
  - [ ] Date range selectors
  - [ ] Category filter selectors
  - [ ] Transaction row selectors
  - [ ] Screenshot of layout
- [ ] **Expense Categories:**
  - [ ] "TikTok Ads" expense rows
  - [ ] "Shipping" expense rows
  - [ ] "3PL/MCF" expense rows
  - [ ] Screenshot of layout
- [ ] **Document:** Create `QUICKBOOKS-SELECTORS.md` with all findings

### Amazon Seller Central - Selectors (if direct approach)
- [ ] **Business Reports:**
  - [ ] Sales & Traffic report navigation
  - [ ] Date range selectors
  - [ ] Export button selector
  - [ ] Table row selectors (revenue, units, etc.)
  - [ ] Screenshot of layout
- [ ] **Advertising Console:**
  - [ ] Campaign list navigation
  - [ ] Spend column selector
  - [ ] ACOS column selector
  - [ ] Screenshot of layout
- [ ] **FBT Costs:**
  - [ ] Fulfillment dashboard navigation
  - [ ] Cost breakdown table selectors
  - [ ] Screenshot of layout
- [ ] **Document:** Create `AMAZON-SELECTORS.md` with all findings

---

## 💻 Development Phase (Week 2-3)

### Agent Framework Setup
- [ ] **Create agent directory:** `/Sub-Agents/Agent-XX-Crafty-Kit-Dashboard/`
- [ ] **Copy Agent 10 template:**
  - [ ] `persistent_browser_manager.py`
  - [ ] `agent_automation.py`
  - [ ] `config/` folder
- [ ] **Customize for Crafty Kit:**
  - [ ] Update profile names (TikTok, QB)
  - [ ] Update URLs for each platform
  - [ ] Add platform-specific selectors

### TikTok Extractor Development
- [ ] **Write `tiktok_shop_extractor.py`:**
  - [ ] `extract_monthly_performance(month)` method
  - [ ] `extract_daily_sales(date_range)` method
  - [ ] `extract_affiliate_metrics()` method
  - [ ] `extract_ad_performance()` method
  - [ ] Parse results into standardized format
- [ ] **Test against live dashboard:**
  - [ ] Monthly data extracts correctly
  - [ ] Daily sales match manual count
  - [ ] Affiliate revenue matches
  - [ ] Ad metrics match display
- [ ] **Document data schema:**
  - [ ] What fields are extracted
  - [ ] Data types (number, percentage, etc.)
  - [ ] Any transformations applied

### QuickBooks Extractor Development
- [ ] **Write `quickbooks_extractor.py`:**
  - [ ] `extract_profit_loss(date_range)` method
  - [ ] `extract_general_ledger(category)` method
  - [ ] `extract_expenses_by_category()` method
  - [ ] Parse results into standardized format
- [ ] **Test against live QB:**
  - [ ] P&L data extracts correctly
  - [ ] Category filtering works
  - [ ] Totals match QB display
- [ ] **Document data schema:**
  - [ ] What fields are extracted
  - [ ] Data types
  - [ ] Transformations

### Amazon Extractor Development (if direct approach)
- [ ] **Write `amazon_seller_central_extractor.py`:**
  - [ ] `extract_sales_report(date_range)` method
  - [ ] `extract_ad_spend()` method
  - [ ] `extract_fbt_costs()` method
  - [ ] Parse results into standardized format
- [ ] **OR if CSV approach:**
  - [ ] Write `csv_parser.py` for Google Drive CSVs
  - [ ] Test parsing sample CSVs
  - [ ] Handle different CSV formats

### Data Assembly Layer
- [ ] **Write `dashboard_assembler.py`:**
  - [ ] Combine TikTok + Amazon + QB data by date
  - [ ] Calculate CM3% = (Revenue - COGS - All Costs) / Revenue * 100
  - [ ] Generate data schema for output
  - [ ] Handle missing/incomplete data
- [ ] **Write output formats:**
  - [ ] Excel export
  - [ ] JSON (for dashboard)
  - [ ] CSV summary

---

## ✅ Testing Phase (Week 3)

### Unit Tests
- [ ] **TikTok tests:**
  - [ ] Test selector matching
  - [ ] Test data parsing
  - [ ] Test error handling (session expired, etc.)
- [ ] **QuickBooks tests:**
  - [ ] Test selector matching
  - [ ] Test data parsing
  - [ ] Test date range handling
- [ ] **Amazon tests (if applicable):**
  - [ ] Test CSV parsing
  - [ ] Test data extraction
  - [ ] Test file handling

### Integration Tests
- [ ] **Full end-to-end test:**
  - [ ] Start with fresh browser session
  - [ ] Login (or use stored session)
  - [ ] Extract all data
  - [ ] Assemble dashboard
  - [ ] Verify all metrics present
  - [ ] Verify calculations correct
- [ ] **Test with real data:**
  - [ ] Run against live TikTok Shop
  - [ ] Run against live QuickBooks
  - [ ] Run against live Amazon (or CSV)
  - [ ] Verify output matches manual data

### Error Scenarios
- [ ] **Session expired during run** - should detect and prompt re-login
- [ ] **Network timeout** - should retry gracefully
- [ ] **Platform UI changed** - should identify missing selectors
- [ ] **CSV missing from Google Drive** - should skip or alert

---

## 📊 Output & Dashboard Phase (Week 3-4)

### Data Output Destination
- [ ] **Decision:** Where should final data live?
  - [ ] [ ] Google Sheets (easiest)
  - [ ] [ ] Airtable (more structured)
  - [ ] [ ] Notion (beautiful, flexible)
  - [ ] [ ] Custom web dashboard (more complex)
  - [ ] [ ] Excel file (traditional)
- [ ] **Setup destination:**
  - [ ] Create structure/schema
  - [ ] Set up write access for automation
  - [ ] Test data insertion

### Dashboard Views
- [ ] **Monthly summary view:**
  - [ ] Revenue by source (TikTok, Amazon)
  - [ ] Total costs & COGS
  - [ ] CM3% calculation
  - [ ] YoY comparison
- [ ] **Daily view (TikTok):**
  - [ ] Units sold by SKU
  - [ ] Running total for month
  - [ ] Percentage of target
- [ ] **Weekly summary:**
  - [ ] Week-over-week metrics
  - [ ] Progress toward monthly target
- [ ] **Affiliate performance:**
  - [ ] Top affiliates
  - [ ] Revenue by affiliate
  - [ ] ROI

### Scheduling & Automation
- [ ] **Create scheduler script:**
  - [ ] Daily run (TikTok morning extract)
  - [ ] Weekly run (QuickBooks extract)
  - [ ] Weekly reminder (CSV export if manual)
  - [ ] Use cron or task scheduler
- [ ] **Set up notifications:**
  - [ ] Slack alert on successful run
  - [ ] Email alert on failure
  - [ ] Weekly dashboard summary sent to team

---

## 📚 Documentation Phase (Week 4)

### User Documentation
- [ ] **"How to Access the Dashboard"**
  - [ ] Where to find it
  - [ ] How to interpret metrics
  - [ ] How often data updates
- [ ] **"Weekly CSV Export Instructions"** (if manual)
  - [ ] Step-by-step screenshots
  - [ ] Naming convention
  - [ ] Where to save files
  - [ ] Who to contact if stuck
- [ ] **"Understanding CM3%"**
  - [ ] Formula explanation
  - [ ] Why it matters
  - [ ] How to improve it

### Technical Documentation
- [ ] **Architecture diagram:** How components connect
- [ ] **Selector documentation:** Where selectors came from, how to update if UI changes
- [ ] **Data schema:** What fields exist, their definitions
- [ ] **Troubleshooting guide:**
  - [ ] Session expired - what to do
  - [ ] CSV not appearing - what to do
  - [ ] Metrics don't match - debugging steps
- [ ] **Maintenance schedule:** When to check selectors, update docs, etc.

### Team Training
- [ ] **Schedule demo:** Show team the dashboard
- [ ] **Explain metrics:** CM3%, how it's calculated
- [ ] **Q&A session:** Answer questions about data
- [ ] **Create runbook:** Step-by-step if system breaks

---

## 🚀 Launch & Handoff (Week 4-5)

### Pre-Launch Checklist
- [ ] **All tests passing** (unit and integration)
- [ ] **Documentation complete** and reviewed
- [ ] **Team trained** on dashboard usage
- [ ] **Backup/fallback plan documented** (what if automation breaks)
- [ ] **Support person assigned** (who to contact with questions)

### Launch
- [ ] **Start automated runs**
- [ ] **Monitor first 2 weeks:** Ensure no errors, data quality good
- [ ] **Weekly check-in:** Verify CSV exports happening (if manual)
- [ ] **Monthly review:** Does dashboard match manual calculations?

### Post-Launch (Month 2)
- [ ] **Gather feedback** from stakeholders
- [ ] **Identify improvements:**
  - [ ] Missing metrics?
  - [ ] Better visualizations?
  - [ ] Automation opportunities?
- [ ] **Plan Phase 2** (if needed):
  - [ ] Automate Amazon CSV exports
  - [ ] Add Shopify data (if expanding)
  - [ ] Add Walmart data (future)
  - [ ] Consider SP-API for Amazon (if manual becomes burden)

---

## 🎯 Success Criteria

The project is successful when:
- ✅ Dashboard automatically updates with data from all platforms
- ✅ Dashboard data matches manual calculations within 1-2%
- ✅ Team uses dashboard for weekly/monthly decisions
- ✅ Bev spends <5 min/week on data entry (down from 100+ min)
- ✅ CM3% and margins clearly tracked
- ✅ All team members understand metrics

---

## 📞 Points of Contact

| Role | Name | Email | Phone |
|------|------|-------|-------|
| Project Owner | [Name] | [Email] | [Phone] |
| Technical Lead | [Name] | [Email] | [Phone] |
| TikTok Access | [Name] | [Email] | [Phone] |
| Amazon Access | [Name] | [Email] | [Phone] |
| QuickBooks Access | [Name] | [Email] | [Phone] |

---

## 📅 Timeline Summary

```
Week 1:  Infrastructure setup + Selector mapping
Week 2:  Development (TikTok, QB extractors)
Week 3:  Testing + Dashboard output setup
Week 4:  Documentation + Team training + Launch
Week 5:  Monitor + First review
```

**Expected Go-Live Date:** [Date + 4 weeks from approval]

---

## ✋ Sign-Off

- [ ] **Project Owner:** I approve this plan and timeline
- [ ] **Technical Lead:** I can execute this plan
- [ ] **Finance/Data Lead:** This approach meets our needs
- [ ] **Bev (Data Entry):** I understand the process and can do CSV exports

---

## Notes

Add any additional context, decisions, or constraints here:

```
[Space for team notes]
```

