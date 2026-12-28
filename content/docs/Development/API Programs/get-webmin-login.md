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


If a login exists, the result includes the customer's username and whether the login is locked or shared. Otherwise, `Available` shows whether you can assign a login.

```sh
cloudmin get-webmin-login --name guest.example.com
```

Options:

- `--id uuid`: Source virtual machine UUID.
- `--name name`: Source virtual machine name.
