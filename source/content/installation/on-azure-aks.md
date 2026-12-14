---
title: "Installing on Azure AKS"
description: "How to install Azure Key Vault to Kubernetes (akv2k8s) on Azure AKS"
---

> Make sure to check the [requirements](requirements) before installing.

**For new AKS installations, follow [Installing with Azure Workload Identity](with-azure-workload-identity).** Configure the akv2k8s service accounts with federated credentials and set `global.keyVaultAuth` to `environment-azidentity` in your Helm values.

The chart's `azureCloudConfig` default is retained for compatibility. If you already use it with a managed identity, the config does not need a reusable password. Do not use a cluster-wide service-principal client secret in `azure.json` for new installs. See [Authentication with Azure Key Vault](../security/authentication) for migration guidance.

Akv2k8s rely heavily on Helm to configure its Kubernetes resources. If Helm is not an option, see [Installing without Helm](without-helm).

## Configurations

The akv2k8s Helm chart support many [configuration options](https://github.com/SparebankenVest/public-helm-charts/blob/master/stable/akv2k8s/README.md#configuration). Here is a few to consider before installing:

* `global.keyVaultAuth` - set to `environment-azidentity` with the federated identity setup described above. Check for component-specific overrides when upgrading.
* `global.logLevel` - is `info` by default. To increase log level use either `debug` or `trace`.
* `global.logFormat` - is `text` by default. To use json, set log format to `json`.
* `env_injector.networkPolicy.enabled` - set to `true` (chart 2.9.0 and later) to create an ingress NetworkPolicy for the Env Injector. It is `false` by default, and we recommend enabling it. Use `env_injector.networkPolicy.webhookFrom` and `env_injector.networkPolicy.httpAndMtlsFrom` to restrict which peers can reach the webhook TLS port and the HTTP/mTLS ports. Your cluster's network plugin must enforce NetworkPolicies.

## Installation

### Create a dedicated namespace

A dedicated namespace needs to be created for akv2k8s:

```bash
kubectl create ns akv2k8s
```

...or provide `--create-namespace` with Helm 3 below.

### Installing with Helm on Azure AKS

Add Helm repository:

```bash
helm repo add spv-charts https://charts.spvapi.no
helm repo update
```

```bash
helm upgrade --install akv2k8s spv-charts/akv2k8s \
  --namespace akv2k8s \
  --values values.yaml
```

Use the `values.yaml` from the [Workload Identity setup](with-azure-workload-identity). For other settings, see the [Helm chart for akv2k8s](https://github.com/SparebankenVest/public-helm-charts/tree/master/stable/akv2k8s).

### Legacy Charts

Prior to Akv2k8s version 1.1, two Helm charts existed: `azure-key-vault-controller` and `azure-key-vault-env-injector`. These are deprecated in favor of the new `akv2k8s` chart. The old Charts used Helm 2 and the new Chart uses Helm 3. For this reason we still maintain the old charts for version 1.1, but we will not maintain future versions after 1.1. Those will only be available in the `akv2k8s` Chart.
