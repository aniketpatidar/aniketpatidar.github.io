---
layout: contribution
title: "AWBW (Ruby for Good): rate-limit public write endpoints"
nav_exclude: true
order: 2
org:
- rubyforgood/awbw
repo:
- https://github.com/rubyforgood/awbw
description: Added per-IP rate limiting to public unauthenticated write endpoints in AWBW to reduce automated abuse of forms, event registrations, payments, and contact submissions.
github: https://github.com/rubyforgood/awbw/pull/3009
---

Added Rails controller rate limiting (10 requests per minute per IP) to public unauthenticated write endpoints in [rubyforgood/awbw](https://github.com/rubyforgood/awbw), protecting form submissions, event registrations, bulk payments, and contact submissions from automated abuse ([#3009](https://github.com/rubyforgood/awbw/pull/3009)).
