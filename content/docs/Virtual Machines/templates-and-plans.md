---
title: "Templates and Plans"
date: 2026-10-28
author: "Ilia Ross"
weight: 2210000
---

A template sets the image, storage, guest accounts, network, software and boot options. A resource plan sets the starting CPU count, memory and system disk size. It also controls new customer logins and the changes customers can make to their virtual machine.

### Customer permissions and limits

The host and the plan must both allow [Webmin login assignments](/docs/administration/features-and-plugins/). You can choose the [default permissions](/docs/administration/how-to-delegate-access/#choose-what-customers-can-do) separately for each plan. A new plan inherits the default plan's settings. A copy inherits the source plan's settings.

Cloudmin saves a new login's permissions when it accepts a creation request. If you create a login later, it gets the plan's current defaults. Assigning an existing login keeps its permissions. Each machine keeps its own resource limits.

CPU, memory and system disk changes each require a separate permission. Cloudmin checks the **current limits of the original plan** when the customer saves a change. The machine's own CPU and memory maximums also apply.

For example, if a plan allows 4 GiB but the virtual machine has a 2 GiB maximum, the customer can lower memory and raise it back to 2 GiB. A host administrator must raise the maximum before the customer can use 4 GiB. Changing the plan never resizes a machine automatically.

Only an administrator can resize a virtual machine created without a plan or one whose plan was deleted. Choosing another default plan does not assign it to existing machines.

### Plugin settings

[Plugins](/docs/administration/features-and-plugins/#installed-plugins) can add checks for new machines and clones. New plans inherit the default plan's plugin values. Copies keep the source plan's values. Disabling a plugin suspends its checks and keeps those values.

To inspect a plan or change permissions for future logins, run these commands as root on the host.

```sh
cloudmin get-plan-features --plan "Default Plan"
cloudmin modify-plan-features --plan "Default Plan" \
    --webmin-permission force=no --webmin-permission edit_description=yes
```

See [modify-plan-features](/docs/development/api-programs/modify-plan-features/) for plugin fields and examples.

### Built-in presets

Cloudmin ships **Default Template**, four Virtualmin templates (GPL and Pro, each with Apache or Nginx) and **Default Plan**. Default Template selects Rocky Linux 10 for the host architecture. Default Plan supplies 2 CPUs, 2 GiB of memory and a 20 GiB disk; on a one-CPU host it uses 1 CPU. The Virtualmin templates use a full installation by default; minimal installation remains available.

All presets can be edited or copied. Default Template and Default Plan cannot be deleted. Virtualmin and custom templates can be deleted when no existing virtual machine or pending creation uses them; deleted built-in templates stay removed.

### Template sections

- **Basic settings** including the name, description and **Require fully qualified hostname**. Custom templates can require it independently of their name or software; Virtualmin templates always do. The rule applies to cloud images, not ISO installers.
- **Image and storage**: the source image, which can be a catalogue entry not downloaded yet, the installation source and the destination pool.
- **Access**: the initial username, the authentication method (password, SSH keys or both) and SSH keys.
- **Network**: the libvirt network or host bridge, DHCP or static addressing, gateways and DNS.
- **Software**: packages and Virtualmin installation options, including whether to add the guest to the host's Webmin Servers Index. Preparation and final setup scripts require Cloudmin Pro. {{< pro >}}
- **Boot options**: firmware, whether to start after creation and autostart.

Public keys in templates work in both GPL and Pro. In Pro, **Add saved key** copies a library key's public text into the template. Later library edits or deletion do not change that copy. Keys marked **Automatic** are added when creating a virtual machine from a cloud image or a prepared clone, so they cannot be selected again in the dropdown. See [SSH Keys](/docs/remote-access/ssh-keys/).

Scripts can be disabled, entered directly or read from a host file. Host file access follows Webmin's global file permissions and configured Unix user. Templates store the paths; creation jobs copy the contents before allocating resources, and scripts run only inside the guest.

### Descriptions and names

Supplied descriptions explain the shipped settings. Changing a built-in template's name or settings clears its supplied description; custom descriptions are preserved. Built-in Virtualmin template names update on save to match the edition, web server and PostgreSQL option, with a numeric suffix for duplicates. Manually renamed and copied templates keep their custom names, and Default Template is never renamed automatically.

Template descriptions are hidden on the creation page by default. **Show template description?** in Module Configuration can display nonempty descriptions always, or only when they differ from the template name.

### How presets apply

The browser selects a template and plan. An administrator can override resource values for a single creation. Remote API requests that omit a preset use the API account's assigned default. A local request without a plan uses the default plan's login settings and plugin checks without assigning the virtual machine to that plan.

Templates store settings, not prepared disk images. To create machines from a prepared disk instead, use [cloning](/docs/virtual-machines/cloning/) or, in Cloudmin Pro, [capture an image](/docs/images/creating-images-from-virtual-machines/) and select it in a template.

Custom preparation and final setup scripts require Cloudmin Pro. {{< pro >}} Packages and Virtualmin installation remain available in GPL, including the Virtualmin Pro templates. Virtualmin Pro itself needs a separate guest license.

GPL shows script controls as disabled previews unless Pro advertising is hidden in Module Configuration. Existing saved scripts remain visible and read-only. Clear both scripts explicitly when saving a template to use it without Pro; other edits preserve them, and creation refuses active scripts without the Pro package.
