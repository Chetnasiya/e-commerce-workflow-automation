# E-Commerce Order Workflow Automation (n8n)

An n8n automation workflow that reads e-commerce orders from Google Sheets and automatically sends Email and Slack alerts based on the order status.


## How It Works
1. **Schedule Trigger:** Starts the workflow weekly at 13:00, using the timezone configured in n8n.
2. **Google Sheets (`Get row(s) in sheet`):** Reads order rows (`Order ID`, `Order Status`) from the spreadsheet.
3. **Switch Node:** Checks the `Order Status` and routes each order:
   - **Pending** → Sends an Email to follow up with the customer
   - **Processing** → Sends a Slack message to your configured orders channel
   - **Cancelled / Refunded** → Sends an Email to the finance team **and** a Slack message to your configured orders channel

## How to Use
1. Download `workflow-public.json` from this repo.
2. Open n8n, create a new workflow, click `...` (top-left) → **Import from File**.
3. Select `workflow-public.json`.
4. Add your own **Google Sheets**, **SMTP Email**, and **Slack** credentials.
5. Replace the placeholder Sheet ID, email addresses, and Slack channel IDs with your own.
6. Verify the schedule and activate the workflow in n8n.