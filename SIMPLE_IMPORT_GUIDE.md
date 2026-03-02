# 📋 SIMPLE IMPORT CHECKLIST - Follow This Exactly!

## ✅ YOU HAVE 9 JSON FILES:

### 8 Sub-Workflow Files:
1. `mcp_tool_notify_advisor.json`
2. `mcp_tool_notify_parent.json`
3. `mcp_tool_calendar.json`
4. `mcp_tool_pdf.json`
5. `mcp_tool_slack.json`
6. `mcp_tool_sms.json`
7. `mcp_tool_log_audit.json`
8. `mcp_tool_update_sheet.json`

### 1 Main Workflow File:
9. `mcp_agent_workflow.json`

---

## 🚀 STEP-BY-STEP IMPORT PROCESS

### PHASE 1: Import Sub-Workflows (Files 1-8)

For EACH of the 8 sub-workflow files, do this:

#### Step 1: Import the File
1. In n8n, click **"Workflows"** (left sidebar)
2. Click **"Add Workflow"** (+ icon, top right)
3. Click **⋮ menu** (three dots) → **"Import from File"**
4. Click **"Select file"**
5. Choose the JSON file (e.g., `mcp_tool_notify_advisor.json`)
6. Click **"Import"**

#### Step 2: Configure Credentials
The workflow will open. Now look at the nodes:

**For `mcp_tool_notify_advisor.json` and `mcp_tool_notify_parent.json`:**
- Click the **"Send ... Email"** node (red/yellow node)
- In right panel, find **"Credential to connect with"**
- Click dropdown → Select **"Gmail OAuth2"**

**For `mcp_tool_calendar.json`:**
- Click the **"Create Google Calendar Event"** node
- Select **"Google Calendar OAuth2"**

**For `mcp_tool_pdf.json`:**
- Click the **"Convert to PDF"** node
- Select **"PDF.co API Key"** (HTTP Header Auth)

**For `mcp_tool_slack.json`:**
- Click the **"Send Slack Message"** node
- Select **"Slack OAuth2"**
- ALSO: Replace `C01234567` with your Slack channel ID

**For `mcp_tool_sms.json`:**
- Click the **"Send SMS via Twilio"** node
- Select **"Twilio API"**

**For `mcp_tool_log_audit.json` and `mcp_tool_update_sheet.json`:**
- Click the **"Append to Audit Log"** or **"Update Student Tracker"** node
- Select **"Google Sheets OAuth2"**
- IMPORTANT: Replace `YOUR_GOOGLE_SHEET_ID` with your actual Sheet ID
  - Click the **Document ID** field
  - Delete `YOUR_GOOGLE_SHEET_ID`
  - Paste your Sheet ID from Step 4.6 of the main guide

#### Step 3: Save and Activate
- Click **"Save"** (top right)
- Toggle to **"Active"** (switch at top right)

#### Step 4: Copy Workflow ID
- Click **"Settings"** (gear icon, top left)
- You'll see **"Workflow ID"** with a long code like `wPncP3LlO8D1kv5e`
- Click the **copy icon** next to it
- **Paste this into a notepad!** Label it with the workflow name

**Example notepad:**
```
Notify Advisor ID: wPncP3LlO8D1kv5e
Notify Parent ID: aBc123XyZ456
Calendar ID: ...
```

#### Step 5: Repeat
**Repeat Steps 1-4 for ALL 8 sub-workflow files!**

---

### PHASE 2: Import Main Workflow

#### Step 1: Import Main File
1. Click **"Workflows"** → **"Add Workflow"**
2. Click **⋮** → **"Import from File"**
3. Select **`mcp_agent_workflow.json`**
4. Click **"Import"**

#### Step 2: Connect Claude Model
1. Scroll down to find the **"Claude Sonnet 4"** node (at bottom)
2. Click it
3. Select **"Anthropic API"** credential

#### Step 3: Update ALL 8 MCP Tool Nodes

You'll see 8 nodes named "MCP Tool: ..."

**For EACH of these 8 nodes:**

1. Click the node (e.g., **"MCP Tool: Notify Advisor"**)
2. In right panel, find **"Workflow"** field
3. Click the dropdown
4. Select the matching sub-workflow from the list:
   - `MCP Tool: Notify Advisor` → Select **"MCP Tool - Notify Advisor"**
   - `MCP Tool: Notify Parent` → Select **"MCP Tool - Notify Parent"**
   - `MCP Tool: Create Calendar Event` → Select **"MCP Tool - Create Calendar Event"**
   - `MCP Tool: Generate PDF` → Select **"MCP Tool - Generate PDF Report"**
   - `MCP Tool: Slack Alert` → Select **"MCP Tool - Send Slack Alert"**
   - `MCP Tool: Send SMS` → Select **"MCP Tool - Send SMS"**
   - `MCP Tool: Log Audit` → Select **"MCP Tool - Log Audit"**
   - `MCP Tool: Update Sheet` → Select **"MCP Tool - Update Google Sheet"**

