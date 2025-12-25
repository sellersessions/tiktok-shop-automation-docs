# n8n Workflow Mapping for Crafty Kit Dashboard
**Date:** 2025-12-25
**Status:** Ready for Phase 1 Implementation
**Source:** Official n8n Documentation + Context7 Research

---

## Overview

This document maps the specific n8n workflows needed for Phase 1 of the Crafty Kit dashboard automation. These workflows complement the Playwright extractors and provide the orchestration, data transformation, and notification layer.

---

## Phase 1: Amazon CSV → Notion Workflow

### Workflow Purpose
Automatically import Amazon CSV files from Google Drive, parse them, validate data, write to Notion, and send Slack notifications.

### Available n8n Nodes (Verified)
- **Google Drive Trigger** - Monitor folder for new CSV files
- **Google Drive File Node** - Extract file content and list files
- **Extract from File Node** - Parse CSV content into JSON
- **Code Node** - Custom data transformation and validation
- **Notion Node** - Write parsed data to Notion database
- **Slack Node** - Send notifications on success/failure
- **Webhook Node** - Receive data from external sources (Playwright)

### Workflow Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    PHASE 1 WORKFLOW                         │
└─────────────────────────────────────────────────────────────┘

Google Drive Folder
  ↓ (Files: Sales-2024-12.csv, Ads-2024-12.csv, FBT-2024-12.csv)

Google Drive Trigger Node
  ├─ Monitors: Crafty-Kit-Automation/Amazon-Reports/Sales-Reports/
  ├─ Trigger: On new file added (daily via cron)
  └─ Output: File ID, file name, file path

        ↓

Extract from File Node
  ├─ Input: File ID from trigger
  ├─ Operation: Extract from CSV
  └─ Output: Array of JSON objects (rows)

        ↓

Validate Data & Transform (Code Node)
  ├─ Validate: Check required columns
  ├─ Transform: Clean dates, format currency
  ├─ Enrich: Add source/timestamp metadata
  └─ Output: Clean JSON data + validation status

        ↓

Notion Database Node
  ├─ Resource: Database
  ├─ Operation: Create multiple pages
  ├─ Properties:
  │   ├─ Date (from CSV date field)
  │   ├─ Revenue (from CSV revenue field)
  │   ├─ Units Sold (from CSV units field)
  │   ├─ Source ("Amazon CSV Import")
  │   └─ Import Timestamp (auto-generated)
  └─ Output: Created page IDs

        ↓

Slack Notification Node
  ├─ Condition: If successful
  ├─ Message: "✓ Amazon CSV imported. X rows added to Notion."
  ├─ Channel: #automation-logs
  └─ Include: Import date, row count, any errors
