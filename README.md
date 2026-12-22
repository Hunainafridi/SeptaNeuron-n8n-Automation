# Contact form automation with n8n

**Hunain Zahid · SeptaNeuron · Workflow Automation Internship**

When someone submits a Google Form, this workflow logs the request in a separate Google Sheets tab and sends a personalized HTML confirmation through Gmail.

| Workflow overview | Example email |
|---|---|
| ![Three connected n8n nodes](docs/01-Workflow.png) | ![Personalized Gmail confirmation](docs/02-Confirmation.png) |

These are edited illustrations of the internship project. The [importable workflow](workflow/contact-confirmation.json) is a reconstruction of the published configuration. It starts inactive and contains no live connections or spreadsheet IDs. The original workflow was tested in n8n Cloud. This copy still needs a live test after import.

## How it works

1. Google Forms writes each submission to **Form responses 1**. The Google Sheets Trigger checks for new rows every minute.
2. **Append to Contact Log** copies the name, email and message to a separate tab. Reading and writing to different tabs keeps this step from triggering itself.
3. **Send welcome email** reads the recipient and name from the appended row. The HTML template escapes markup in the greeting. Open [the sample email](docs/email-preview.html) locally in a browser to preview it.

## Set up a private test

1. Create a Google Form with three required questions. Use **Full Name** and **Email Address** as short answers, and **Message** as a paragraph. Enable email validation. Restrict responses to your test account.
2. Link the form to a new Google spreadsheet. Create a second tab called **Contact Log**. Enter the following headings in row 1.

   | A | B | C |
   |---|---|---|
   | Full Name | Email Address | Message |

3. In n8n Cloud, create a workflow and choose **Import from File** from the editor menu. Select `workflow/contact-confirmation.json`.
4. Connect your Google account in both Sheets nodes and Gmail. Select the same spreadsheet in both Sheets nodes. Point the trigger at the linked form response tab and the append action at **Contact Log**. Select the actual tabs even if the labels already appear.
5. Check that the three mapped values still match the column names. Confirm Gmail uses **HTML** and the recipient expression `{{ $json["Email Address"] }}`. Customize the sender signature before use.
6. Publish only after confirming the sheet contains your own test addresses. Submit one fresh response using your own inbox. Allow one or two minutes, then inspect **Executions**, the log and the email.

## Test checklist

| Check | Expected result |
|---|---|
| Submit a unique message | One new source row and one matching Contact Log row |
| Open Gmail | One confirmation with the submitted name and a rendered green status banner |
| Submit again with the same email and a different message | A separate log row for the second request |

## Lessons from testing

An early email displayed HTML tags because the message was sent as plain text. Switching the Gmail node to HTML fixed the formatting. A duplicate also appeared during testing. The append operation does not deduplicate submissions. Replaying a previous input can create another row and send another email.

Keep the demo restricted. The workflow sends real email to the submitted address. For public use, add abuse controls and a unique submission ID to prevent reprocessing. Keep credentials, raw responses and execution logs out of the repository.
