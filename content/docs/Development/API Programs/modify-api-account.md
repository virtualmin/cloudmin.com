---
title: "modify-api-account"
date: 2026-12-17
weight: 2841030
---

### Updates a dedicated Cloudmin API account

```text
cloudmin modify-api-account [--multiline | --json]
                            [--actions value]
                            [--default-plan value]
                            [--default-template value]
                            [--desc value]
                            [--enabled yes|no]
                            --id value
                            [--ip-mode all|allow|deny]
                            [--ips value]
                            --name value
                            [--password-file file|-]
                            [--plans value]
                            [--templates value]
                            [--vms value]
```


Updates the selected account. Omitted settings keep their existing values.
Changing `--ip-mode` to `allow` or `deny` also needs a new `--ips` list.

When you grant `create`, Cloudmin keeps any saved defaults. If a default
is missing and only one template or plan is available, Cloudmin selects it.
If several are available, specify `--default-template` or `--default-plan`.

```sh
cloudmin modify-api-account --name monitor --id ACCOUNT_ID --enabled no
```

Options:

- `--actions value`: Space-separated list of actions.
- `--default-plan value`: Default plan ID for creation.
- `--default-template value`: Default template ID for creation.
- `--desc value`: Account description.
- `--enabled yes|no`: Allow API access.
- `--id value`: Account ID from list-api-accounts.
- `--ip-mode all|allow|deny`: Client address restriction.
- `--ips value`: Space-separated IPs or networks to allow or deny.
- `--name value`: Webmin login name.
- `--password-file file|-`: Password file or - for standard input.
- `--plans value`: Space-separated plan IDs, or * for all.
- `--templates value`: Space-separated template IDs, or * for all.
- `--vms value`: Space-separated virtual machine UUIDs, or * for all current and future virtual machines.
