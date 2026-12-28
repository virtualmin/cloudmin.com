---
title: "Features and Plugins"
date: 2026-12-28
weight: 2751500
---

Host administrators can enable customer logins and installed plugins under **System Settings → Features and Plugins**. The count includes stopped virtual machines. Use **Show machines** to see which ones use a feature, even after you disable it.

### Webmin login

Enable this feature to [create a customer login or assign an existing one](/docs/administration/how-to-delegate-access/). The resource plan must also allow logins. Each machine with a Cloudmin customer login counts once, even if several machines share the same login. Manual assignments in Webmin do not count.

Choosing **Default?** preselects a new login in the browser when the plan allows it. You can still select an existing login or skip the login. The CLI and API require an explicit request.

Disabling the feature clears the browser default and blocks new assignments. Existing customers keep access, and each plan keeps its permission settings.

### Installed plugins

Plugins can add actions for a virtual machine, host settings, dashboard information and resource plan limits. Enable only modules you trust. Enabling a plugin leaves each user's Webmin module permissions unchanged. If the module provides settings or a home page, administrators with access can reach them directly from the plugin list.

A plugin that provides only host settings can show zero machines. If Cloudmin cannot determine usage, the count shows **Unavailable** and the machine list is not offered. If an enabled plugin fails to load, Cloudmin blocks new machines and clones until the plugin loads again or you disable it. Disabling stops its checks and preserves its assignments and plan settings.

### From the command line

Run these commands as root on the host to enable customer logins, allow them in the default plan and list virtual machines with a Cloudmin customer login.

```sh
cloudmin list-features
cloudmin modify-feature --feature webmin_login --enabled yes
cloudmin modify-plan-features --plan "Default Plan" --webmin-login yes
cloudmin list-feature-systems --feature webmin_login
```

Use the ID from [list-features](/docs/development/api-programs/list-features/) for a plugin, for example `plugin:cpu-policy`. See [Writing a Cloudmin plugin](/docs/development/plugins/) for an example and [the API reference](/docs/development/virtual-machine-api/#features-and-resource-plans) for remote changes.
