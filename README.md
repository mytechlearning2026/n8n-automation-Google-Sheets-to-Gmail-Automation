# n8n Automation: Google Sheets to Gmail

## 📌 Project Overview

This project demonstrates an automated workflow built using **n8n** to retrieve student data from Google Sheets, generate personalized email content, and send emails automatically through Gmail.

The workflow also includes a condition to check whether student data is available before sending emails, preventing blank emails from being sent.

## 🎯 Objective

The objective of this project is to automate the process of reading data from Google Sheets and sending personalized emails using Gmail.

The automation is designed to:

- Read student records from Google Sheets.
- Generate dynamic email subjects and message bodies.
- Send emails automatically using Gmail.
- Check whether student data exists.
- Prevent emails from being sent when the sheet is empty.

## 🛠️ Technologies Used

- **n8n** – Workflow automation platform
- **Google Sheets** – Data source
- **Gmail** – Email delivery
- **Google OAuth2** – Authentication and account connection

## 🔄 Workflow Architecture

```text
Manual Trigger
      ↓
Google Sheets – Get Rows
      ↓
IF – Check Student Name
      ↓ True
Edit Fields – Generate Email
      ↓
Gmail – Send Message
```

### Workflow Nodes

| Node | Purpose |
|---|---|
| Manual Trigger | Starts the workflow manually |
| Google Sheets | Retrieves student records from the spreadsheet |
| IF | Checks whether the student name is available |
| Edit Fields | Creates dynamic email subject and body |
| Gmail | Sends the personalized email |

## 📊 Sample Data

The Google Sheet contains the following sample data:

| Name | Course | Status |
|---|---|---|
| Ramya | AI Automation | Completed |
| Arun | Python Programming | In Progress |
| Priya | Generative AI | Pending |

## 📧 Email Automation

For each student record, the workflow generates a personalized email.

### Example Email Subject

```text
Data Summary from Google Sheet - Ramya
```

### Example Email Body

```text
Hi,

Here is the latest data from the sheet:

Name: Ramya
Course: AI Automation
Status: Completed

Regards,
Rajkanna
```

The subject and body are dynamically generated using the data retrieved from Google Sheets.

## 🛡️ Empty Data Handling

The workflow includes an IF node that checks whether the `Name` field is empty.

- **True Branch:** If student data exists, the workflow continues to the email generation and Gmail nodes.
- **False Branch:** If no student data exists, the workflow stops without sending an email.

This prevents blank or unnecessary emails from being sent.

## 🧪 Testing

The workflow was tested with two scenarios.

### Test Case 1: Google Sheet Contains Data

**Input:** Three student records.

**Expected Result:** Three personalized emails are generated and sent successfully.

**Status:** ✅ Successful

### Test Case 2: Google Sheet Is Empty

**Input:** Only column headers are present, with no student records.

**Expected Result:** No email is sent.

**Status:** ✅ Successful

## 🚀 How to Use

1. Import the workflow JSON file into n8n.
2. Configure your Google Sheets credentials.
3. Select the Google Spreadsheet and worksheet.
4. Configure your Gmail credentials.
5. Set the recipient email address.
6. Ensure the Google Sheet contains the required columns:
   - `Name`
   - `Course`
   - `Status`
7. Click **Execute Workflow** to run the automation.

## 📁 Project Files

```text
Google-Sheets-to-Gmail-Automation/
│
├── Google_Sheets_to_Gmail_Automation_GitHub_Safe.json
└── README.md
```

## 🎓 Learning Outcomes

Through this project, I learned how to:

- Build an automation workflow using n8n.
- Connect Google Sheets with n8n.
- Integrate Gmail with n8n.
- Use dynamic expressions to generate personalized email content.
- Implement conditional logic using the IF node.
- Handle empty data scenarios.
- Test an automation workflow.
- Export and share workflows using JSON.
- Understand practical workflow automation using cloud applications.

## ✅ Project Status

**Completed and Tested Successfully**

The workflow successfully sends personalized emails when student data is available and prevents email delivery when the Google Sheet is empty.

---

*This project was developed as part of an AI Automation / n8n learning assignment.*