```

---

## Workflow 1: Google Drive CSV Import (Sales Data)

### Workflow Configuration

```json
{
  "name": "Amazon Sales CSV to Notion Import",
  "type": "Workflow",
  "nodes": [
    {
      "name": "Google Drive Trigger",
      "type": "n8n-nodes-base.googleDriveTrigger",
      "parameters": {
        "folderId": "CRAFTY_KIT_SALES_FOLDER_ID",
        "event": "fileCreated",
        "triggerOn": "lastModification"
      },
      "credentials": {
        "googleDriveOAuth2Api": "YOUR_GOOGLE_DRIVE_CREDENTIALS"
      },
      "notes": "Triggers when new CSV file is added to Sales-Reports folder"
    },
    {
      "name": "Extract CSV Content",
      "type": "n8n-nodes-base.extractFromFile",
      "parameters": {
        "operation": "extractHtmlContent",
        "binaryPropertyName": "data",
        "extractionValues": {
          "values": [
            {
              "key": "salesData",
              "cssSelector": "tbody tr",
              "returnArray": true
            }
          ]
        },
        "options": {
          "useHeaderRow": true
        }
      },
      "notes": "Converts CSV rows into JSON array with headers as keys"
    },
    {
      "name": "Validate & Transform Data",
      "type": "n8n-nodes-base.code",
      "parameters": {
        "jsCode": `
// Parse CSV data from previous node
const data = $json.salesData;
const results = [];

data.forEach((row, index) => {
  try {
    // Validate required fields
    if (!row.Date || !row.Revenue || !row['Units Sold']) {
      console.log(\`Row \${index} missing required fields\`);
      return;
    }

    // Transform data
    const transformed = {
      date: new Date(row.Date).toISOString().split('T')[0],
      revenue: parseFloat(row.Revenue.replace(/[^0-9.]/g, '')),
      units: parseInt(row['Units Sold']),
      orders: parseInt(row.Orders || 0),
      traffic: parseInt(row.Traffic || 0),
      conversionRate: row['Conversion Rate']?.replace('%', '') || '0',
      source: 'Amazon CSV',
      importedAt: new Date().toISOString(),
      rowIndex: index
    };

    results.push(transformed);
  } catch (error) {
    console.error(\`Error processing row \${index}: \${error.message}\`);
  }
});

return {
  items: results,
  successCount: results.length,
  totalRows: data.length,
  errors: results.length < data.length
};
`
      },
      "notes": "Validates, cleans, and enriches CSV data before writing to Notion"
    },
    {
      "name": "Write to Notion Database",
      "type": "n8n-nodes-base.notion",
      "parameters": {
        "resource": "database",
        "databaseId": "CRAFTY_KIT_AMAZON_SALES_DB_ID",
        "operation": "create",
        "properties": {
          "mappings": [
            {
              "key": "Date",
              "pairedItem": {
                "item": 0
              },
              "value": "={{ $json.date }}"
            },
            {
              "key": "Revenue",
              "value": "={{ $json.revenue }}"
            },
            {
              "key": "Units Sold",
              "value": "={{ $json.units }}"
            },
            {
              "key": "Orders",
              "value": "={{ $json.orders }}"
            },
            {
              "key": "Traffic",
              "value": "={{ $json.traffic }}"
            },
            {
              "key": "Conversion Rate",
              "value": "={{ $json.conversionRate }}"
            },
            {
              "key": "Source",
              "value": "Amazon CSV"
            },
            {
              "key": "Import Status",
              "value": "imported"
            }
          ]
        }
      },
      "credentials": {
        "notionApi": "YOUR_NOTION_CREDENTIALS"
      },
      "notes": "Creates page for each CSV row in Notion database"
    },
    {
      "name": "Success Notification",
      "type": "n8n-nodes-base.slack",
      "parameters": {
        "operation": "message",
        "channel": "#automation-logs",
        "text": "✓ Amazon Sales CSV imported successfully\n\nDate: {{ $('Validate & Transform Data').json.date }}\nRows Imported: {{ $('Validate & Transform Data').json.successCount }}\nTotal Rows: {{ $('Validate & Transform Data').json.totalRows }}"
      },
      "credentials": {
        "slackApi": "YOUR_SLACK_CREDENTIALS"
      },
      "notes": "Notifies team of successful import"
    }
  ]
}
```

---

## Workflow 2: Webhook Receiver for Playwright Data

### Purpose
Receive extracted data from Playwright agents via webhook, validate, and write to Notion.

### Configuration

```json
{
  "name": "Playwright Data Webhook Receiver",
  "type": "Workflow",
  "nodes": [
    {
      "name": "Data Webhook",
      "type": "n8n-nodes-base.webhook",
      "parameters": {
        "httpMethod": "POST",
        "path": "crafty-kit/playwright-data",
        "responseMode": "immediately",
        "responseCode": 200,
        "responseData": {
          "status": "received",
          "timestamp": "{{ Date.now() }}"
        }
      },
      "notes": "Entry point for Playwright agent data. Returns 200 immediately for fire-and-forget"
    },
    {
      "name": "Validate Webhook Payload",
      "type": "n8n-nodes-base.code",
      "parameters": {
        "jsCode": `
// Validate incoming data structure
const data = $json.body;

if (!data.source || !data.data || !data.timestamp) {
  throw new Error('Invalid webhook payload: missing required fields');
}

if (!['tiktok', 'quickbooks', 'amazon'].includes(data.source)) {
  throw new Error('Invalid source: must be tiktok, quickbooks, or amazon');
}

return {
  source: data.source,
  dataType: data.dataType || 'unknown',
  payload: data.data,
  receivedAt: new Date().toISOString(),
  valid: true
};
`
      },
      "notes": "Validates webhook data before processing"
    },
    {
      "name": "Route by Source",
      "type": "n8n-nodes-base.switch",
      "parameters": {
        "value1": "={{ $json.source }}",
        "rules": {
          "rules": [
            {"value2": "tiktok", "output": 0},
            {"value2": "quickbooks", "output": 1},
            {"value2": "amazon", "output": 2}
          ]
        }
      },
      "notes": "Routes to different handlers based on data source"
    },
    {
      "name": "Process TikTok Data",
      "type": "n8n-nodes-base.notion",
      "parameters": {
        "operation": "create",
        "databaseId": "TIKTOK_DATABASE_ID",
        "properties": {
          "mappings": [
            {"key": "Period", "value": "={{ $json.payload.period }}"},
            {"key": "GMV", "value": "={{ $json.payload.gmv }}"},
            {"key": "COGS", "value": "={{ $json.payload.cogs }}"},
            {"key": "CM3%", "value": "={{ $json.payload.cm3_percent }}"},
            {"key": "Data Source", "value": "Playwright"},
            {"key": "Extracted At", "value": "={{ $json.receivedAt }}"}
          ]
        }
      },
      "notes": "TikTok data handler - branch 0"
    },
    {
      "name": "Process QuickBooks Data",
      "type": "n8n-nodes-base.notion",
      "parameters": {
        "operation": "create",
        "databaseId": "QUICKBOOKS_DATABASE_ID",
        "properties": {
          "mappings": [
            {"key": "Period", "value": "={{ $json.payload.period }}"},
            {"key": "Total Revenue", "value": "={{ $json.payload.total_revenue }}"},
            {"key": "Net Income", "value": "={{ $json.payload.net_income }}"},
            {"key": "Data Source", "value": "Playwright"},
            {"key": "Extracted At", "value": "={{ $json.receivedAt }}"}
          ]
        }
      },
      "notes": "QuickBooks data handler - branch 1"
    },
    {
      "name": "Process Amazon Data",
      "type": "n8n-nodes-base.notion",
      "parameters": {
        "operation": "create",
        "databaseId": "AMAZON_DATABASE_ID",
        "properties": {
          "mappings": [
            {"key": "Date", "value": "={{ $json.payload.date }}"},
            {"key": "Revenue", "value": "={{ $json.payload.revenue }}"},
            {"key": "Units", "value": "={{ $json.payload.units }}"},
            {"key": "Data Source", "value": "Playwright"},
            {"key": "Extracted At", "value": "={{ $json.receivedAt }}"}
          ]
        }
      },
      "notes": "Amazon data handler - branch 2"
    }
  ]
}
```

---

## Workflow 3: Slack Notifications & Summary Reports

### Purpose
Aggregate daily data and send team summaries to Slack.

### Configuration

```json
{
  "name": "Daily Slack Summary Report",
  "type": "Workflow",
  "trigger": "Schedule",
  "parameters": {
    "triggerType": "cron",
    "cronExpression": "0 9 * * MON-FRI"  // 9 AM weekdays
  },
  "nodes": [
    {
      "name": "Query Notion for Today's Data",
      "type": "n8n-nodes-base.notion",
      "parameters": {
        "resource": "database",
        "databaseId": "CONSOLIDATED_DATA_VIEW_ID",
        "operation": "query",
        "filter": {
          "and": [
            {
              "property": "Extracted At",
              "date": {
                "on_or_after": "={{ $today }}"
              }
            }
          ]
        }
      },
      "notes": "Fetches all data extracted today from all sources"
    },
    {
      "name": "Calculate Metrics",
      "type": "n8n-nodes-base.code",
      "parameters": {
        "jsCode": `
const pages = $json.results || [];

const summary = {
  totalRevenue: 0,
  tiktokRevenue: 0,
  amazonRevenue: 0,
  totalUnits: 0,
  sources: {}
};

pages.forEach(page => {
  const props = page.properties;

  if (props.Revenue?.number) {
    summary.totalRevenue += props.Revenue.number;

    if (props.Source?.select?.name === 'TikTok') {
      summary.tiktokRevenue += props.Revenue.number;
    } else if (props.Source?.select?.name === 'Amazon') {
      summary.amazonRevenue += props.Revenue.number;
    }
  }

  if (props['Units Sold']?.number) {
    summary.totalUnits += props['Units Sold'].number;
  }
});

return {
  reportDate: new Date().toLocaleDateString(),
  dataPoints: pages.length,
  ...summary
};
`
      },
      "notes": "Aggregates metrics for the summary"
    },
    {
      "name": "Send Slack Summary",
      "type": "n8n-nodes-base.slack",
      "parameters": {
        "operation": "message",
        "channel": "#crafty-kit-daily-summary",
        "attachments": [
          {
            "color": "#36a64f",
            "title": "Daily Revenue Summary",
            "title_link": "NOTION_DASHBOARD_URL",
            "text": "Today's Performance Across All Platforms",
            "fields": [
              {
                "title": "Total Revenue",
                "value": "${{ $json.totalRevenue.toFixed(2) }}",
                "short": true
              },
              {
                "title": "Total Units Sold",
                "value": "{{ $json.totalUnits }}",
                "short": true
              },
              {
                "title": "TikTok Revenue",
                "value": "${{ $json.tiktokRevenue.toFixed(2) }}",
                "short": true
              },
              {
                "title": "Amazon Revenue",
                "value": "${{ $json.amazonRevenue.toFixed(2) }}",
                "short": true
              },
              {
                "title": "Data Sources Synced",
                "value": "{{ $json.dataPoints }} entries",
                "short": false
              }
            ],
            "footer": "Crafty Kit Automation",
            "ts": "{{ Math.floor(Date.now() / 1000) }}"
          }
        ]
      },
      "notes": "Posts formatted summary to Slack daily"
    }
  ]
}
```

---

## Data Validation Rules (Code Node Template)

```javascript
/**
 * Validates Amazon CSV data before writing to Notion
 * Returns validation result and cleaned data
 */

