# Бухта · Bukhta

**A shared inbox for small teams that work across messaging apps.** Bring customer conversations into one workspace, decide who can reply and plan the shifts that keep the inbox covered.

[Explore the interactive demo](https://bukhta-messenger-demo.reedydeer4.chatgpt.site/) · [Telegram · @bycevick](https://t.me/bycevick) · [Mobile view](#mobile-view) · [Licensing and acquisition](#licensing-and-acquisition)

![Bukhta desktop inbox in daylight with a Telegram conversation, voice player and team notes tab](assets/inbox.png)

The screenshots show the Russian-language interface with fictional accounts and messages. The online demo is an earlier interactive preview. It uses sample data and does not send real messages. Try opening a chat or switching from the owner to an employee.

## From voice message to team handoff

A customer sends a voice message about a meeting. Open the text view to review the details, then switch to the notes tab to leave context for a colleague. The demo uses a prepared transcript.

![Night mode with the voice transcript expanded beside the chat list](assets/moon.png)

## Decide who handles each conversation

Review personal and work accounts on the Channels screen. Imported chats start private. The owner can give a colleague read access or permission to reply, then assign the conversation to an eligible teammate on shift.

![Channel cards showing account type, connection status and filters](assets/channels.png)

### Team and shifts

See who is available and which chats each employee can access. Open the calendar to review coverage before scheduling the next shift.

![Employee cards and filters for shift status](assets/team.png)

![Monthly staff calendar with working hours and days off](assets/calendar.png)

## Mobile view

Move from the inbox to a customer conversation on a phone. The chat keeps the message composer, attachments and voice controls within reach.

<p align="center">
  <img src="assets/mobile.png" width="40%" alt="Mobile inbox with channel labels and unread counts">
  <img src="assets/phone.png" width="40%" alt="Mobile conversation with a document and voice message">
</p>

## Workspace preferences

Switch between daylight and night mode, adjust motion or turn animations off.

![Settings for appearance, motion and default chat privacy](assets/settings.png)

## Licensing and acquisition

| Interested in | Start the conversation with |
| --- | --- |
| A private license | Number of users, installations and desired support period |
| Implementation | Channels, staff roles and a first workflow to pilot |
| Full acquisition | Scope of rights, technical review and handover expectations |

**[Message @bycevick on Telegram](https://t.me/bycevick)** to request a walkthrough or discuss pricing, licensing and acquisition terms privately.

For general questions, open **Issues** above and select **New issue**. Issues are public. Keep personal details and customer data out of public posts.

## Before a pilot

The local build uses SQLite. Integration code covers Telegram, VK, Avito and Instagram. Account eligibility, permissions and live delivery need verification for each deployment. Channel cards in the demo illustrate the interface and do not certify live connectivity.

Telegram import covers up to 100 recent text messages per chat among 50 recent chats. Groups, bots, secret chats and attachments are excluded. Other providers have their own limits.

The application stores credentials on disk without additional application-level encryption. Review device access, disk protection and backups before connecting real accounts.

This repository contains screenshots and a product overview. Source code is private. No open-source license or product usage rights are granted here.
