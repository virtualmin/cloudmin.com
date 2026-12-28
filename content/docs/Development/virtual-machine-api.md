---
title: "Virtual Machine API and CLI"
date: 2026-10-28
author: "Ilia Ross"
weight: 2810000
---

The web interface, the local `cloudmin` command and the remote API use the same code to manage virtual machines. The remote endpoint `api.cgi` accepts only dedicated API accounts. Ordinary Webmin logins, including `root`, cannot use it.

### Set up API access

Create an account under **System Settings → API Access** or use [create-api-account](/docs/development/api-programs/create-api-account/). New accounts have no actions. Choose which virtual machines the account can manage before granting actions. By default, each grant covers all current and future machines. A grant for one action, such as `start`, does not grant other power controls.

For provisioning, assign allowed templates and plans and choose a default for each. Grant `create` for both preview and creation, `status` to follow the job and `webmin_login` if the integration needs to create a customer login with the virtual machine. An API account's address restrictions apply to the integration. A customer can sign in from a different address.

Choose a unique account name and a password of at least 24 characters that meets the host's Webmin password rules. You can restrict client addresses with `ip-mode` and `ips`. Disabling an API account blocks further requests. Deleting it leaves its virtual machines in place. A replacement account with the same name does not inherit ownership.

### Requests and responses

Give each integration its own API account so you can control which actions it can run and which virtual machines it can manage. Use HTTP Basic authentication over HTTPS. To see the account's permissions, templates and plans, open `/server-manager/api.cgi?action=options` in a browser and sign in.

Request `/server-manager/api.cgi?help=` to list the actions available to your account. For help with one action, use a URL such as `/server-manager/api.cgi?action=machines&help=`. Help shows the HTTP method and fields without running the action or issuing a token. Square brackets mark optional fields, `|` separates alternatives and `...` marks fields you can repeat.

Send `action` and its fields as a JSON object or as form data. Use the CLI option names without the leading `--`. For example, `--memory 2G` becomes `"memory":"2G"` and `--memory-limit 4G` becomes `"memory-limit":"4G"`. Use `yes` or `no` for switches. To send several values, use a JSON array or repeat the form field.

When a CLI option reads a file, send its contents in the request body. For example, use `password` for `--password-file`. Keep passwords out of URLs. Supply resource IDs and the current `revision` when required. Named CLI commands can look these up for you. The local `cloudmin api ACTION` command reads JSON from standard input.

Reviews and changes require a POST request with a signed `token` from `options`. Read-only accounts receive no token. To confirm a destructive action, include `yes=1` when required.

Each JSON response contains `"version": 1` and either `result` or `error`. Check for `error` even when the HTTP status is 200.

### Actions

| Action | Purpose |
| --- | --- |
| `machines` | List the machines you can access, filter by `state`, `template` or `plan`, or request one by exact `name` or UUID in `id` |
| `options` | List allowed actions, templates, plans and inventory. Accounts that can make changes also receive a token |
| `review` | Validate a creation request without creating anything; stores only a private password hash for reuse |
| `create` | Create a virtual machine; repeated submissions of one attempt return the same job |
| `status`, `list` | Read a job or the caller's recent jobs |
| `start`, `shutdown`, `reboot`, `suspend`, `resume`, `reset`, `force_off`, `autostart` | Pass the machine's UUID in `id`. Confirm `reset` and `force_off` with `yes=1` |
| `reset_password` | Change a guest account through the guest agent |
| `update`, `add_disk`, `grow_disk`, `attach_disk`, `detach_disk`, `delete_disk`, `delete` and related actions | Offline and live hardware management |
| `clone` | Full clone with a new identity or an unchanged stopped copy |
| `backup`, `backup_inspect`, `restore` | Full backups and restore |
| `snapshot_create`, `snapshot_restore`, `snapshot_delete` | Disk snapshots |
| `capture_image` | Image capture, with the Cloudmin Pro extension |

