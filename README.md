# Cold Email Campaign Workflow — n8n

A fully automated cold email outreach workflow built in n8n. Fetch leads from Google Sheets, personalize emails with dynamic fields, and send at scale with built-in anti-spam throttling.

## Features

- **Google Sheets integration** — Pull lead lists directly from a spreadsheet
- **Personalized emails** — Dynamic templating for name, company, website, and custom notes per lead
- **Automatic throttling** — 45-second delay between sends to avoid spam filters
- **Error handling** — Optional retry logic and configurable failure behavior
- **Provider-agnostic** — Works with any SMTP provider (Gmail, Hostinger, Outlook, SendGrid, AWS SES, etc.)
- **Self-contained** — One JSON file, ready to import into n8n

## Prerequisites

- **n8n** (self-hosted or cloud) v2.22+
- **Email account** with SMTP access (Gmail, Hostinger, Outlook, SendGrid, or similar)
- **SMTP credentials** (host, port, username, password)
- **Google Sheets** with lead data in the correct format

## Setup Instructions

### 1. Import the Workflow

1. In n8n, go to **Workflows** → **Import from file**.
2. Select `cold_email_campaign.json`.
3. Click **Import**.

### 2. Connect Google Sheets

1. Open the **Get leads (Google Sheets)** node.
2. Click the credential dropdown and authenticate with your Google account.
3. Select your **Google Sheet** from the "Document" dropdown.
4. Select the **Sheet name** (e.g., "Sheet1").
5. The workflow will pull all rows from that sheet.

### 3. Set Up Your Lead Sheet

Your Google Sheet must have these exact column headers (in row 1):

| name | email | company | website | note |
|------|-------|---------|---------|------|
| John Doe | john@example.com | Acme Corp | acme.com | I noticed you don't have live chat |
| Jane Smith | jane@example.com | TechStart | techstart.io | Your pricing page could use a chatbot |

- **name** — Recipient's first name (used in greeting)
- **email** — Recipient's email address
- **company** — Company name (mentioned in subject and body)
- **website** — Company website (included in email)
- **note** — Personalized one-liner specific to this lead (makes the email feel non-automated)

**Important:** Each lead should have a genuine, specific note. This is what turns a blast into a personal outreach.

### 4. Configure Email Sending

