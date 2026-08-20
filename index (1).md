# Privacy Policy

**Last updated:** August 20, 2026

This Privacy Policy explains what data this Discord bot ("the Bot") collects, how it is used, where it is stored, and how you can request its removal. By using the Bot in any server where it is installed, you agree to the practices described below.

## 1. Data We Collect

The Bot collects and processes the following data, strictly to operate its features (support tickets, moderation, and role management):

- **Discord User IDs** of members who open, claim, are added to, or are transferred a support ticket.
- **Discord Channel IDs** and **channel names** of ticket channels created by the Bot.
- **Ticket metadata**: the topic selected (or custom reason submitted) when opening a ticket, ticket status (open/claimed/closed/renamed), and timestamps of these actions.
- **Message content**, limited to:
  - Plain-text prefix commands (e.g. `!setticket`, `!addrole`) needed to trigger Bot features.
  - The text content of messages sent inside ticket channels, which is compiled into an HTML transcript when a ticket is closed.
  - The text content of messages scanned for spam/link detection by the auto-moderation feature (this content is not stored — see Section 3).
- **A list of User IDs of members who sent at least one message in a ticket channel**, collected only at the moment a ticket is closed, so they can be credited in the closure log.
- **Role IDs** held by a member, checked at the moment an action is taken, to determine staff permissions or eligibility for moderation actions (timeouts).

The Bot does **not** collect or store: passwords, payment information, direct messages (except the one-time welcome DM sent when a member is accepted to a team role, which is not stored anywhere), or presence/activity status.

## 2. How We Use This Data

Data is used exclusively to operate the Bot's features:

- Creating, tracking, and managing support ticket channels.
- Generating an HTML transcript of a ticket's conversation when it is closed, for staff record-keeping.
- Displaying a staff member's ticket-handling activity (counts over the last 1/7/30 days) via a dashboard image.
- Detecting and acting on spam or unauthorized links (message deletion, warnings, timeouts).
- Assigning or removing server roles when requested by authorized staff, and logging that action.

We do **not** use any collected data to train machine learning or AI models, and we do not sell or share data with third parties.

## 3. Where Data Is Stored

- Ticket metadata (User IDs, channel IDs, topics, timestamps, claim/close logs) is stored in a local data file (`ticketsData.json`) on the same server that runs the Bot. It is not transmitted to any external database or third-party service.
- Ticket transcripts (HTML files containing message content from a ticket) are sent as file attachments directly back into a private staff log channel **within Discord itself** — they are not uploaded or stored on any external website or service.
- Message content scanned for spam/link detection is processed in memory only, to decide whether to delete a message; it is not written to any file or database.
- No data collected by the Bot is stored "off-platform" in the sense of being sent to a third-party server, analytics service, or cloud database outside of the Bot's own hosting environment.

## 4. Data Retention

- Ticket claim logs and closed-ticket logs are automatically deleted after **400 days**.
- Ticket metadata for an open ticket is deleted immediately when the ticket is closed and the channel is removed (only the summarized closure log entry remains, subject to the 400-day limit above).
- Ticket transcripts remain in the Discord staff log channel subject to your Discord server's own message retention and Discord's own platform policies — we do not separately archive them elsewhere.

## 5. Your Rights and Opt-Out

- You may request access to, or deletion of, any data the Bot holds about you by contacting the server administrator (see contact info below).
- Because moderation and ticket-handling features are core, automatic functions of the Bot, individual users cannot selectively opt out of message scanning while continuing to use the server; if you do not wish your messages to be processed by the Bot's moderation features, please do not send messages in servers where the Bot is active.
- Server administrators may remove the Bot from their server at any time, which stops all further data collection in that server.

## 6. Contact

For questions about this Privacy Policy, or to request data deletion, contact: **[INSERT YOUR CONTACT — e.g. Discord username, email, or a support server invite link]**

## 7. Changes to This Policy

This Privacy Policy may be updated from time to time. Material changes will be reflected by updating the "Last updated" date at the top of this page.
