---
title: "create-pool"
date: 2026-10-31
weight: 2852040
---

### Registers a directory, NFS export or existing LVM volume group

```text
cloudmin create-pool [--multiline | --json]
                     [--autostart | --no-autostart]
                     [--export value]
                     [--group value]
                     --name value
                     [--path value]
                     [--server value]
```


Registers a storage destination and starts it immediately. Supply a unique `--name` and exactly one of `--path` or `--group`. Directory paths must be absolute, have an existing parent and not overlap another pool. A missing directory is created; existing files and permissions are preserved.

For NFS, supply `--server` and `--export`, and set `--path` to an empty, unmounted local directory. The export must already exist and be writable by libvirt and the host's QEMU user. Starting the pool mounts the export; stopping it unmounts it.

On SELinux hosts, registering or starting an NFS pool enables `virt_use_nfs` so virtual machines can access NFS. This setting survives reboots.

If a stop leaves the directory mounted, the command reports an error and keeps the pool registration. Unmount it on the host before retrying. The `delete-volume` command does not support NFS pools.

`--group` names an existing LVM volume group. Registration does not format disks or create logical volumes. Its thin pools become separate destinations, named `POOL/THIN_POOL`. Startup with the host is enabled by default; use `--no-autostart` to disable it.

The command finishes before returning and shows the new pool record with `--json`. Running it again with the same name or volume group reports a duplicate registration.

```sh
cloudmin create-pool --name extra --path /var/lib/libvirt/extra
cloudmin create-pool --name guests --group vg_guests --no-autostart
cloudmin create-pool --name shared --server nas.example.com --export /guests --path /var/lib/libvirt/shared
```

Options:

- `--autostart | --no-autostart`: Start the pool at host boot; defaults to enabled.
- `--export value`: NFS export path; requires --server and --path.
- `--group value`: Existing LVM volume group; cannot be used with --path.
- `--name value`: New pool name.
- `--path value`: Absolute directory path; cannot be used with --group.
- `--server value`: NFS server hostname or IP address; requires --export and --path.
