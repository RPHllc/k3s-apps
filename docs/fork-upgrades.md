# Upgrade applications from Vitor's fork

Use the fork as the deployment checkout. The upstream repository is
`RPHllc/k3s-apps`. Review the upstream commit you want, integrate it on a branch
in the fork, and preserve the fork's local configuration. Inspect `git status`
and the fork's history before merging. A tracked override remains tracked,
even though the upstream repository ignores new local override files.

## Preserve the fork's configuration

- Resolve the release name, namespace, and values directory from
  `helmfile.yaml.gotmpl`. The CoreDNS release uses `values/coredns/`.
- Put Vitor's domain names, ingress settings, storage settings, endpoints, and
  resource sizes in `values/<application>/override.yaml`. If present,
  `override2.yaml` loads first. The shared values load before either override.
  Helmfile's chart and explicit image pins apply after the values files.
- Keep credentials in the fork's Kubernetes Secrets. Check names and keys
  against the target chart before deploying. For Nextcloud, the default
  reference is `nextcloud-runtime-auth` in `nextcloud` with keys
  `nextcloud-username` and `nextcloud-password`.
- Keep already deployed release names, namespaces, and persistent volume
  claims. If a StatefulSet, storage class, or claim would be replaced, resolve
  that change before applying. An override can customize values, while release
  names and namespaces are defined in the Helmfile.
- For stateful releases, verify an application-consistent backup on TrueNAS and
  an isolated restore on Vitor's side. Rehearse migrations before touching the
  live database. Use the intermediate Nextcloud release pins in order, as
  required by the [Nextcloud upgrade guide](https://docs.nextcloud.com/server/latest/admin_manual/maintenance/upgrade.html).

## Review a single target

Set the Kubernetes context to Vitor's confirmed cluster and the release to the
name in the Helmfile. The values below are examples.

```sh
VP_CONTEXT='replace-with-vitors-kubeconfig-context'
RELEASE='vaultwarden'
NAMESPACE='vaultwarden'

kubectl --context "$VP_CONTEXT" get nodes
helm --kube-context "$VP_CONTEXT" -n "$NAMESPACE" list
kubectl --context "$VP_CONTEXT" -n "$NAMESPACE" get pvc

helmfile --file helmfile.yaml.gotmpl --kube-context "$VP_CONTEXT" --selector "name=$RELEASE" list
helmfile --file helmfile.yaml.gotmpl --kube-context "$VP_CONTEXT" --selector "name=$RELEASE" template
helmfile --file helmfile.yaml.gotmpl --kube-context "$VP_CONTEXT" --selector "name=$RELEASE" diff --suppress-secrets
```

Use the Helm Diff plugin for the last command. Compare the rendered workload,
ingress hosts, storage, and chart and image pins against Vitor's current
deployment. Keep rendered Secret manifests out of logs and chat. If the selector
finds a release that Vitor has never installed, treat it as an installation and
review that separately. K3s, the Helm CLI, and K3s's built-in CoreDNS deployment
follow their own host or cluster upgrade paths.

## Apply the reviewed change

After Vitor approves the exact commit, context, release, and changes, run this
from the same fork checkout with the same override files.

```sh
helmfile --file helmfile.yaml.gotmpl --kube-context "$VP_CONTEXT" --selector "name=$RELEASE" apply --suppress-secrets
helm --kube-context "$VP_CONTEXT" -n "$NAMESPACE" status "$RELEASE"
kubectl --context "$VP_CONTEXT" -n "$NAMESPACE" get pods,pvc
```

Verify the app endpoint, image, existing data, and persistent volume claim.
Confirm the chart's recovery procedure before reverting a database migration.
