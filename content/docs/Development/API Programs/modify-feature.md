---
title: "modify-feature"
date: 2026-12-28
weight: 2842020
---

### Changes a feature or plugin on this host

```text
cloudmin modify-feature [--multiline | --json]
                        [--default yes|no]
                        [--enabled yes|no]
                        --feature value
```


Pass an ID from `list-features` to `--feature`. Use `--enabled yes` or `--enabled no` to enable or disable the feature or plugin on this host.

Only `webmin_login` accepts `--default`. You can set it alone or with `--enabled`. With `--default yes`, Cloudmin preselects login creation in the browser when the plan allows it. Disabling the feature clears this default and keeps existing logins.

```sh
cloudmin modify-feature --feature webmin_login --enabled yes \
    --default yes
cloudmin modify-feature --feature plugin:example --enabled no
```

Options:

- `--default yes|no`: Preselect Webmin login when creating a machine in the browser.
- `--enabled yes|no`: Enable this feature or plugin.
- `--feature value`: Feature or plugin ID from list-features.