**OR use the IDs from your notepad:**
- Click **"Workflow ID"** field
- Paste the ID you saved earlier

#### Step 4: Save and Activate
- Click **"Save"**
- Toggle to **"Active"**

---

## 📊 VISUAL CHECKLIST

Use this to track your progress:

```
SUB-WORKFLOWS (Import these FIRST):
[ ] 1. mcp_tool_notify_advisor.json    → ID: _______________
[ ] 2. mcp_tool_notify_parent.json     → ID: _______________
[ ] 3. mcp_tool_calendar.json          → ID: _______________
[ ] 4. mcp_tool_pdf.json               → ID: _______________
[ ] 5. mcp_tool_slack.json             → ID: _______________
[ ] 6. mcp_tool_sms.json               → ID: _______________
[ ] 7. mcp_tool_log_audit.json         → ID: _______________
[ ] 8. mcp_tool_update_sheet.json      → ID: _______________

MAIN WORKFLOW (Import this LAST):
[ ] 9. mcp_agent_workflow.json
  [ ] Connected Claude Sonnet 4 credential
  [ ] Updated all 8 MCP Tool node workflow IDs
  [ ] Saved and activated
```

---

## 🎯 WHAT IT LOOKS LIKE IN n8n

After importing, your **Workflows** list should look like:

```
📋 Workflows
├─ 🟢 MCP Tool - Notify Advisor (Active)
├─ 🟢 MCP Tool - Notify Parent (Active)
├─ 🟢 MCP Tool - Create Calendar Event (Active)
├─ 🟢 MCP Tool - Generate PDF Report (Active)
├─ 🟢 MCP Tool - Send Slack Alert (Active)
├─ 🟢 MCP Tool - Send SMS (Active)
├─ 🟢 MCP Tool - Log Audit (Active)
├─ 🟢 MCP Tool - Update Google Sheet (Active)
└─ 🟢 Academic Intervention - MCP Agent (Active)
```

**All should have a green dot (Active)!**

---

## ⚠️ COMMON MISTAKES TO AVOID

1. **❌ Importing main workflow FIRST**
   - ✅ Always import sub-workflows first!

2. **❌ Forgetting to activate sub-workflows**
   - ✅ Each sub-workflow needs to be Active (green toggle)

3. **❌ Not updating workflow IDs in MCP Tool nodes**
   - ✅ Each MCP Tool node must point to its sub-workflow

4. **❌ Forgetting to replace Sheet IDs**
   - ✅ Replace `YOUR_GOOGLE_SHEET_ID` in both sheet workflows

5. **❌ Forgetting to replace Slack Channel ID**
   - ✅ Replace `C01234567` with your real channel ID

6. **❌ Not selecting credentials**
   - ✅ Every integration node needs a credential selected

---

## 🎉 HOW TO KNOW YOU'RE DONE

You're ready to test when:
- ✅ All 9 workflows are imported
- ✅ All 9 workflows show as "Active" (green dot)
- ✅ All credentials are selected (no red warning triangles)
- ✅ All 8 MCP Tool nodes in main workflow show workflow names (not IDs)
- ✅ Google Sheet IDs updated in both sheet workflows
- ✅ Slack channel ID updated

---

## 🚀 NEXT STEP: Testing

Once all checkboxes are ✅, proceed to **PART 7: Testing Your Workflow** in the main guide!

---

## 💡 QUICK TIPS

- **Take your time!** It's better to do it carefully than fast.
- **Save your workflow IDs** in a text file as you go.
- **Test each sub-workflow individually** if you want to be extra sure.
- **Use the same credential names** everywhere for consistency.
- **Don't panic if you see warnings** - they usually mean "credential not selected yet".

---

## 🆘 IF YOU GET STUCK

**Problem:** Can't find a workflow in the dropdown
**Solution:** Make sure the sub-workflow is Active (green toggle)

**Problem:** Node shows red error
**Solution:** Click the node and select the correct credential

**Problem:** "Workflow not found" error
**Solution:** Double-check the workflow ID matches exactly

**Problem:** Import button doesn't work
**Solution:** Make sure you're selecting a `.json` file, not a `.md` file

---

**You've got this! Just follow the checklist step by step.** 🎓
