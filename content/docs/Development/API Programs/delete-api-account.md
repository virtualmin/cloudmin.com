---
title: "delete-api-account"
date: 2026-12-17
weight: 2841040
---

### Deletes a dedicated Cloudmin API account

```text
cloudmin delete-api-account [--multiline | --json]
                            --id value
                            --name value
                            --yes
```


Deletes the login. Its virtual machines stay on the host.

```sh
cloudmin delete-api-account --name monitor --id ACCOUNT_ID --yes
```

Options:

- `--id value`: Account ID from list-api-accounts.
- `--name value`: Webmin login name.
- `--yes`: Confirm this operation.
