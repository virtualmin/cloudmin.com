---
title: "create-webmin-login"
date: 2026-12-28
weight: 2843020
---

### Assigns a new or existing customer login to a machine

```text
cloudmin create-webmin-login [--multiline | --json]
                             (--name name | --id uuid)
                             [--existing-webmin-user value]
                             [--webmin-password-file file|-]
                             [--webmin-user value]
```


You can add a login to a local machine even when it is stopped. The host and the machine's original plan must allow new logins. For machines created without a plan, Cloudmin checks the current default plan.

Choose a username that no Webmin or Unix account on this host uses. The password must be at least 12 characters long and meet the host's Webmin password rules.

A new login receives the plan's current default permissions.

```sh
cloudmin create-webmin-login --id UUID --webmin-user customer \
    --webmin-password-file /root/webmin-password
```

To give an existing customer access to another machine, supply only the login name. The login keeps its password and permissions. Each machine keeps its own resource limits.

```sh
cloudmin create-webmin-login --id UUID --existing-webmin-user customer
```

Options:

- `--existing-webmin-user value`: Assign an existing Cloudmin customer login.
- `--id uuid`: Source virtual machine UUID.
- `--name name`: Source virtual machine name.
- `--webmin-password-file file|-`: Webmin password file, or - to read from standard input.
- `--webmin-user value`: New customer Webmin username on this host.
