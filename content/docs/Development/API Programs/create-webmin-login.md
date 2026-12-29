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


You can assign one customer Webmin login to a local machine created by Cloudmin, even when it is stopped. The host and the machine's original plan must allow logins. For machines created without a plan, Cloudmin checks the current default plan.

For a new login, choose a username that no Webmin or Unix account on this host uses. The password must be at least 12 characters long and meet the host's Webmin password rules. The plan sets the initial permissions.

```sh
cloudmin create-webmin-login --id UUID --webmin-user customer \
    --webmin-password-file /root/webmin-password
```

To give a customer access to another machine, pass their existing Cloudmin username to `--existing-webmin-user`. Omit `--webmin-user` and `--webmin-password-file`. The login keeps its password and permissions. Each machine keeps its own resource limits.

```sh
cloudmin create-webmin-login --id UUID --existing-webmin-user customer
```

Options:

- `--existing-webmin-user value`: Username of an existing Cloudmin customer login.
- `--id uuid`: Source virtual machine UUID.
- `--name name`: Source virtual machine name.
- `--webmin-password-file file|-`: Webmin password file, or - to read from standard input.
- `--webmin-user value`: New customer Webmin username on this host.
