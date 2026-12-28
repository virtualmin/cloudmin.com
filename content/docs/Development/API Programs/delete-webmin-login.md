---
title: "delete-webmin-login"
date: 2026-12-28
weight: 2843040
---

### Removes access to this machine and deletes the login after its last assignment

```text
cloudmin delete-webmin-login [--multiline | --json]
                             (--name name | --id uuid)
                             --yes
```


Use `--yes` to remove the customer's access to this machine. Cloudmin deletes the login only after its last assignment ends. Guest accounts stay unchanged. You can remove access even if the machine is stopped or new logins are disabled.

```sh
cloudmin delete-webmin-login --name guest.example.com --yes
```

Options:

- `--id uuid`: Source virtual machine UUID.
- `--name name`: Source virtual machine name.
- `--yes`: Confirm this operation.
