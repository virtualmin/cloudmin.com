---
title: "Writing a Cloudmin Plugin"
date: 2026-12-28
weight: 2835000
---

A Cloudmin plugin is a Webmin module with a `cloudmin_feature.pl` file. It can add links and dashboard sections, extend resource plans, check new virtual machines and clones, or respond to successful operations. Plugins run with the privileges of the calling process. Install only code you trust.

### Add a link for each virtual machine {#add-a-link-for-each-vm}

For a module that already has a `report.cgi` script, put this file in the module directory.

```perl
use strict;
use warnings;

sub plugin_desc
{
return 'Virtual machine reports';
}

sub server_actions
{
my ($server) = @_;
return { desc => 'Virtual machine report', link => "report.cgi?id=$server->{'uuid'}" };
}

1;
```

Enable the module in [Features and Plugins](/docs/administration/features-and-plugins/). The link appears for users who can access both the module and the selected virtual machine. The destination script must verify both permissions again. Enabling a plugin does not grant module access.

Links resolve inside the module. Use `target => '_blank'` to open a new tab. Cloudmin ignores external URLs and links to other modules.

### Choose hooks

A hook is a Perl function Cloudmin calls at a specific point. Supply `plugin_desc()` and at least one extension hook. End the file with `1;`.

| Hook | What to return |
| --- | --- |
| `plugin_desc()` | A plain-text name for the plugin |
| `plugin_check()` | An error message to prevent enabling the plugin, or `undef` to allow it |
| `feature_vms()` | A list of virtual machine UUIDs used by the plugin. Raise an error if you cannot read the assignments |
| `settings_links()` | Host settings links for administrators, each with a `title` and `link` |
| `server_actions($server)` | Links for the selected virtual machine, each with a `desc` and `link` |
| `theme_sections()` | Dashboard sections with a unique `name`, a `title`, an `html` body and the audience flags `for_master` or `for_owner`, or both |

Use plain text for titles and descriptions. Escape user data in HTML with Webmin's UI helpers. Cloudmin can query a disabled plugin's name and virtual machine assignments, so these functions should only read data.

### Add a plan limit

The [CPU policy example](https://github.com/virtualmin/cloudmin-gpl/tree/main/examples/cpu-policy) limits the initial CPU count for new virtual machines and clones. Copy the complete `cpu-policy` directory alongside `server-manager` in the Webmin installation. Grant the administrator access to the module. Run these commands on the host with an existing plan.

```sh
cloudmin modify-feature --feature plugin:cpu-policy --enabled yes
cloudmin modify-plan-features --plan "Default Plan" --plugin-field cpu-policy:max=4
cloudmin get-plan-features --plan "Default Plan"
```

On a host with at least five logical CPUs, preview a new virtual machine with five CPUs using that plan. The plugin rejects the request. Set `cpu-policy:max=0` to remove the limit. Existing virtual machines and later hardware edits are unaffected.

The plan hash contains only your plugin's settings. Store simple values and keep secrets out of it. The browser, [CLI](/docs/development/api-programs/modify-plan-features/) and [API](/docs/development/virtual-machine-api/#features-and-resource-plans) share the same settings.

- Implement `show_plan_inputs($plan, $new)` and `parse_plan_inputs($plan, $new, $input)` together. Return Webmin table rows from the first. Validate the inputs and update the hash in the second. Prefix input names with the module ID. The `$new` flag is true for new plans and copies.
- Return fields with `id`, `desc`, `value` and `vdesc` from `list_plan_fields($plan)`. Implement `save_plan_fields($plan, $fields)` to accept edits. Without it the fields are read-only.
- Raise an error from the form parser or return an error message from the field saver to cancel the entire save. Avoid writing to other files during validation.

### Check requests and handle successful operations

`validate_new_server($server, $plan)` runs before creation or cloning. It can run during both preview and submission, before a virtual machine has a UUID. Return a message to reject the request or `undef` to accept it. Use this hook only to check the request.

`on_server_operation_success($operation, $server, $job_id)` runs after a successful operation. For example, `create` reports virtual machine creation and `software` reports completion of the optional setup. For a power request such as `shutdown`, success means the hypervisor accepted the request. The guest may still be running.

Background jobs supply a job ID. Immediate changes have none. A failed callback leaves the operation intact. Cloudmin does not replay missed events. Keep callbacks short and check the current inventory when you need to reconcile assignments.

The [hook reference](https://github.com/virtualmin/cloudmin-gpl/blob/main/cloudmin_feature_api.pl) lists the arguments and return values. The [developer guide](https://github.com/virtualmin/cloudmin-gpl/blob/main/docs/plugins.md) covers event names, virtual machine fields and changes for Cloudmin 9 plugins.
