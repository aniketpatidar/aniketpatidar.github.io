---
layout: contribution
title: "CASA (Ruby for Good): docker CI smoke-test workflow"
nav_exclude: true
order: 1
org:
- rubyforgood/casa
repo:
- https://github.com/rubyforgood/casa
description: Replaced the full RSpec suite in the CASA Docker CI workflow with a focused smoke-test subset (health and login specs), reducing duplicate PR check runtime and flake exposure.
github: https://github.com/rubyforgood/casa/pull/7352
---

Replaced the full RSpec suite in the Docker workflow with two smoke specs (`spec/requests/health_spec.rb` and `spec/system/sessions/login_spec.rb`) in [rubyforgood/casa](https://github.com/rubyforgood/casa), keeping the full suite in the main RSpec workflow while the Docker job verifies the built image boots, connects to the database, and can log a user in ([#7352](https://github.com/rubyforgood/casa/pull/7352)).
