---
title: "api"
subSection: "Raw API"
date: 2026-10-30
weight: 2856010
---

### Runs the raw JSON API with a request on standard input

```text
cloudmin api [action] < request.json
```


Run `cloudmin api ACTION` and pass a JSON object on standard input. If you omit `ACTION`, Cloudmin runs `options`.

If the JSON includes `action`, it must match the action on the command line. If it includes `version`, the value must be `1`.

Use the named command's option names without `--`, such as `memory`, `memory-limit` and `disk`. Send file contents inline, such as `password` for `--password-file`. Send repeated values as JSON arrays and confirm destructive actions with `"yes":1`.

Local `create` and `review` default to `start=yes` even if the template specifies `start=no`. Send `start=no` to leave the guest stopped. New storage pools start with the host unless you set `autostart=no` when calling `register_pool`.

The raw response is a JSON object with `version` and `result` fields. Named commands use `command`, `status` and `data` instead. Raw errors are written to standard error and exit 1. Do not add named-command output flags such as `--json` or `--multiline`.

`options`, `list`, `backups`, `bridges`, `storage`, `license`, `api_accounts` and `features` ignore standard input.

`machines` and `ssh_keys` accept an empty request. By default, they list all visible virtual machines or saved SSH keys. To request one machine, supply its exact name in `name` or its UUID in `id`. To request one saved key, supply its ID in `key`. Saved keys require Cloudmin Pro.

Other actions require a JSON object. The local command supplies a token if needed. You must still include any required revisions and confirmations.

Raw requests return their initial result without waiting for a job to finish. Use the returned job ID with `get-job` or the raw `status` action. When retrying a job submission, reuse the same request, token and attempt value so the API can return the existing job. A new named command generates a new token and submits a separate request.

Use the virtual machine API reference for action-specific JSON fields. For example, the selector file below can contain `{"name":"guest.example.com"}`, and the status request file can contain `{"job":"JOB_ID"}`. A request file is often easier to review than a long shell-quoted object. Keep files containing passwords or provider credentials private.

```sh
cloudmin api options
cloudmin api machines < /root/machine-selector.json
cloudmin api status < /root/job-request.json
```

