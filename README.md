🎓 Academic Intervention MCP Agent

An AI-powered student risk intervention system built with n8n + Claude Sonnet 4 that automatically analyzes student performance data and triggers the right interventions — zero manual decision-making required.


📸 Architecture Overview
POST /webhook/student-risk-mcp
           │
           ▼
  ┌─────────────────┐
  │  Webhook Trigger │  ← Receives student JSON data
  └────────┬────────┘
           │
           ▼
  ┌─────────────────┐
  │  Prepare Context │  ← Formats data for Claude
  └────────┬────────┘
           │
           ▼
  ┌─────────────────────────────────┐
  │       Claude AI Agent           │  ← Decision Engine
  │       (Claude Sonnet 4)         │
  │                                 │
  │  Analyzes risk level and calls  │
  │  the appropriate MCP tools      │
  └──────────────┬──────────────────┘
                 │
    ┌────────────┼────────────┐
    ▼            ▼            ▼
 [Tools]      [Tools]      [Tools]
notify_      log_audit   update_
advisor                   sheet
notify_      send_sms    send_
parent                    slack
create_      generate_
calendar     pdf

🧠 How It Works
The system follows a 3-layer architecture:
Layer 1 — Data Intake
A webhook endpoint receives student performance data as JSON. Compatible with any Student Information System (SIS), Google Forms, Typeform, or custom app.
Layer 2 — AI Decision Engine
Claude Sonnet 4 reads the full student profile and applies intervention rules autonomously:
Risk LevelActions Triggered🔴 Highnotify_advisor + notify_parent + send_sms + create_calendar + send_slack + generate_pdf + log_audit + update_sheet🟡 Mediumnotify_advisor + log_audit + update_sheet🟢 Lowlog_audit + update_sheet🔴 High + score > 6All High actions + SMS + parent email
Layer 3 — MCP Tool Execution
8 modular sub-workflows act as callable tools. Claude calls them one by one with the appropriate parameters. Each sub-workflow is independent, testable, and replaceable.

🛠️ Tech Stack
LayerTechnologyWorkflow Orchestrationn8n (self-hosted)AI Decision EngineClaude Sonnet 4 via Anthropic APIAgent Frameworkn8n LangChain Agent NodeEmail NotificationsGmail API (OAuth2)Student TrackerGoogle Sheets APIMeeting SchedulingGoogle Calendar APISMS AlertsTwilioTeam AlertsSlack APIPDF ReportsPDF Generation Sub-workflowAPI TestingPostman

📁 Project Structure
academic-intervention-mcp/
│
├── workflows/
│   ├── main/
│   │   └── mcp_agent_workflow.json        # Main orchestration workflow
│   │
│   └── sub-workflows/
│       ├── notify_advisor.json            # Gmail → Advisor
│       ├── notify_parent.json             # Gmail → Parent
│       ├── create_calendar_event.json     # Google Calendar meeting
│       ├── generate_pdf_report.json       # PDF report generation
│       ├── send_slack_alert.json          # Slack channel alert
│       ├── send_sms.json                  # Twilio SMS
│       ├── log_audit.json                 # Audit log → Google Sheets
│       └── update_google_sheet.json       # Risk tracker → Google Sheets
│
├── postman/
│   └── student_risk_api.json             # Postman collection for testing
│
├── docs/
│   └── architecture.png                  # Architecture diagram
│
└── README.md

🚀 Getting Started
Prerequisites

n8n self-hosted (v2.7.0+)
Anthropic API key
Google Cloud project with Gmail + Calendar + Sheets APIs enabled
Twilio account (for SMS)
Slack workspace + bot token

Installation
1. Clone the repository
bashgit clone https://github.com/yourusername/academic-intervention-mcp.git
cd academic-intervention-mcp
```

**2. Import workflows into n8n**
- Go to n8n → **Workflows** → **Import**
- Import `main/mcp_agent_workflow.json` first
- Import all 8 sub-workflows from `sub-workflows/`

**3. Set up credentials in n8n**
```
Settings → Credentials → Add Credential

