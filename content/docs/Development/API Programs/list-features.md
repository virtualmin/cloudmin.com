---
title: "list-features"
subSection: "Features and plugins"
date: 2026-12-28
weight: 2842010
---

### Shows how many machines use each feature or plugin

```text
cloudmin list-features [--multiline | --json]
                       [--name-only | --id-only]
```


Each entry includes the ID, name, source, version, enabled status, default and machine count. Counts include stopped machines and existing assignments to disabled features and plugins. A dash in the machine count means Cloudmin could not determine usage.

If a plugin fails to load, the table shows `Failed to load` followed by the module name. You can still disable it with `modify-feature`. The `--name-only` and `--json` formats keep the module name unchanged.

```sh
cloudmin list-features --id-only
```
