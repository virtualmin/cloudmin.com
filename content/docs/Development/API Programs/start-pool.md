---
title: "start-pool"
date: 2026-10-31
weight: 2852050
---

### Starts a directory or NFS pool

```text
cloudmin start-pool [--multiline | --json]
                    --pool ID|name
```


Starts a stopped local directory or NFS pool with a saved registration. Supply `--pool` with its UUID or an unambiguous name. Pools unavailable for machine creation can also be started. If the pool's settings change after the command reads them, run it again.

Starting does not create or format the directory or change its start-at-boot setting. This command does not start LVM pools.

```sh
cloudmin start-pool --pool extra
```

Options:

- `--pool ID|name`: Pool ID or unambiguous name.
