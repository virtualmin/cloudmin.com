---
title: "create-webmin-login"
date: 2026-12-28
weight: 2843020
---

### Creates a customer Webmin login for an existing machine

```text
cloudmin create-webmin-login [--multiline | --json]
                             (--name name | --id uuid)
                             --webmin-password-file file|-
                             --webmin-user value
```


You can add a login to a local machine even when it is stopped. The host and the machine's original plan must allow new logins. For machines created without a plan, Cloudmin checks the current default plan.

Choose a username that no Webmin or Unix account on this host uses. The password must be at least 12 characters long and meet the host's Webmin password rules.

The customer can access only this machine. The login receives the plan's current default permissions. Later changes to the defaults leave existing logins unchanged.

```sh
cloudmin create-webmin-login --id UUID --webmin-user customer \
    --webmin-password-file /root/webmin-password
```

Options:

- `--id uuid`: Source virtual machine UUID.
- `--name name`: Source virtual machine name.
- `--webmin-password-file file|-`: Webmin password file, or - to read from standard input.
- `--webmin-user value`: New customer Webmin username on this host.