const validateAmazonSalesData = (row) => {
  const errors = [];

  // Required fields
  if (!row.Date) errors.push('Missing Date');
  if (!row.Revenue) errors.push('Missing Revenue');
  if (!row['Units Sold']) errors.push('Missing Units Sold');

  // Data type validation
  if (isNaN(Date.parse(row.Date))) errors.push('Invalid date format');
  if (isNaN(parseFloat(row.Revenue))) errors.push('Revenue must be numeric');
  if (isNaN(parseInt(row['Units Sold']))) errors.push('Units must be numeric');

  // Range validation
  const revenue = parseFloat(row.Revenue);
  if (revenue < 0) errors.push('Revenue cannot be negative');
  if (revenue > 1000000) errors.push('Revenue exceeds reasonable maximum');

  return {
    valid: errors.length === 0,
    errors: errors,
    data: {
      date: new Date(row.Date).toISOString().split('T')[0],
      revenue: parseFloat(row.Revenue),
      units: parseInt(row['Units Sold']),
      orders: parseInt(row.Orders || 0),
      traffic: parseInt(row.Traffic || 0)
    }
  };
};
```

---

## Required Notion Database Properties

### Amazon Sales Database
| Property | Type | Description |
|----------|------|-------------|
| Date | Date | Sale date |
| Revenue | Number | Daily revenue |
| Units Sold | Number | Units sold |
| Orders | Number | Number of orders |
| Traffic | Number | Unique visitors |
| Conversion Rate | Text | Conversion percentage |
| Source | Select | "Amazon CSV" |
| Import Status | Select | "imported" / "error" |

### TikTok Data Database
| Property | Type | Description |
|----------|------|-------------|
| Period | Text | Month/week (Nov 2024) |
| GMV | Number | Gross Merchandise Value |
| COGS | Number | Cost of goods |
| CM3% | Number | Contribution margin % |
| Data Source | Select | "Playwright" |
| Extracted At | Date | When data was pulled |

### QuickBooks Data Database
| Property | Type | Description |
|----------|------|-------------|
| Period | Text | Reporting period |
| Total Revenue | Number | P&L total revenue |
| Net Income | Number | P&L net income |
| Expenses | Number | Total expenses |
| Data Source | Select | "Playwright" |
| Extracted At | Date | When data was pulled |

---

## Credentials Required

- **Google Drive** - OAuth2 for CSV file access
- **Notion** - API token for database writes
- **Slack** - OAuth2 or webhook for notifications
- **n8n** - Instance URL and API credentials if self-hosted

---

## Testing Workflow (Pre-Production)

```json
{
  "name": "Test Workflow - Dry Run",
  "nodes": [
    {
      "name": "Test CSV File",
      "type": "n8n-nodes-base.googleDrive",
      "parameters": {
        "operation": "get",
        "fileId": "TEST_FILE_ID"
      },
      "notes": "Use a test CSV file first"
    },
    {
      "name": "Extract & Validate",
      "type": "n8n-nodes-base.extractFromFile",
      "parameters": {}
    },
    {
      "name": "Log Results (Don't Write)",
      "type": "n8n-nodes-base.code",
      "parameters": {
        "jsCode": `
return {
  message: "Test Results - No data written",
  rowCount: $json.length,
  firstRow: $json[0],
  timestamp: new Date().toISOString()
};
`
      }
    },
    {
      "name": "Send Test Notification",
      "type": "n8n-nodes-base.slack",
      "parameters": {
        "channel": "#test-automation",
        "text": "Test workflow executed successfully. Results: {{ $json }}"
      }
    }
  ]
}
```

---

## Timeline for Phase 1

| Step | Task | Duration | Dependencies |
|------|------|----------|--------------|
| 1 | Create Notion database schema | 1 day | Team approval |
| 2 | Set up Google Drive folder structure | 1 day | Folder created |
| 3 | Build Workflow 1 (CSV import) | 2 days | Notion schema ready |
| 4 | Test with sample CSV files | 1 day | Workflow 1 built |
| 5 | Deploy to production | 1 day | Tests passing |
| 6 | Build Workflow 2 (Webhook receiver) | 1 day | Production deploy complete |
| 7 | Build Workflow 3 (Slack summaries) | 1 day | Workflow 2 complete |

**Total: 4-5 working days**

---

## Key Success Metrics

- ✅ CSV files detected and imported within 5 minutes of upload
- ✅ 100% data accuracy (zero mismatches vs. source files)
- ✅ Zero data loss (all rows processed)
- ✅ Slack notifications sent within 30 seconds of import completion
- ✅ Database queries complete in under 2 seconds
- ✅ No duplicate entries in Notion

---

## Next Steps

1. **Team Approval** - Review this workflow mapping and approve Phase 1 approach
2. **Create Notion Schema** - Set up database with properties defined above
3. **Set up Google Drive Folder** - Create structure for CSV imports
4. **Build Workflow 1** - Implement and test Amazon CSV import
5. **Go Live** - Deploy to production and monitor for 1 week
6. **Phase 2** - Build Playwright extractors for TikTok and QuickBooks

---

**Document Status:** Ready for Phase 1 Implementation
**Created:** 2025-12-25
**Next Review:** After Phase 1 approval
