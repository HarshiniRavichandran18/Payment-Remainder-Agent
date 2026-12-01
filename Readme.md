**Payment Reminder Automation Agent**

Developed an automated payment reminder system using **n8n** to track customer payment due dates and send timely email reminders, reducing manual follow-ups.

**Key Implementations:**

- **Schedule Trigger:** Automatically executes the workflow at configured intervals.
- **Google Sheets Integration:** Retrieves customer names, email addresses, and payment due dates.
- **JavaScript Code Node:** Processes dates, calculates payment status, and identifies customers who need reminders.
- **Gmail Integration:** Generates and sends automated payment reminder emails to the respective customers.
- **Workflow Automation:** Connects all nodes into a scheduled process, eliminating the need for manual tracking and individual email sending.

**Workflow:** 
              
              Schedule Trigger 
                    | 
                Google Sheets 
                    | 
             JavaScript Code 
                    | 
                  Gmail

**Tech Stack:** n8n | Google Sheets | JavaScript | Gmail

**Outcome:** Automated the payment follow-up process through date-based email reminders, making customer communication more efficient and reducing repetitive manual work.
