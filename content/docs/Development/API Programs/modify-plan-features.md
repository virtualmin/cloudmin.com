---
title: "modify-plan-features"
date: 2026-12-28
weight: 2842050
---

### Changes Webmin login defaults or plugin fields for a plan

```text
cloudmin modify-plan-features [--multiline | --json]
                              --plan ID|name
                              [--plugin-field module:field=value]*
                              [--webmin-login yes|no]
                              [--webmin-permission name=yes|no]*
```


Use `--webmin-permission NAME=yes` or `--webmin-permission NAME=no` with a permission ID from `get-plan-features`. Repeat the option to change several defaults for new logins. Each ID can appear only once. Omitted permissions keep their current values.

Use `--plugin-field MODULE:FIELD=VALUE` for each plugin field you want to change. Use the module and field ID from `get-plan-features`. You can change plugin fields and login settings together. If any value is invalid, Cloudmin leaves the entire plan unchanged.

Enable Webmin logins on the host before changing this permission. `--webmin-login no` prevents you from assigning a new or existing login during or after machine creation. Customers keep access to their current machines.

```sh
cloudmin modify-plan-features --plan "Default Plan" \
    --webmin-permission force=no --webmin-permission edit_memory=yes
cloudmin modify-plan-features --plan "Default Plan" \
    --plugin-field cpu-policy:max=4
cloudmin modify-plan-features --plan "Default Plan" --webmin-login no
```

Options:

- `--plan ID|name`: Plan ID or name.
- `--plugin-field module:field=value`: Set a plugin field. Repeat for more fields.
- `--webmin-login yes|no`: Allow new or existing customer Webmin logins.
- `--webmin-permission name=yes|no`: Set a permission for new Webmin logins. Repeat for more permissions.