Cloudmin removes passwords and license credentials from creation requests before logging or displaying them. If you send a password to `review`, Cloudmin keeps a private hash for up to one day. Neither `review` nor `create` returns the password or its hash.

To reuse the hash, omit `password` from `create` and use the same account, token and guest username. If you supplied an `attempt` ID, reuse it too. For automatic login through Webmin's Servers Index, include the password again in the local `create` request.

Send the virtual machine's UUID in `id` for these actions.

- To reset a guest password, send `user` and `password` with `reset_password`.
- To control whether a guest starts with the host, send `autostart=yes` or `autostart=no` with `autostart`.
- To clone a guest, send `new-name` and the current `revision` with `clone`. The default is `mode=prepared`. For a stopped copy that keeps the guest settings, send `mode=unchanged`, `confirm-unchanged=1`, `start=no` and `autostart=no`.
- To capture an image, send `image-name`, `pool` and the current `revision` with `capture_image`.
- To back up a guest, send `dest-mode` and `dest-path` with `backup`.

Without a unit suffix, Cloudmin reads disk sizes in GiB and memory sizes in MiB. Results use `disk_gib` and `memory_mib`.

### Manage API accounts

These actions require access to all virtual machines and a separate grant for each action. An API account can manage only the accounts it created directly.

| Action | Fields |
| --- | --- |
| `api_accounts` | List the accounts you manage and their IDs |
| `create_api_account` | Supply `name` and `password`. Set `actions`, `vms`, `templates`, `plans`, `default-template` and `default-plan` as needed |
| `modify_api_account` | Supply the current account `id` and `name` with the fields to change. Omitted values stay the same |
| `delete_api_account` | Supply `id`, `name` and `yes=1` |

An account can grant only actions, templates and plans it has itself. If its client addresses are restricted, delegated accounts must keep the same restriction. Removing a grant also removes it from accounts further down the chain. Disabling or deleting the parent account blocks access through it.

### Features and resource plans

Each action requires its own grant and access to all virtual machines. Use `webmin_login` as the built-in feature ID or `plugin:MODULE` for a plugin. Read the current settings before making a change. Include the returned `revision` and a signed `token` in the POST request.

| Action | Request and result |
| --- | --- |
| `features` | Returns the host revision and each feature's ID, name, source, version, enabled state, default and machine count |
| `feature_machines` | Send `feature` to list the ID, name and state of each matching virtual machine, including stopped ones |
| `modify_feature` | Send `feature` and `enabled` or `default` with the revision from `features`. Only `webmin_login` accepts `default` |
| `plan_features` | Send the `plan` ID to get its revision, `webmin_login`, `webmin_permissions` and `plugin_fields` |
| `modify_plan_features` | Send `plan` and the revision from `plan_features` with one or more changes to `webmin-login`, `webmin-permission` or `plugin-field` |

Plugin records include `hooks`. If a plugin fails to load, `unavailable` is `1`, `name` is the module ID, `hooks` is empty and `machines` is `null`. A failed count alone also returns `machines: null`. You can disable a failed plugin with `modify_feature`.

For example, to turn off forced power controls and allow memory changes for future logins, replace the placeholders with the values for your account and plan.

```json
{
  "action": "modify_plan_features",
  "token": "TOKEN",
  "plan": "PLAN_ID",
  "revision": "PLAN_REVISION",
  "webmin-permission": ["force=no", "edit_memory=yes"]
}
```

