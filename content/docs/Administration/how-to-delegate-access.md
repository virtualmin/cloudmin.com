---
title: "How to Delegate Access"
date: 2026-10-28
author: "Ilia Ross"
weight: 2751000
aliases:
  - /docs/getting-started/how-to-delegate-access/
---

A customer can use one Webmin login for several virtual machines. They sign in to **the Cloudmin host** at `https://host.example.com:10000/` and see only their assigned machines. They do not need Webmin installed inside the guests.

You can also [assign machines to an ordinary Webmin user or group](#assign-several-machines). For a script or billing system, use a [dedicated API account](/docs/development/virtual-machine-api/).

### Create a customer login

1. Enable **Webmin login** under **System Settings → Features and Plugins**. New installations have this feature disabled. Select **Default?** if you want it preselected when you create a virtual machine in the browser.
2. In **System Settings → Resource Plans**, edit the plan. Check **Webmin login** under **Allowed virtual machine features** and review **Default Webmin login permissions**.
3. For a new machine, find **Webmin login** under **Create Virtual Machine → Access**. For an existing machine, use **Edit Virtual Machine → Access → Webmin password**.
4. Choose **Create a new login** or **Use an existing login**. If you already created a customer login in Cloudmin, select it from the list to give that customer access to this machine. They keep their password and permissions.

For a new login, choose a username unused by Webmin or Unix on the host. Use up to 64 lowercase ASCII letters, digits, underscores or hyphens, starting with a letter. The names `root`, `admin`, `sysadm` and `webmin` are reserved. The password must have at least 12 characters and meet the host's Webmin password rules.

When creating a machine, Cloudmin assigns the login after defining the machine and before starting it. The guest's own username, password and SSH keys stay separate. The host needs no Unix account for the customer. Only the host’s `root` login can use the [guest Webmin proxy](/docs/remote-access/webmin-access/).

If the login option is missing, check both the [host setting](/docs/administration/features-and-plugins/) and the machine's original plan. For a machine created without a plan, Cloudmin uses the current default plan for login settings.

### Choose what customers can do

Every assigned user can view the machine's details, live status, [statistics](/docs/statistics/overview/) and [notification history](/docs/notifications/history-and-delivery/). Each row below is a separate permission. The defaults apply to new dedicated logins.

| Permission ID | What it allows | Default |
| --- | --- | --- |
| `power` | Start, shut down, reboot, pause, resume and set automatic startup | Yes |
| `force` | Force power off or perform a hard reset | Yes |
| `console` | Open graphical and serial consoles | Yes |
| `terminal` | Open an SSH terminal | Yes |
| `password` | Reset a guest account's password | Yes |
| `guest_keys` | Manage guest SSH public keys in [Cloudmin Pro](/docs/remote-access/ssh-keys/) | Yes in Pro |
| `edit_description` | Edit the machine description | Yes |
| `edit_cpus` | Change the CPU count | No |
| `edit_memory` | Change the memory allocation | No |
| `edit_disk` | Grow the system disk | No |
| `edit_boot` | Change the first boot device and the boot menu | No |
| `edit_link` | Connect or disconnect an existing network interface | No |

To change an **existing login**, open **Webmin → Webmin Users** and select **Cloudmin** for that user. Changing the [plan defaults](/docs/virtual-machines/templates-and-plans/#customer-permissions-and-limits) affects future logins only. The same permissions apply to every machine assigned to the login.

Customers can resize a machine only within its original plan's current limits and its hardware limits. Only a host administrator can raise hardware limits, attach devices, switch networks or set bandwidth limits. Creating or deleting virtual machines, managing snapshots and backups, and changing host settings also require a host administrator.

### Reset a password or remove a login

Use **Edit Virtual Machine → Access → Webmin password** even when the virtual machine is stopped. Resetting the password signs the customer out of Webmin and changes the password for all assigned machines. Guest passwords stay unchanged. Unlock a locked login in Webmin before resetting its password.

Removing a login from a machine or deleting the machine through Cloudmin ends only that assignment. Cloudmin deletes the login when the customer has no machines left. Disabling new assignments leaves existing ones active. You can still reset passwords or remove access. To change a password **inside the guest**, use [guest password reset](/docs/virtual-machines/managing-virtual-machines/#guest-password-reset).

### Assign several machines

For a Cloudmin customer login, repeat the assignment for each machine.

An ordinary Webmin user with unrestricted Cloudmin access can administer the host. To limit access, edit the Cloudmin permissions for the user or group in **Webmin → Webmin Users**.

1. Set **Host administrator?** to **No**.
2. Select the machines the user may view. Cloudmin tracks them by UUID, so renaming a machine preserves access. An empty assignment shows no machines.
3. Grant the actions the user needs. The same grants apply to every assigned machine.

Check access to other Webmin modules and host SSH separately. Cloudmin cannot limit privileges granted elsewhere. Webmin's read-only mode blocks changes, consoles and SSH terminals. Live status checks permissions every 15 seconds. Console and SSH sessions check every five seconds and close if access is revoked.
