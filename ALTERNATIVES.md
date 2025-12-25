# Alternative Approaches & Decision Framework

**Date:** 2025-12-25
**Purpose:** Evaluate different paths for data extraction, particularly Amazon Seller Central

---

## The Amazon Seller Central Question

We have three viable paths. Each has trade-offs. This document helps the team decide.

---

## Option 1: Direct Browser Automation (Most Convenient)

### How It Works
```
Playwright logs into Amazon Seller Central with stored credentials
    ↓
Navigate to Business Reports
    ↓
Extract sales, traffic, orders, ad spend data
    ↓
Parse data and insert into dashboard
```

### Pros ✅
- Fully automated, no manual steps
- Data pulls daily without user intervention
- All data sources in one automation pipeline
- Fastest implementation (1-2 days)
- Same pattern as TikTok & QuickBooks

### Cons ❌
- **Security Risk:** Personal Amazon login stored in automation system
- **Compliance:** If credentials leak, attacker has access to all seller data, financials, payouts
- **Dependency:** System reliability depends on Amazon not blocking logins
- **Fragility:** Session expires frequently (requires fallback re-login)
- **Audit:** Hard to track who/what accessed data and when

### When to Use This
- Small, internal-only automation (not shared widely)
- Non-sensitive data extraction only
- Team has strong security infrastructure already
- Risk tolerance is high

### Risk Assessment
🔴 **Medium-High Risk** - Not recommended for production

---

## Option 2: CSV Export → Google Drive (Recommended)

### How It Works

#### Manual Export (Immediate, 5 min/week)
```
User: Login to Amazon Seller Central
    ↓
User: Navigate to Business Reports → Sales & Traffic
    ↓
User: Click "Export" → Save CSV to Google Drive (shared folder)
    ↓
User: Repeat for Advertising Console & FBT costs
    ↓
Playwright: Check Google Drive for new CSVs
    ↓
Playwright: Parse CSVs and extract data
    ↓
Dashboard: Updated with Amazon data
```

#### Automated Export (Requires Amazon Feature)
```
Amazon scheduled reports → Automatically email CSVs
    OR
Google Drive API → Auto-download from Amazon account
    ↓
Playwright: Picks up CSVs
    ↓
Dashboard: Updated
```

### Pros ✅
- **No personal credentials in automation system**
- **Audit trail:** Easy to see who exported what data
- **Security:** Credentials stay with user, not stored in code
- **Compliance:** Meets best practices for data handling
- **Control:** User can see exactly what data is shared
- **Easy setup:** Can start today with manual exports
- **Can become automated:** Upgrade to scheduled exports later

### Cons ❌
- Manual export required (5 min/week) if not automated
- Small delay in data freshness (if manual weekly export)
- Requires Google Drive folder setup
- Extra step in pipeline compared to fully automated

### Timeline
- **Immediate:** Manual exports (5 min/week, 15 min/month)
- **Phase 2:** Investigate Amazon's automated export options
- **Phase 3:** Optional - move to API if team wants full automation

### Setup Required
1. Create shared Google Drive folder: `Crafty-Kit-Automation/Amazon-Reports/`
2. User logs into Amazon → Business Reports
3. Weekly/monthly: Export CSVs to folder
4. Playwright script picks up files
5. Parse & integrate into dashboard

### Risk Assessment
🟢 **Low Risk** - Recommended approach

---

## Option 3: Amazon Selling Partner API (Most Official)

### How It Works
```
Amazon approves developer account
    ↓
Set up OAuth flow with business account
    ↓
Playwright or backend calls Amazon SP-API
    ↓
Extract data directly from API endpoints
    ↓
Dashboard receives clean JSON data
```

### Pros ✅
- Official Amazon integration
- Most secure approach (OAuth tokens, not passwords)
- Fully automated, no manual steps
- Best for scale (if expanding to multiple sellers)
- Amazon handles authentication/security
- Future-proof if API improves

### Cons ❌
- **2-4 weeks** for Amazon to approve developer account
- Requires business account (not personal seller account)
- More complex setup (OAuth, token management)
- Need to write custom API client code
- Current wait time: Unknown (could be 4+ weeks)
- Not viable for immediate deployment

### Timeline
- Week 1-2: Apply for developer access, provide business info
- Week 3-4: Amazon reviews (approval not guaranteed)
- Week 4-5: Build API integration (if approved)
- Week 5-6: Full automation live

### When to Use This
- Long-term, strategic automation (6+ months)
- Expanding to multiple seller accounts
- Compliance requires official integration
- Plan ahead with 4-6 week timeline

### Risk Assessment
🟢 **Low Risk** - Most secure, but slowest

