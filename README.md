# Golden Jubilee Conference Platform — Case Study

**End-to-end digital infrastructure for a 50th-anniversary church conference: event website, ticketing, donations, tribute collection, media pipeline, and secure multi-mailbox email — built and operated by [Techsporadic Solutions](https://techsporadic.com).**

Live case study write-up: [casestudy.techsporadic.com](https://casestudy.techsporadic.com)
Event site: [50celebration.com](https://50celebration.com)

---

## Overview

For the Glory and Peace Golden Jubilee Conference (September 2026) — a church's 50th-anniversary celebration — Techsporadic Solutions designed and built the complete digital infrastructure end to end: a multi-tab event website, ticketing and donations, a tribute submission system, a media pipeline, and a hardened email setup across five purpose-built mailboxes.

This repository documents the architecture and the decisions behind it, as a companion to the hosted case study page.

## What was built

### Event website
- Multi-tab public site for the conference (agenda, tickets, tributes, media, giving)

### Ticketing & donations
- [Zeffy](https://www.zeffy.com/) integration for event ticketing and donation collection

### Email marketing
- [Kit](https://kit.com/) (formerly ConvertKit) campaigns for announcements and updates to the contact list

### Tribute submissions
- [Web3Forms](https://web3forms.com/) for lightweight, serverless tribute submission handling

### Media
- [Cloudinary](https://cloudinary.com/) integration for image/video upload, transformation, and delivery

### Email infrastructure
- Cloudflare Email Routing with full **SPF / DKIM / DMARC** authentication for the domain
- Five purpose-built mailboxes with scoped access, rather than a single shared inbox
- A Cloudflare Worker sitting in front of the case-study page that sends a real-time visit notification (timestamp, location, device type, referrer, user agent) via **AWS SES**, signed with **SigV4**

### Data
- Built and cleaned a 369-contact master list from multiple source exports
- Modeled the cleaned data into SQL for querying and future campaign segmentation

## Architecture notes

- The case study page itself is served from CloudFront, with Cloudflare proxying in front of it (DNS-only for cert issuance, then proxied) — a deliberate double-CDN setup that's overkill for raw throughput but buys Worker-based visit tracking and Cloudflare's edge features on top of CloudFront's origin delivery.
- The visit-notification Worker calls the AWS SES v2 `outbound-emails` API directly with a hand-built SigV4 signature (no SDK), keeping the Worker dependency-free.
- Mailbox separation (five scoped mailboxes rather than one) limits blast radius and keeps role-based responsibilities (support, donations, tributes, etc.) auditable.

## Why this case study exists

This project doubles as a demonstration of full-stack IT systems ownership — infrastructure, security (SPF/DKIM/DMARC, scoped access), integration work across five third-party platforms, and data cleanup/modeling — built and operated independently for a live, public-facing event with real donors and attendees.

## About

Built and maintained by **Moses Nwaiku**, [Techsporadic Solutions](https://techsporadic.com) — Winnipeg-based IT consulting.
