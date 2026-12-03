<div align="center">

# 🔄 gitops

### Desired state for the platform cluster. Argo CD makes the cluster match this repo, so every deployment and every rollback is a commit.

[![validate](https://github.com/prabhav001/gitops/actions/workflows/validate.yml/badge.svg)](https://github.com/prabhav001/gitops/actions/workflows/validate.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
![Status](https://img.shields.io/badge/status-not%20yet%20synced-orange)

![Argo CD](https://img.shields.io/badge/Argo_CD-EF7B4D?logo=argo&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?logo=kubernetes&logoColor=white)
![Helm](https://img.shields.io/badge/Helm-0F1689?logo=helm&logoColor=white)

**[platform-infra](https://github.com/prabhav001/platform-infra)** (infrastructure + bootstrap) · **[docflow](https://github.com/prabhav001/docflow)** · **[ticketing](https://github.com/prabhav001/ticketing)** (app code + Helm charts)

</div>

> [!NOTE]
> 🚧 The structure is in place. Chart versions are not yet pinned and no cluster is synced yet.

---

## ⚙️ How it works

```mermaid
flowchart LR
    ROOT["root-app.yaml<br/>(platform-infra/bootstrap)"] --> CL["clusters/prod/"]
    CL --> W0["🌊 Wave 0<br/>cert-manager · sealed-secrets · keda"]
    W0 --> W1["🌊 Wave 1<br/>cluster issuers · cloudnative-pg"]
    W1 --> W2["🌊 Wave 2<br/>kube-prometheus-stack"]
    W2 --> W10["🌊 Wave 10<br/>docflow · ticketing"]
```

1. **App-of-apps.** `platform-infra/bootstrap/root-app.yaml` points Argo CD at `clusters/prod/`.
2. **Sync waves.** Every file under `clusters/prod/` is an Argo CD `Application`, ordered by sync wave:

   | Wave | Applications |
   |:---:|---|
   | 0 | cert-manager, sealed-secrets, keda |
   | 1 | cert-manager issuers, cloudnative-pg |
   | 2 | kube-prometheus-stack *(later: loki, alloy, tempo, otel-collector)* |
   | 10 | docflow, ticketing |

3. **Multiple sources.** App `Application`s take the **chart** from the app repo and the **values** from `apps/<app>/` here, so an app change and its deployment are reviewed in different places.
4. **Promotion by PR.** CI in each app repo bumps `image.tag` in `apps/<app>/envs/dev/values.yaml` automatically and opens a PR for `prod`. **Merging that PR is the deployment.**

## 📁 Layout

```text
gitops/
├── clusters/
│   ├── prod/
│   │   ├── platform/   Argo CD Applications for cluster add-ons
│   │   └── apps/       Argo CD Applications for docflow and ticketing
│   └── eks-demo/       Same apps for the on-demand EKS environment
├── platform/           Values and manifests for each add-on
│   ├── cert-manager/   cloudnative-pg/   keda/   sealed-secrets/
│   ├── redis/          redpanda/         observability/
└── apps/
    ├── docflow/        base-values.yaml + envs/{dev,prod,eks-demo}/values.yaml
    └── ticketing/      base-values.yaml + envs/{dev,prod,eks-demo}/values.yaml
```

## 📏 Rules

| | Rule |
|:---:|---|
| 🚫 | Never `kubectl apply` by hand: change this repo. Manual changes are reverted by self-heal. |
| 🔐 | Secrets are committed only as `SealedSecret` resources (`kubeseal`), never as a plain `Secret`. |
| 📌 | Pin every chart version before the first sync (`targetRevision: "*"` placeholders are marked `TODO`). |
| ↩️ | Roll back with `git revert` of the promotion commit. |

## ✅ Before the first sync

- [ ] Pin chart versions in `clusters/prod/platform/*.yaml`
- [ ] Replace `example.com` hosts and the ACME email (`grep -rn TODO .`)
- [ ] Seal the DocFlow AWS credentials and database passwords
- [ ] Add Redis, Redpanda, Loki, Alloy, Tempo and OpenTelemetry Collector Applications

## 📜 License

[MIT](LICENSE)
