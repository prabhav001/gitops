# gitops

> Desired state for the platform cluster. Argo CD makes the cluster match this repo; every deployment and rollback is a commit.

Infrastructure and bootstrap live in [platform-infra](https://github.com/prabhav001/platform-infra). App code and Helm charts live in [docflow](https://github.com/prabhav001/docflow) and [ticketing](https://github.com/prabhav001/ticketing).

**Status:** 🚧 structure in place; chart versions not yet pinned; no cluster synced yet.

## How it works

1. `platform-infra/bootstrap/root-app.yaml` points Argo CD at `clusters/prod/` (app-of-apps).
2. Every file under `clusters/prod/` is an Argo CD `Application`, ordered by sync waves:

| Wave | Applications |
|---|---|
| 0 | cert-manager, sealed-secrets, keda |
| 1 | cert-manager issuers, cloudnative-pg |
| 2 | kube-prometheus-stack (later: loki, alloy, tempo, otel-collector) |
| 10 | docflow, ticketing |

3. App Applications use **multiple sources**: the chart comes from the app repo, values come from `apps/<app>/` here.
4. CI in each app repo bumps `image.tag` in `apps/<app>/envs/dev/values.yaml` automatically and opens a PR for `prod`. Merging that PR is the deployment.

## Layout

```text
clusters/
  prod/
    platform/     Argo CD Applications for cluster add-ons
    apps/         Argo CD Applications for docflow and ticketing
  eks-demo/       same apps for the on-demand EKS environment (Phase 9)
platform/         values and manifests for each add-on
apps/
  docflow/        base-values.yaml + envs/{dev,prod,eks-demo}/values.yaml
  ticketing/      base-values.yaml + envs/{dev,prod,eks-demo}/values.yaml
```

## Rules

- Never `kubectl apply` by hand: change this repo. Manual changes are reverted by self-heal.
- Secrets are committed only as `SealedSecret` resources (`kubeseal`), never as plain `Secret`.
- Pin every chart version before the first sync (`targetRevision: "*"` placeholders are marked `TODO`).
- Roll back with `git revert` of the promotion commit.

## Before the first sync

- [ ] Pin chart versions in `clusters/prod/platform/*.yaml`
- [ ] Replace `example.com` hosts and the ACME email (`grep -rn TODO .`)
- [ ] Seal the DocFlow AWS credentials and database passwords
- [ ] Add Redis, Redpanda, Loki, Alloy, Tempo and the OpenTelemetry Collector Applications
