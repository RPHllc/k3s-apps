# Working in this fork

Read [the fork upgrade runbook](docs/fork-upgrades.md) before changing or
deploying a release. Read the release entry in
[helmfile.yaml.gotmpl](helmfile.yaml.gotmpl) and its cluster-specific files under
[values/](values/). Preserve the fork's `override2.yaml` settings when bringing
in upstream updates. Use that file for new fork-specific settings so upstream
can update the shared values independently. Preserve any existing
`override.yaml` too. If both set the same value, Helmfile uses `override2.yaml`.

A request to inspect or prepare an upgrade permits the local review and dry run.
An apply needs Vitor's approval for the exact release and Kubernetes context.
