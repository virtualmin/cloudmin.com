---
title: "reset-webmin-password"
date: 2026-12-28
weight: 2843030
---

### Resets the Webmin password and signs the customer out

```text
cloudmin reset-webmin-password [--multiline | --json]
                               (--name name | --id uuid)
                               --webmin-password-file file|-
```


The new password must be at least 12 characters long and meet the host's Webmin password rules. If the account is locked, unlock it first. You can reset the password even when the machine is stopped or new logins are disabled.

Resetting the password signs the customer out of Webmin. They use the new password for all machines that share the login. Guest passwords stay unchanged.

```sh
cloudmin reset-webmin-password --id UUID --webmin-password-file - \
    < /root/webmin-password
```

Options:

- `--id uuid`: Source virtual machine UUID.
- `--name name`: Source virtual machine name.
- `--webmin-password-file file|-`: Webmin password file, or - to read from standard input.