---

## Hybrid Approach (Recommended Path)

### Phase 1 (Now): CSV → Google Drive
- TikTok: Direct automation ✅
- Amazon: Manual CSV export to Google Drive 📁
- QuickBooks: Direct automation ✅
- **Timeline:** 3-4 weeks
- **Cost:** Free
- **Effort:** Minimal manual work (5 min/week)

### Phase 2 (Month 2): Investigate Automation Options
- Check if Amazon offers scheduled CSV export
- Evaluate if moving to SP-API is worth 4-week wait
- Decide on long-term strategy

### Phase 3 (Month 3+): Optimize
- If manual CSV works well: Keep it, maybe add reminder automation
- If Amazon automation available: Implement it
- If SP-API approved: Consider migration

**Benefits:**
- Get working dashboard in 3 weeks (not 8 weeks)
- Reduce security risk immediately
- Keep options open for future optimization
- Start small, scale smartly

---

## Data Freshness Comparison

| Approach | Freshness | Update Frequency | Lag |
|----------|-----------|------------------|-----|
| Direct Browser | Daily | Every 24 hours | 0-24 hours |
| CSV Google Drive (manual) | Weekly | Once per week | 0-7 days |
| CSV Google Drive (auto) | Daily | Every 24 hours | 0-24 hours |
| SP-API | Real-time | Hourly possible | <1 hour |

**For Crafty Kit:** Weekly data is probably fine (they're currently monthly).

---

## Cost Comparison

| Approach | Setup Cost | Monthly Cost | Effort |
|----------|-----------|--------------|--------|
| Direct Browser | 0 | 0 | Minimal (1 setup) |
| CSV → Google Drive | 0 | 0 | Low (5 min/week) |
| SP-API | 0 | 0* | High (setup) |

*Potential API fees in future, currently free tier available

---

## Security Comparison

| Approach | Credential Risk | Data Exposure | Audit Trail | Recommendation |
|----------|---|---|---|---|
| Direct Browser | 🔴 High | Broad access | Poor | ❌ Not recommended |
| CSV → Google Drive | 🟢 None | Limited | Good | ✅ Recommended |
| SP-API | 🟢 None | Limited | Excellent | ✅ Also good |

---

## Implementation Effort (Weeks)

```
Direct Browser:     [████░░░░░░░░░░░░]  1-2 weeks
CSV Google Drive:   [██░░░░░░░░░░░░░░░]  3-4 weeks (incl. setup)
SP-API:             [████████████░░░░░░]  5-8 weeks (with approval)
```

---

## Decision Matrix

**Use this to decide which approach:**

### Choose CSV → Google Drive If:
- ✅ You want it working in 3-4 weeks
- ✅ You're concerned about security
- ✅ You want minimal manual work (5 min/week)
- ✅ You want to start immediately
- **→ RECOMMENDED**

### Choose Direct Browser If:
- ✅ You're in a hurry (< 1 week)
- ✅ Security is not a concern
- ✅ You have full control of the automation system
- ✅ You can monitor session failures
- ❌ Not recommended for business use

### Choose SP-API If:
- ✅ You want official Amazon integration
- ✅ You can wait 4-8 weeks
- ✅ You have business account access
- ✅ You plan multi-seller scaling later
- ✅ Compliance requirements demand it

---

## Recommended Decision

### For Crafty Kit: CSV → Google Drive

**Why:**
1. Works immediately (no 4-week approval wait)
2. Separates credentials from automation
3. Easy audit trail (who exported when)
4. Minimal manual effort (5 min/week)
5. Can upgrade to automation later
6. Low risk, low cost
7. Aligns with security best practices

**Execution:**
- Week 1-2: Map TikTok & QuickBooks selectors, build extractors
- Week 2-3: Set up Google Drive, test CSV import pipeline
- Week 3-4: Integrate everything, test end-to-end
- Week 4+: Manual CSV exports (5 min/week) until automation desired

**Future Option:**
- Month 2: Investigate if Amazon offers scheduled reports
- Month 3: Consider SP-API if Amazon automation not available

---

## Questions for Team Discussion

1. **Is manual CSV export acceptable?** (5 min/week)
2. **Do we have business account access for SP-API later?**
3. **What's the security posture of the organization?**
4. **Can we wait until Month 2 to optimize Amazon further?**
5. **Who will be responsible for weekly CSV exports?**

---

## Next Steps

1. **Review this document** with team
2. **Make decision** on Amazon approach
3. **If CSV:** Set up Google Drive folder
4. **If Direct:** Accept security risk (not recommended)
5. **If SP-API:** Start approval process (4-week wait)
6. **Proceed with implementation** per timeline above

