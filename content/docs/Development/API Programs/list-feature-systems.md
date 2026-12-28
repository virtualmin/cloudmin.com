---
title: "list-feature-systems"
date: 2026-12-28
weight: 2842030
---

### Lists machines using a feature or plugin

```text
cloudmin list-feature-systems [--multiline | --json]
                              [--name-only | --id-only]
                              --feature value
```


Use an ID from `list-features`. Results include stopped machines and remain available when the feature or plugin is disabled.

```sh
cloudmin list-feature-systems --feature webmin_login --name-only
```

Options:

- `--feature value`: Feature or plugin ID from list-features.
