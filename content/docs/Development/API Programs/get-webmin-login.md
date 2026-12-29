---
title: "get-webmin-login"
subSection: "Webmin logins"
date: 2026-12-28
weight: 2843010
---

### Checks the customer Webmin login for a machine

```text
cloudmin get-webmin-login [--multiline | --json]
                          (--name name | --id uuid)
```


If the machine has a customer login, the result shows the username, whether the login is locked and whether it also gives access to other machines. If there is no login, `Available` shows whether you can assign one.

```sh
cloudmin get-webmin-login --name guest.example.com
```

Options:

- `--id uuid`: Source virtual machine UUID.
- `--name name`: Source virtual machine name.
