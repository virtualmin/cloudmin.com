---
title: "list-api-accounts"
subSection: "API access"
date: 2026-12-17
weight: 2841010
---

### Lists dedicated Cloudmin API accounts

```text
cloudmin list-api-accounts [--multiline | --json]
                           [--name-only | --id-only]
```


Lists account IDs, allowed actions and assigned resources. Passwords are never returned.

```sh
cloudmin list-api-accounts --json
```
