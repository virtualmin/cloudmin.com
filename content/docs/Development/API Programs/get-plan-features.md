---
title: "get-plan-features"
date: 2026-12-28
weight: 2842040
---

### Shows Webmin login defaults and plugin fields for a plan

```text
cloudmin get-plan-features [--multiline | --json]
                           --plan ID|name
```


Pass the plan ID or name to `--plan`. The result shows whether the plan allows Webmin logins and which permissions new logins receive. It also lists each plugin field with its module, ID, current value and expected format.

```sh
cloudmin get-plan-features --plan "Default Plan"
```

Options:

- `--plan ID|name`: Plan ID or name.
