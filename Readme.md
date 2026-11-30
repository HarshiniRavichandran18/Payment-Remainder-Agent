**💳 Payment Reminder Automation Agent**

An automated payment reminder system built using **n8n** that helps send timely payment reminder emails based on due dates. The workflow integrates Google Sheets, JavaScript, and Gmail to automate the reminder process and reduce manual follow-ups.

**🚀 Overview**

The Payment Reminder Agent automates payment reminder emails using customer details and due dates. It uses a scheduled workflow to process payment information and generate reminder messages.

**✨ Features**

- ⏰ Scheduled workflow execution
- 📊 Google Sheets integration for payment data
- 💻 JavaScript-based date processing
- 📧 Automated email reminders using Gmail
- 📅 Due-date-based reminder logic
- 🔄 Reduces manual follow-up work

**🛠️ Tech Stack**

- **Automation:** n8n
- **Data Storage:** Google Sheets
- **Programming:** JavaScript
- **Email Service:** Gmail

**🔄 Workflow**

1. **Schedule Trigger** – Starts the workflow automatically at scheduled intervals.
2. **Google Sheets** – Connects with the spreadsheet to manage payment details.
3. **Code Node** – Processes due dates and determines reminder conditions.
4. **Gmail Node** – Sends payment reminder emails to customers.

**📋 Data Structure**

The system uses customer information in the following format:

| Customer Name | Email | Due Date |
|---|---|---|
| Customer | customer@example.com | DD-MM-YYYY |

**⚙️ Setup**

1. Import the workflow JSON file into n8n.
2. Connect your Google Sheets account.
3. Configure the required spreadsheet and sheet.
4. Connect your Gmail account.
5. Set the schedule trigger according to your needs.
6. Test the workflow with sample payment data.
7. Activate the workflow.

**🎯 Objective**

To simplify payment follow-ups by automating reminders, improving timely communication, and reducing the need for manual tracking.

Created as an automation project using n8n.
