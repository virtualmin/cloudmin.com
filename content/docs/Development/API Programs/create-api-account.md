---
title: "create-api-account"
date: 2026-12-17
weight: 2841020
---

### Creates a dedicated Cloudmin API account

```text
cloudmin create-api-account [--multiline | --json]
                            [--actions value]
                            [--default-plan value]
                            [--default-template value]
                            [--desc value]
                            [--enabled yes|no]
                            [--ip-mode all|allow|deny]
                            [--ips value]
                            --name value
                            --password-file file|-
                            [--plans value]
                            [--templates value]
                            [--vms value]
```


Creates an API-only login. The password is read from a file or standard input.

A new account has no actions. `--actions` accepts space-separated API action
names. For example, `machines start status` lets a script list its virtual
machines, start one and check its jobs. Host-wide actions such as `backup`
require `--vms '*'`. `delete_disks` also needs `delete`.

Granted actions apply to all current and future virtual machines on the host
by default. `--vms` accepts space-separated virtual machine UUIDs to limit
the assignment, or a quoted `'*'` for all virtual machines.

`--templates` and `--plans` accept space-separated IDs or a quoted `'*'` for
all available presets, including future ones. Use `--default-template` and
`--default-plan` to choose allowed presets for requests that omit their IDs.
An enabled account with `create` needs both defaults. If only one template
or plan is available, you can omit its default and Cloudmin selects it.

To restrict client addresses, give `--ips` together with `--ip-mode allow`
or `--ip-mode deny`.

```sh
cloudmin create-api-account --name monitor --actions statistics --vms UUID --password-file -
```

Options:

- `--actions value`: Space-separated list of actions.
- `--default-plan value`: Default plan ID for creation.
- `--default-template value`: Default template ID for creation.
- `--desc value`: Account description.
- `--enabled yes|no`: Allow API access.
- `--ip-mode all|allow|deny`: Client address restriction.
- `--ips value`: Space-separated IPs or networks to allow or deny.
- `--name value`: Webmin login name.
- `--password-file file|-`: Password file or - for standard input.
- `--plans value`: Space-separated plan IDs, or * for all.
- `--templates value`: Space-separated template IDs, or * for all.
- `--vms value`: Space-separated virtual machine UUIDs, or * for all current and future virtual machines.