Required:
├── Anthropic API         → Your Anthropic API key
├── Google OAuth2         → Gmail + Sheets + Calendar
├── Twilio                → Account SID + Auth Token
└── Slack API             → Bot token
4. Activate all sub-workflows

⚠️ Critical: Every sub-workflow MUST be set to Active before the main workflow can call it as a tool.

5. Update workflow IDs in main workflow
Open mcp_agent_workflow.json and replace placeholder IDs:
json"NOTIFY_ADVISOR_WORKFLOW_ID"   → your actual workflow ID
"NOTIFY_PARENT_WORKFLOW_ID"    → your actual workflow ID
"CREATE_CALENDAR_WORKFLOW_ID"  → your actual workflow ID
"GENERATE_PDF_WORKFLOW_ID"     → your actual workflow ID
"SEND_SLACK_WORKFLOW_ID"       → your actual workflow ID
"SEND_SMS_WORKFLOW_ID"         → your actual workflow ID
"LOG_AUDIT_WORKFLOW_ID"        → your actual workflow ID
"UPDATE_SHEET_WORKFLOW_ID"     → your actual workflow ID
```

**6. Activate the main workflow**

---

## 📬 API Usage

### Endpoint
```
POST https://your-n8n-domain.com/webhook/student-risk-mcp
Content-Type: application/json
Request Body
json{
  "student_name": "John Doe",
  "student_id": "STU-2024-001",
  "riskLevel": "High",
  "riskScore": 8,
  "advisor_email": "advisor@school.edu",
  "parent_email": "parent@gmail.com",
  "parent_phone": "+1234567890",
  "recent_grades": {
    "Math": "D",
    "English": "C",
    "Science": "F"
  },
  "attendance_rate": 65,
  "missing_assignments_count": 7,
  "notes": "Student has been absent frequently"
}
Response
json{
  "status": "success",
  "agent_response": "Analyzed student John Doe (High Risk, Score: 8). Triggered: notify_advisor, notify_parent, send_sms, create_calendar, send_slack, generate_pdf, log_audit, update_google_sheet. Reasoning: Score > 6 with attendance at 65% and 7 missing assignments requires full intervention protocol.",
  "timestamp": "2026-03-02T13:25:29.000Z"
}
```

---

## ⚠️ Common Issues & Fixes

### Sub-workflow not executing
```
Error: Workflow is not active and cannot be executed
Fix: Go to each sub-workflow → toggle Active switch ON
```

### Data not reaching Gmail / other nodes
```
Error: Cannot read properties of undefined (reading 'split')
Fix: Add a Code node after Execute Workflow Trigger to parse incoming data
javascriptconst raw = $input.first().json;
let data = {};

try {
  if (raw.query && typeof raw.query === 'string') {
    data = JSON.parse(raw.query);
  } else if (raw.query && typeof raw.query === 'object') {
    data = raw.query;
  } else {
    data = raw;
  }
} catch(e) {
  data = raw;
}

return [{ json: data }];
```

### Gmail OAuth error
```
Error: Refresh token is invalid or expired
Fix: Delete Gmail credential in n8n → reconnect via Google OAuth
     Ensure redirect URI is added in Google Cloud Console
```

### Code node syntax error
```
Error: Invalid or unexpected token
Fix: Smart/curly quotes got pasted instead of straight quotes
     Retype quotes manually inside n8n's code editor

🔄 Extending This Project
This architecture is reusable beyond education. Swap the use case by changing:

The webhook input fields
Claude's decision rules in the prompt
The sub-workflow actions

DomainRisk InputActionsEdTechStudent grades + attendanceEmail advisor, schedule meetingSaaSCustomer churn scoreEmail CSM, Slack alert, create taskHealthcarePatient vitals deviationAlert doctor, update EHR, SMS patientFinanceTransaction anomaly scoreFlag account, notify compliance, log

📄 License
MIT License — free to use, modify, and distribute.

🙌 Contributing
Pull requests are welcome. For major changes, open an issue first to discuss what you'd like to change.

⭐ Star this repo if it helped you build something cool!

Built with n8n + Claude Sonnet 4 | Anthropic API | Google Workspace | Twilio | Slack
