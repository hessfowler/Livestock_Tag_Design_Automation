# Clients and Orders

The **Clients & Orders** tab keeps your clients, their orders and files, and sends customer emails.

Records are saved on the Laser PC in `clients-orders.json`, with logos and order files in a `client-files` folder next to it (same folder as the color settings; see [Tag Color Settings](2%20-%20Tag%20Color%20Settings.md#backups)). **Back up that folder regularly.** It holds your business records.

## Customer emails (Gmail)

Emails are off until Gmail is set up.

1. In your Google account, turn on 2-Step Verification, then create an **app password** (Google Account → Security → App passwords).
2. In Clients & Orders → **Setup**, enter your Gmail address and the 16-letter app password, then click **Save Gmail**.

The app password is stored encrypted on the computer. Email wording can be edited in the app, and **reset** puts the original wording back.

## Using it from your phone (optional)

The records live only on the Laser PC. Your phone can view and edit them over **Tailscale** (a free private network).

1. Install Tailscale on the Laser PC and on your phone, signed in to the same account.
2. On the Laser PC, set a 4-digit PIN in Clients & Orders → Setup → **Phone access**. The phone address appears there too.
3. Keep Tag Automation open on the Laser PC.
4. On the phone, open that address (like `http://100.x.x.x:8091`) in the browser, enter the PIN, and add it to your Home Screen.

Gmail, the PIN and the NocoDB import can only be changed on the Laser PC itself.

## Importing from NocoDB

If you used the older NocoDB setup, Setup → **Import from NocoDB…** copies every client, order, email log entry and file. Choose the old settings file (`C:\nocodb\.env`) when asked. NocoDB itself is only read, never changed.
