# RP K3s applications

[helmfile.yaml.gotmpl](helmfile.yaml.gotmpl) is the source of truth for the chart
versions and explicit image pins of the releases enrolled here.
Use [values/](values/) for application configuration. K3s itself and the Helm
client are managed on the cluster hosts.

## Inspect or deploy a release

Use the RP cluster context and review an exact commit. Examples use Vaultwarden.

```sh
helmfile --file helmfile.yaml.gotmpl list
helmfile --file helmfile.yaml.gotmpl --selector name=vaultwarden template
helmfile --file helmfile.yaml.gotmpl --selector name=vaultwarden diff --suppress-secrets
```

Apply the same selector from the reviewed commit during the approved rollout,
and then verify the running image, readiness, application endpoint, and existing
storage bindings. For stateful upgrades, verify a fresh TrueNAS backup and an
isolated restore before changing the application or its storage. Longhorn
manager and volume engine upgrades follow Longhorn's supported release sequence.

Put fork-specific settings in `values/<application>/override2.yaml`. Upstream
updates can then replace shared values without overwriting those settings.
Helmfile loads the shared values first, then `override.yaml` if present, then
`override2.yaml` if present. Chart versions and explicit image pins belong in
the Helmfile. Create required Kubernetes Secrets separately.

For Vitor's fork, use the [fork upgrade runbook](docs/fork-upgrades.md).
[CLAUDE.md](CLAUDE.md) points Claude to that workflow.

| Release | Expected credential reference |
| --- | --- |
| Vaultwarden | `vaultwarden-secret` in `vaultwarden`, key `ADMIN_TOKEN` |
| Open WebUI | OpenAI credential Secret referenced in `values/open-webui/base.yaml` |
| Nextcloud | `nextcloud-runtime-auth` in `nextcloud`, keys `nextcloud-username` and `nextcloud-password` |

Open WebUI upgrades across database migrations need a rehearsal with restored
data. Verify sign-in and a fresh chat before accepting the rollout.
[Upgrade Nextcloud one major at a time](https://docs.nextcloud.com/server/latest/admin_manual/maintenance/upgrade.html).
Finish each major's database and background migrations before proceeding.

## Conductor maintenance

Propose K3s application changes in this repository. For an upgrade, change the
release's pin in `helmfile.yaml.gotmpl` and update its values only where the new
version requires it. For a new application, add a named release and its
`values/<application>/base.yaml`. Keep both changes together in a reviewed pull
request. Include the upstream release, rendered change, and any migration or
recovery requirements. Repository discovery and a version recommendation do not
grant cluster deployment authority.
