# Browser-Based Automation Access Mapping

**Project:** Crafty Kit CEO Dashboard
**Created:** 2025-12-25
**Status:** Assessment & Planning Phase
**Owner:** [Team Lead Name]

---

## Overview

This folder documents all **access touchpoints** for automating data extraction from three major platforms:
- 🔵 **TikTok Shop**
- 🟢 **Amazon Seller Central**
- 🟡 **QuickBooks Online**

Instead of building complex API integrations (which require approvals, OAuth flows, and developer accounts), we're mapping **browser-based automation** using Playwright.

**Reference Implementation:** Agent 10 (WordPress + ConvertKit automation) - proven pattern in our codebase.

---

## Key Access Question for the Team

For each platform, we need to decide:

### **Option A: Direct Browser Automation** ✅
- User logs in once to dashboard
- Browser session persists (cookies stored locally)
- Playwright script navigates and scrapes data automatically
- **Best for:** TikTok, QuickBooks
- **Setup time:** 1-2 days per platform

### **Option B: CSV Export → Google Drive** 📁
- User manually exports reports to CSV (or schedules automated export)
- Google Drive folder syncs with central location
- Playwright picks up CSV files and imports them
- **Best for:** Amazon Seller Central (for security/compliance)
- **Setup time:** 2-3 hours + Google Drive API config
- **Benefit:** Separates user credentials from automation layer

### **Hybrid Approach** 🔀
- TikTok: Direct automation
- Amazon: CSV export path
- QuickBooks: Direct automation

---

## What's in This Folder

| File | What You'll Find |
|------|------------------|
| **PLATFORM-ASSESSMENT.md** | Detailed analysis of each platform's accessibility |
| **ACCESS-MAPPING.md** | Exact scraping touchpoints (URLs, selectors, data flows) |
| **ALTERNATIVES.md** | Alternative approaches (Google Drive CSV, API hybrid, etc.) |
| **IMPLEMENTATION-CHECKLIST.md** | Specific action items for the team |
| **ARCHITECTURE.md** | Code patterns & technical design |

---

## Quick Status: What's Ready vs. Needs Discussion

### 🟢 TikTok Shop - Ready for Automation
- Dashboard is web-based and stable
- Data in accessible HTML tables
- Clear navigation flow
- **Status:** Ready to map selectors & start building
- **Access needed:** TikTok Shop login credentials

### 🟡 Amazon Seller Central - Needs Team Decision
- Technically easy to automate
- **Issue:** Using personal login for production automation = potential security/compliance concern
- **Recommended approach:** Export reports to CSV → Google Drive → Playwright picks up
- **Alternative:** Use business account with proper API setup (takes longer)
- **Status:** Awaiting team decision on approach
- **Access needed:** Decision on CSV export path

### 🟢 QuickBooks Online - Ready for Automation
- Reports are standard web interface
- Stable selectors (less UI churn than other platforms)
- Data in clean HTML tables
- **Status:** Ready to map selectors & start building
- **Access needed:** QuickBooks login credentials

---

## How It Works (Simplified)

```
Step 1: One-Time Login
  User logs into each platform manually
  ↓
  Browser saves cookies & session tokens locally

Step 2: Scheduled Automation
  Every day/week/month:
  ├─ TikTok: Playwright logs in (auto from saved session)
  │  └─ Extract monthly performance, daily sales, affiliate metrics
  ├─ Amazon: Playwright picks up CSV from Google Drive
  │  └─ Parse revenue, units, ad spend, FBT costs
  └─ QuickBooks: Playwright logs in (auto from saved session)
     └─ Extract P&L, external expenses

Step 3: Data Assembly
  All sources combined into:
  ├─ Dashboard view
  ├─ Spreadsheet export
  └─ Automated CM3 calculations
```

---

## Document Hierarchy

**Start here:** → **PLATFORM-ASSESSMENT.md** (high-level overview)
**Then review:** → **ALTERNATIVES.md** (Amazon approach decision)
**For details:** → **ACCESS-MAPPING.md** (technical touchpoints)
**For action:** → **IMPLEMENTATION-CHECKLIST.md** (what to do next)

---

## Key Questions for Team Discussion

- [ ] **Amazon approach:** CSV export to Google Drive (recommended) OR direct login?
- [ ] **TikTok access:** Do we have active TikTok Shop account credentials?
- [ ] **QuickBooks access:** Personal account or business account?
- [ ] **Data destination:** Where should final data live? (Spreadsheet, Notion, Airtable, custom dashboard?)
- [ ] **Update frequency:** Daily, weekly, or monthly automation runs?
- [ ] **Credential ownership:** Who controls login credentials for each platform?
- [ ] **Fallback plan:** If automation breaks, what's the manual backup process?

---

## Risks & How We'll Handle Them

| Risk | Severity | How We Mitigate |
|------|----------|-----------------|
| Session expires mid-automation | 🟡 Medium | Playwright detects login page & re-prompts user |
| AWS/platform blocks repeated logins | 🟡 Medium | Test thoroughly; space out requests; use proper User-Agent |
| Selectors change (platform UI update) | 🟡 Medium | Document all selectors; monitor for changes monthly |
| 2FA required each time | 🟡 Medium | Complete 2FA once, stored in persistent browser profile |
| Security: personal credentials in automation | 🔴 High | **Use CSV export for Amazon** (separates credentials) |

---

## Architecture Pattern

We're following the same pattern as **Agent 10** (which automates WordPress + ConvertKit):

```
CraftyKitBrowserManager (Persistent Session Storage)
│
├─ TikTok Profile
│  └─ Cookies, 2FA tokens, session state
├─ Amazon Profile
│  └─ (Optional - if not using CSV approach)
└─ QuickBooks Profile
   └─ Cookies, 2FA tokens, session state

↓

DataExtractors (Scraping Logic)
├─ TikTokExtractor
│  ├─ Monthly performance table
│  ├─ Daily sales by SKU
│  └─ Affiliate metrics
├─ AmazonExtractor (if direct) OR CSVParser (if Google Drive)
│  ├─ Sales data
│  ├─ Ad spend
│  └─ FBT costs
└─ QuickBooksExtractor
   ├─ P&L summary
   └─ Categorized expenses

↓

DashboardAssembler
├─ Combine all sources by date
├─ Calculate missing metrics (CM3%)
├─ Validate data quality
└─ Export to destination
```

---

## Timeline Estimate

**IF CSV approach for Amazon:**
- Week 1: Map TikTok & QuickBooks selectors
- Week 2: Build & test extractors
- Week 3: Set up Google Drive CSV pipeline
- Week 4: Full integration & testing

---

## Next Steps

1. **Read PLATFORM-ASSESSMENT.md** - Understand each platform
2. **Read ALTERNATIVES.md** - Discuss Amazon approach
3. **Schedule team meeting** - Make decisions on open questions
4. **Assign selectors mapping** - TikTok & QuickBooks
5. **Set up Google Drive** - If using CSV approach
6. **Start implementation** - Week of [DATE]

---

## Contact & Approval

**Prepared by:** Claude Code
**For:** Crafty Kit (Phipps Automation)
**Shared with:** [Team members]
**Approval needed from:** [Manager/Owner]
**Last Updated:** 2025-12-25

---

*This is a planning document. Technical implementation will begin after team approval.*
