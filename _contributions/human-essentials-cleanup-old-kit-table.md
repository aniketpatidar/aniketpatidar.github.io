---
layout: contribution
title: "Human Essentials (Ruby for Good): clean up old kit schema"
nav_exclude: true
order: 3
org:
- rubyforgood/human-essentials
repo:
- https://github.com/rubyforgood/human-essentials
description: Removed the unused kits table, items.kit_id column, and unused kit_allocations artifacts from Human Essentials to clean up obsolete schema.
github: https://github.com/rubyforgood/human-essentials/pull/5723
---

Removed the old unused `kits` table and the `items.kit_id` column (including its index/foreign key) in [rubyforgood/human-essentials](https://github.com/rubyforgood/human-essentials), and dropped the unused `kit_allocations` table and `kit_allocation_type` enum ([#5723](https://github.com/rubyforgood/human-essentials/pull/5723)).
