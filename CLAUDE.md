# Working in this fork

Read [the fork upgrade runbook](docs/fork-upgrades.md) before changing or
deploying a release. Read the release entry in
[helmfile.yaml.gotmpl](helmfile.yaml.gotmpl) and its cluster-specific files under
[values/](values/). Preserve the fork's `override.yaml` settings when bringing in
upstream updates.

A request to inspect or prepare an upgrade permits the local review and dry run.
An apply needs Vitor's approval for the exact release and Kubernetes context.