A single change can use a string such as `"force=no"`. Use the [permission IDs](/docs/administration/how-to-delegate-access/#choose-what-customers-can-do) from `webmin_permissions`. Omitted permissions keep their values. You can include [plugin fields](/docs/development/plugins/#add-a-plan-limit) in the same request, for example `"plugin-field": ["cpu-policy:max=4"]`. A repeated permission or invalid value cancels the entire update.

### Customer Webmin logins

To create a [customer login](/docs/administration/how-to-delegate-access/) in `review` or `create`, send `webmin-user` and `webmin-password`. The plan supplies the initial permissions. To assign an existing Cloudmin customer login, send only `existing-webmin-user` with the username. It keeps its password and permissions. Omit all three fields to skip the login. The host and plan must allow assignments. A retry must keep the same login choice and username. It cannot change the password.

Assigning an existing login or resetting a shared password requires API access to all virtual machines.

For an existing virtual machine, grant `get_webmin_login` and each permitted change separately. The provisioning grant `webmin_login` does not cover these operations. Supply its UUID in `id`, even when the machine is stopped.

| Action | Request and result |
| --- | --- |
| `get_webmin_login` | Returns `available` and, for an existing login, `webmin_user`, `locked` and `shared` |
| `create_webmin_login` | Send `webmin-user` and `webmin-password` for a new login or `existing-webmin-user` to assign an existing one |
| `reset_webmin_password` | Send `webmin-password` to reset an unlocked login and sign the customer out. The new password applies to all assigned machines |
| `delete_webmin_login` | Send `yes=1` to remove access to this machine. Cloudmin deletes the login after the last assignment ends |

Call `get_webmin_login` before each change. If `available` is zero, Cloudmin cannot manage a login for this virtual machine. Otherwise, send the returned `revision` with the signed `token` and `id` in the POST request. Read-only mode omits the revision. Disabling new logins still allows resets and removals.

### SSH keys (Pro)

Each SSH key action requires Cloudmin Pro and permission to run that action. Managing saved keys also requires access to all virtual machines. These actions return the result directly.

Use GET without a token for `ssh_keys` and `guest_ssh_keys`. Changes and private key downloads require POST and a signed token.

| Action | Purpose |
| --- | --- |
| `ssh_keys` | List saved public keys, or read one with `key` |
| `save_ssh_key` | Supply a `name` to generate a key. To import one, include `data` and either `source=public` or `source=private`. To edit the name or `automatic` setting, include `key` and `revision` |
| `delete_ssh_key` | Remove a saved key from the library with `key`, `revision` and `yes=1` |
| `download_ssh_key` | Return a generated private key in the `private` field; imported private keys are not retained |
| `guest_ssh_keys` | List the keys for an existing guest account. Supply the machine's UUID in `id` and the account name in `user` |
| `add_guest_ssh_key` | Supply `id` and `user`, then pass the public key text in `public-key` or a saved key ID in `key`. Using a saved key also requires `ssh_keys` and access to all virtual machines |
| `remove_guest_ssh_key` | Supply `id`, `user`, the guest key ID in `key`, the current `revision` and `yes=1` |

Guest operations require a running virtual machine and a guest agent that supports SSH key commands. A guest key ID comes from `guest_ssh_keys` and differs from a saved library key ID. Ordinary lists never return private keys. See [SSH Keys](/docs/remote-access/ssh-keys/) for the web interface and CLI.

### Notifications

In both GPL and Pro, `notifications` returns events and the current status of each monitored condition. To query one guest, pass its UUID in `id`. The account needs the `notifications` permission and access to that guest. To query the host and all guests, omit `id` or send `id=host`. This requires `host_notifications` and access to all virtual machines.

By default, `notifications` returns the latest 100 events. Set `limit` to a value from 1 to 500 to change the batch size. To read more events, use either `cursor` or `page`. You cannot combine them in one request.

- Set `cursor=0` to start at the oldest retained event. Pass the returned cursor to read the next batch.
- Set `page=1` for the newest events and increase the page number to read older events. The response includes `total`, `page`, `pages` and `limit`.

Use `search` to filter events before Cloudmin counts them and selects a page. The search ignores letter case and accepts up to 200 characters. It leaves the current status of each condition unchanged.

Use `notification_config` to read rules, destinations and the status of the last background check. Cloudmin omits destination tokens and private chat URLs. Both `notifications` and `notification_config` accept GET without a token.

Reading or changing the configuration requires access to all virtual machines and permission for each action. To save a new destination with a rule, the account also needs `save_notification_target`.

| Action | Fields |
| --- | --- |
| `save_notification_target` | A complete `target` object; include its `id` to update it |
| `save_notification_rule` | A complete `rule` object; optionally supply a new `target` object to save both together |
| `set_notification_target_enabled`, `set_notification_rule_enabled` | Destination or rule ID in `id` and either `enabled=yes` or `enabled=no` |
| `delete_notification_target`, `delete_notification_rule` | Destination or rule ID in `id` |
| `test_notification_target` | Destination ID in `id` |
| `retry_notification` | Event ID in `id` |
| `mute_notifications` | Guest UUID or `all` in `id` |
| `unmute_notifications` | Guest UUID or `all` in `id` |

History returns `muted` and `all_muted` as 0 or 1. For guest history, `muted` reports only that guest's own mute. For combined history, it reports the global mute. `all_muted` always reports the global mute. A guest is muted if either value is 1. Mutes stay active until you undo them. Checks and history continue while muted.

Test and retry actions queue delivery for the background worker. Use `notifications` to check the result. See [Notifications](/docs/notifications/api-and-cli/#api) for rule fields, destination formats, pagination and webhook payloads.

### Statistics

Statistics are available in GPL and Pro. Both actions allow authenticated GET requests without a form token.

| Action | Purpose |
| --- | --- |
| `statistics` | Read chart data for the host or a guest, including units, coverage, peaks, events and latest live readings |
| `statistics_export` | Read completed summaries in batches, with a cursor for resuming exports |

To read a guest's history, pass its UUID in `id`. The account needs the `statistics` permission and access to that guest. Without `id`, `statistics` returns host history. The default range is one hour and the maximum is 366 days.

Host queries require `host_statistics` and exports require `statistics_export`. Both require access to all virtual machines. See [Statistics API and CLI](/docs/statistics/api-and-cli/#api) for fields, limits and export handling.

### Host license

Each host license action requires its own permission and access to all virtual machines. These actions remain available when a license problem blocks other changes.

Use GET with `license` to read the current status without a token. The response omits the license key. Cloudmin GPL does not require a license.

In Cloudmin Pro, use `check_license` to refresh the status. To change the host license, send `serial` and `key` with `change_license`. To remove the saved license and repository credentials, send `deregister_license` with `yes=1`.

See [License Manager](/docs/administration/license-manager/) for grace periods and the operations that continue after expiry.

### Host storage

All host storage actions require access to all virtual machines. Grant `storage` to list active and inactive pools, volumes, owners, revisions and unregistered LVM volume groups. This action accepts GET without a token.

Changes and reviews require POST and a signed token. Grant `delete_volume` to review or delete a volume and `unregister_pool` to review or remove a pool registration. Each other change requires permission for the corresponding action.

| Action | Purpose |
| --- | --- |
| `register_pool` | Register a directory, an NFS export or an existing LVM volume group |
| `pool_start`, `pool_stop`, `pool_autostart` | Change a directory or NFS pool's state or boot policy using its current revision |
| `volume_review`, `delete_volume` | Check who uses a volume. To delete an unused volume, send the returned `revision` and `yes=1` |
| `pool_review`, `unregister_pool` | Check what still uses a pool. To unregister it, send the returned `revision` and `yes=1` |

Pass the pool UUID in `pool` and the exact volume name in `volume`. CLI commands also accept a pool name if it identifies just one pool. New pools start with the host unless you set `autostart=no`. To change this later, send `enabled=yes` or `enabled=no` with `pool_autostart`.

To register an NFS pool, send `name`, `server`, `export` and `path`. The local mount directory must be empty and unmounted. Starting the pool mounts the export. Stopping it unmounts the export. NFS pools do not support `delete_volume`.

Unregistering a pool keeps its data. By default, `stop=0` prevents Cloudmin from unregistering an active pool. If `pool_review` reports `stop_required=1`, send `stop=1` with both `pool_review` and `unregister_pool`. Use the revision from that review.

For LVM, unregister the parent volume group. Stopping it deactivates every logical volume in the group. Cloudmin checks for host use and dependencies before stopping it. See [Storage Pools](/docs/storage/storage-pools/) and the [command-line reference](/docs/development/command-line/) for details.

### Creation request fields

For remote `review` and `create` requests, give the API account the `create` permission and assign it a template and a plan. Send `name` and any `password` or `ssh-key` the template requires. Pass the IDs in `template` and `plan`. You can omit either field if the account has a default for it. To retry a request, reuse the same token and any `attempt` ID you supplied.

For customer logins, include [new credentials or an existing username](#customer-webmin-logins) with the creation request. The API account cannot override the plan's defaults for a new login.

The plan sets the machine's size. The template controls the storage pool and network. For each automatic setting, Cloudmin uses the resource named `default` or the first available one if none has that name. Remote creation requests cannot override the pool or network.

Over HTTPS, the template determines whether the guest starts after creation. Local `create` and `review` requests default to `start=yes` even when the template specifies `start=no`. Send `start=no` locally to leave the guest stopped.

Local requests can also set these fields directly.

- Choose an image or catalogue entry with `image`. Set `install-source` to `cloud` or `iso`.
- Set `pool`, `network`, `cpus`, `memory`, `disk`, `firmware` and `autostart`. You can also supply `template` and `plan`.
- Set the initial `username` and choose `password`, `keys` or `both` for `auth-type`. Supply `password`, `ssh-key` or both as needed.
- Set `address-mode` to `dhcp` or `static`. For static addresses, use `ipv4`, `ipv6`, `gateway4`, `gateway6` and `dns` as needed. You can also set `hostname` and `mac`.
- Set `software` to `none`, `virtualmin-gpl` or `virtualmin-pro`. To customize the installation, use `virtualmin-bundle`, `virtualmin-type`, `virtualmin-postgres`, `virtualmin-ssl` and `webmin-register`.
- Use `packages` to install extra packages. In Cloudmin Pro, use `before-script` and `after-script` for setup scripts. To run a file, set the corresponding `before-script-mode` or `after-script-mode` to `file` and supply `before-script-path` or `after-script-path`.

If the template installs Virtualmin, use the guest's fully qualified hostname as `name` in remote requests. For Virtualmin Pro, include `serial-number` and `license-key` in every local or remote `create` request. A successful `review` does not validate the license.

In both GPL and Pro, pass SSH public key text in `ssh-key` when the template allows key login. In Cloudmin Pro, local `create` and `review` requests can also pass an array of saved key IDs in `saved-key`. Remote creation requests reject `saved-key`.

Cloudmin Pro adds automatic keys to cloud images and prepared clones. Password login stays enabled if you requested it. ISO installations and unchanged clones skip automatic keys and reject explicit `saved-key` selections.

### Jobs

Creation, cloning, backups, restores, captures and hardware changes return a job immediately. A job record carries its state, phase, events, error, cleanup status and, for Virtualmin installations, the URL to open when it completes. Jobs reserve the resources they touch, can be cancelled at safe points, and recover after a controller restart. Job records never expose private request fields.

### Command line

Run `cloudmin` as root on the Cloudmin host. Commands such as `cloudmin list-systems`, `cloudmin create-system` and `cloudmin backup-systems` share the API's validation and recovery. Lists use tables by default; add `--multiline` for details or `--json` for scripts. Jobs are followed unless `--no-wait` is supplied.

See the [command-line reference](/docs/development/command-line/) for all commands and examples, or run `cloudmin help COMMAND`. The raw JSON entry points remain available as `api.pl` and `cloudmin api ACTION`.

SSH key management commands appear in GPL help with `(Pro)` in their descriptions, but execution fails with `SSH key management requires Cloudmin Pro`. GPL can still use `--ssh-key` or `--ssh-keys-file` when creating virtual machines; `--saved-key` requires Pro.

### Planned

- A machine-readable API schema and generated reference documentation {{< planned >}}
- Automation credentials for projects {{< planned >}}
