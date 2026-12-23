<p align="center"><img src="icon.png" width="96" alt=""></p>
<h1 align="center">Mailumi</h1>
<p align="center">Every mailbox. One list.<br>A mail client for Windows 11.</p>
<p align="center"><a href="https://github.com/andrii-marushchak/mailumi/releases/latest"><b>Download for Windows</b></a> · <a href="https://andrii-marushchak.github.io/mailumi/">Website</a></p>

<picture>
  <source srcset="app-dark.png" media="(prefers-color-scheme: dark)">
  <img src="app-light.png" alt="The Mailumi window: messages from three mailboxes in one list, with an open message on the right.">
</picture>

## What it does

- **One inbox for all accounts.** Gmail and any IMAP mailbox, each marked with its own color.
- **Writing.** Formatting, attachments, signatures, templates, sending later and ten seconds to undo.
- **Less mail to look at.** Snooze, conversations, quiet hours, filters, and a page with all your mailing lists where you can unsubscribe.
- **Fast hands.** Keyboard shortcuts you can change, actions with many messages at once, and Undo.
- **Labels and drafts stay in your mailbox,** so you see them in Gmail and on your phone too.

## Privacy

Mailumi has no server of its own and needs no registration. It talks to your mail provider directly.
Passwords, saved lists and drafts are encrypted by Windows, so only your Windows user can read them.
Sender logos come from Google's icon service, which receives only the sender's domain. Pictures in messages load from where the sender keeps them.

## Getting started

1. Download `Mailumi-Setup-<version>.exe` from the [latest release](https://github.com/andrii-marushchak/mailumi/releases/latest) and run it. The installer is not signed yet, so Windows may warn about an unknown publisher: choose "More info", then "Run anyway".
2. For Gmail, turn on 2-Step Verification and [create an app password](https://myaccount.google.com/apppasswords).
3. In the app, click "Add account" and enter your address and that password.

The app updates itself. Outlook.com and Hotmail are not supported yet.

This repository contains only the releases. Found a problem? [Open an issue](https://github.com/andrii-marushchak/mailumi/issues).
