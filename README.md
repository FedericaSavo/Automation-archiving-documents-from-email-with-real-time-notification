# Automation archiving documents from email with real time notification

<img width="693" height="291" alt="Screenshot 2026-01-20 alle 12 43 42" src="https://github.com/user-attachments/assets/45e9e5e0-f75c-4223-ad2c-435588c72b34" />

## Overview 
This project automates a common back-office process related to email management. When an email is received on a monitored Gmail inbox, the workflow automatically downloads the attachment, stores it in a structured Google Drive location and notifies the team via Slack once the operation is completed.

## Features
- Monitor Gmail inbox for incoming emails.
- Download attachments automatically.
- Store attachments in Google Drive in a structured way.
- Send real-time Slack notifications when a document is archived.

## Technologies Used
- Gmail API
- Google Drive API
- Slack API

## How It Works
1. Connect to the Gmail inbox using the Gmail API.
2. Detect new emails with attachments.
3. Download the attachment.
4. Upload it to the designated Google Drive folder.
5. Notify the team via Slack.