1. Open the **Send email** node.
2. Click the credential dropdown → **Create new** → **SMTP**.
3. Fill in the SMTP details from your email provider:
   - **Host:** Your provider's SMTP server
     - Gmail: `smtp.gmail.com`
     - Hostinger: `smtp.hostinger.com`
     - Outlook/Microsoft: `smtp-mail.outlook.com`
     - SendGrid: `smtp.sendgrid.net`
     - AWS SES: `email-smtp.[region].amazonaws.com`
     - Check your provider's documentation for others
   - **Port:** Usually `587` (STARTTLS) or `465` (SSL). Confirm with your provider.
   - **User:** Your email address or username (e.g., `hello@yourdomain.com` or just `hello` depending on your provider)
   - **Password:** Your email password or app-specific password
     - **Gmail users:** Use an App Password, not your regular password. Generate one at [myaccount.google.com/apppasswords](https://myaccount.google.com/apppasswords) (requires 2-step verification).
     - **Other providers:** Use the SMTP password they provide in your account settings.
   - **SSL/TLS:** 
     - **OFF** if using port 587 (STARTTLS)
     - **ON** if using port 465 (SSL)
4. Test the connection, then save.

**Not sure about your SMTP details?** Search "[your provider] SMTP settings" or check your email account's security/mail server settings. Most providers have a help article on this.

### 5. Set the From Address

In the **Send email** node, check the **From Email** field. It's currently set to `hello@supportyourcustomers.com`.

- **Change this to the email address you're sending from.** This should match the account whose SMTP credentials you just entered, or be an authorized "send-as" address on that account.
- Common examples:
  - Your Gmail address: `you@gmail.com`
  - Your domain mailbox: `hello@yourdomain.com`
  - An alias or support address your provider allows you to send as

### 6. Remove the n8n Footer (Optional but Recommended)

By default, n8n appends "This email was sent automatically with n8n" to each message. To remove it:

1. Open the **Send email** node → **Parameters** tab.
2. Scroll to **Options** and expand it.
3. Toggle **Append n8n Attribution** to **OFF**.
4. Save the node.

### 7. Test Before Running

**Always test on yourself first.**

1. Add 2–3 of your own email addresses to the Google Sheet as test rows.
2. Click **Execute workflow**.
3. Check that:
   - Emails arrive in your inbox (or check spam/promotions folder)
   - Personalization (name, company, website) is correct
   - The note line is included

Once confirmed, clear the test rows and add your real leads.

## Running the Workflow

1. Click the **Execute workflow** button (or set it to run on a schedule).
2. The workflow will:
   - Fetch all rows from Google Sheets
   - Loop through each lead
   - Send a personalized email
   - Wait 45 seconds before the next send
3. Monitor the execution in the **Executions** tab.

## Important Notes

### Throttling

The **Wait between sends** node introduces a 45-second delay between each email. **Do not remove this.** It's essential for:
- Avoiding spam filters across all email providers
- Staying under SMTP rate limits
- Appearing more human and less like a bot

### Scaling Up

- Start with **10–20 leads** on your first real run and monitor results.
- Check replies, bounces, and spam folder placement before scaling to larger batches.
- A fresh domain sending hundreds of emails on day one is a fast way to damage your sender reputation.

### Compliance

- **CAN-SPAM (US):** Include a valid unsubscribe method (the template includes an opt-out line).
- **GDPR/PECR (EU/UK):** Only email leads you have a legitimate business reason to contact.
- Honor opt-out requests immediately (the template includes "reply with 'no thanks' and I will not follow up").

## Known Issues & Workarounds

### Emails Landing in Spam or Promotions Folder

If your emails aren't landing in the inbox:

1. **Remove the n8n footer** (see Step 6 above). Multiple links trigger filtering.
2. **Reduce marketing language.** Rewrite generic-sounding paragraphs as personal observations.
3. **Keep notes specific.** A genuine, specific note per lead signals authenticity.
4. **Set up domain authentication.** SPF and DKIM records on your domain improve deliverability significantly:
   - Add an SPF record to your domain's DNS pointing to your email provider.
   - Set up DKIM signing (most providers provide instructions).
   - Check your provider's documentation on domain authentication.

### SMTP Authentication Fails

- **Verify your credentials** — Double-check username, password, host, and port against your provider's settings.
- **Gmail users:** Confirm you're using an App Password, not your regular password.
- **Port mismatch:** Port 587 must have SSL OFF; port 465 must have SSL ON. Swapping these is a common mistake.
- **Two-factor authentication:** Some providers block SMTP if 2FA is enabled. Generate an app-specific password instead.
- **Rate limiting:** Your provider may temporarily block SMTP if too many failed attempts occur. Wait 30 minutes and try again.

### Second Lead Not Sending

If only the first email sends and the rest don't:

1. Check **On Error** setting in the **Loop over leads** node — if set to "Stop Workflow," one bad email stops the batch.
2. Verify all leads have valid `email` addresses (no blanks, no typos, no trailing spaces).
3. Check the execution logs for specific errors on each row.

### Connection Timed Out

- Verify your SMTP host and port are correct for your provider.
- Check if your firewall or network blocks outbound SMTP (port 587 or 465).
- Some office networks restrict SMTP — try from a personal connection or VPN.

## Email Template

The email body is in the **Send email** node. It currently includes:

- Personalized greeting with the lead's name
- A brief explanation of what you do (AI chat assistants)
- A specific note about their business (from the `note` column)
- A soft call-to-action (offer to show an example)
- An opt-out line for GDPR/CAN-SPAM compliance

Feel free to edit the template to match your pitch, but keep it short and personal. Long, generic emails get filtered more often.

## Customization

### Change the Wait Time

To send faster (at your own risk):

1. Open the **Wait between sends** node.
2. Change **Amount** from `45` to a lower number (e.g., `10` seconds).
3. **Warning:** Going below 10 seconds risks hitting SMTP rate limits or triggering spam filters.

### Track Sent Emails

To avoid sending to the same person twice, add a Google Sheets "Update row" node after the send that writes a "sent" timestamp. (Advanced — ask in issues if you need guidance.)

### Change the From Address Dynamically

Replace the fixed **From Email** with an expression like `={{ $env.FROM_EMAIL }}` and set an environment variable in n8n with your sending email.

## Troubleshooting Checklist

- [ ] SMTP credential is saved and selected on the **Send email** node
- [ ] Host, port, username, and password are correct (checked against provider's docs)
- [ ] SSL/TLS matches your port (587 = OFF, 465 = ON)
- [ ] From Email matches an address you can actually send from
- [ ] Google Sheets credential is authenticated and the sheet is accessible
- [ ] Lead sheet has all required columns: `name`, `email`, `company`, `website`, `note`
- [ ] Test run on your own email landed in inbox (not spam)

Still stuck? Check the **Execution** logs in n8n for the exact error message, or search "[your provider] SMTP troubleshooting."

## Contributing

Have improvements or fixes? Feel free to open an issue or PR.

## License

MIT — Use freely, modify as needed, give credit if you share.

## Support

For n8n-specific issues, check the [n8n Community Forum](https://community.n8n.io).

For SMTP and email provider help, contact your email provider's support or check their documentation.

---

**Happy outreach!** Remember: quality over quantity. A thoughtful, personalized email to 20 real leads beats a blast to 500.
