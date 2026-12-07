---
layout: contribution
title: "GitLab: add update_note to save_merge_request_review MCP tool"
nav_exclude: true
order: 0
org:
- gitlab-org/gitlab
repo:
- https://gitlab.com/gitlab-org/gitlab
description: Added an update_note method to the save_merge_request_review MCP tool in GitLab so agents can edit merge request comments via the existing updateNote GraphQL mutation.
github: https://gitlab.com/gitlab-org/gitlab/-/merge_requests/258544
---

Added an `update_note` method to the `save_merge_request_review` MCP tool in [gitlab-org/gitlab](https://gitlab.com/gitlab-org/gitlab), allowing agents to edit merge request comments through the existing `updateNote` GraphQL mutation ([!258544](https://gitlab.com/gitlab-org/gitlab/-/merge_requests/258544)).
