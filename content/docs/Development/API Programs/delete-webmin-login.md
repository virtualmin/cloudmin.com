---
title: "delete-webmin-login"
date: 2026-12-28
weight: 2843040
---

### Deletes the customer Webmin login and keeps the machine

```text
cloudmin delete-webmin-login [--multiline | --json]
                             (--name name | --id uuid)
                             --yes
```


Use `--yes` to confirm removal. This ends the customer's Webmin sessions and leaves guest accounts unchanged. You can remove the login even if the machine is stopped or new logins are disabled.

```sh
cloudmin delete-webmin-login --name guest.example.com --yes
```

Options:

- `--id uuid`: Source virtual machine UUID.
- `--name name`: Source virtual machine name.
- `--yes`: Confirm this operation.
