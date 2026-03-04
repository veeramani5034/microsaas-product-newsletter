# NewsletterAI

A lightweight SaaS tool that automatically generates and sends weekly newsletters using AI. Users provide a topic and RSS feed, and the system fetches the latest articles, summarizes them, and delivers a formatted newsletter to a list of subscribers.

---

## Overview

NewsletterAI removes the manual effort of curating and writing newsletters. It connects an RSS feed to an AI writing layer, which produces a ready-to-send newsletter and delivers it via email — all triggered from a simple web interface.

---

## How It Works

- User fills in the newsletter name, topic, RSS feed URL, and subscriber emails
- On submission, the app sends the data to an n8n automation workflow via webhook
- n8n fetches the latest articles from the RSS feed
- An AI model reads the articles and writes a structured newsletter with summaries
- The newsletter is sent to all subscribers via Gmail
- Each send is logged to a Google Sheet for record keeping

---

## Tech Stack

- **Frontend** — React, hosted via Lovable
- **Automation** — n8n (self-hosted)
- **AI** — OpenAI GPT-4o-mini
- **Email** — Gmail via OAuth
- **Logging** — Google Sheets
- **Feed Parsing** — RSS2JSON API

---

## Features

- Instant send via web interface
- AI-written newsletter content based on real-time RSS articles
- Supports multiple subscribers per send
- Send history stored locally in the browser
- Form state persists across page refreshes
- Input validation before submission

---

## Setup

1. Clone or open the project in Lovable
2. Import the n8n workflow JSON into your n8n instance
3. Connect the following credentials in n8n:
   - OpenAI API key
   - Gmail OAuth
   - Google Sheets OAuth
4. Update the Google Sheet ID in the logging node
5. The webhook URL is pre-configured in the frontend

---

## Environment

- n8n instance: self-hosted
- No additional environment variables required on the frontend
- RSS2JSON free tier is sufficient for standard usage

---

## Limitations

- Newsletter content depends on the quality of the RSS feed provided
- Gmail sending limits apply based on the connected Google account
- No unsubscribe flow implemented in the current version

---

## Roadmap

- Subscriber management with unsubscribe support
- Multiple RSS feed inputs per newsletter
- Custom email templates
- Open rate tracking
- Scheduled sending (weekly cron)
