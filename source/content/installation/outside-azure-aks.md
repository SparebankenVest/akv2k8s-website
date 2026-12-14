---
title: "Installing outside Azure AKS"
description: "Learn how to install Azure Key Vault to Kubernetes outside Azure AKS"
---

> Make sure to check the [requirements](requirements) before installing.

**Use [Azure Workload Identity](with-azure-workload-identity) if your cluster supports federation.** Outside AKS, obtain the OIDC issuer URL from your Kubernetes provider and configure the Workload Identity webhook. Do not rely on the chart's `azureCloudConfig` default, which expects Azure cloud configuration.

Akv2k8s rely heavily on Helm to configure its Kubernetes resources. If Helm is not an option, see [Installing without Helm](without-helm).

## Other Configurations

* `global.logLevel` - is `info` by default. To increase log level use either `debug` or `trace`.
* `global.logFormat` - is `text` by default. To use json, set log format to `json`.
* `env_injector.networkPolicy.enabled` - set to `true` (chart 2.9.0 and later) to create an ingress NetworkPolicy for the Env Injector. It is `false` by default, and we recommend enabling it. Use `env_injector.networkPolicy.webhookFrom` and `env_injector.networkPolicy.httpAndMtlsFrom` to restrict which peers can reach the webhook TLS port and the HTTP/mTLS ports. Your cluster's network plugin must enforce NetworkPolicies.

## Installation

### Create a dedicated namespace

A dedicated namespace needs to be created for akv2k8s:

```bash
kubectl create ns akv2k8s
```

...or provide `--create-namespace` with Helm 3.

### Legacy fallback with a client secret

Use this fallback only if federation and managed identity are unavailable. Use a dedicated service principal with the minimum required permissions. Provision a Kubernetes Secret named `akv2k8s-azure-credentials` in the release namespace with the keys `AZURE_TENANT_ID`, `AZURE_CLIENT_ID`, and `AZURE_CLIENT_SECRET`. Keep the secret value out of Helm values and command-line arguments.

Add Helm repository:

```bash
helm repo add spv-charts https://charts.spvapi.no
helm repo update
```

Save these values in `values.yaml`. `global.envFromSecret` supplies the existing Secret to both akv2k8s components. Use `controller.envFromSecret` and `env_injector.envFromSecret` instead if the components use separate identities.

```yaml
global:
  keyVaultAuth: environment
  envFromSecret:
    - name: akv2k8s-azure-credentials
```

```bash
helm upgrade --install akv2k8s spv-charts/akv2k8s \
  --namespace akv2k8s \
  --values values.yaml
```

### Legacy Charts

Prior to Akv2k8s version 1.1, two Helm charts existed: `azure-key-vault-controller` and `azure-key-vault-env-injector`. These are deprecated in favor of the new `akv2k8s` chart. The old Charts used Helm 2 and the new Chart uses Helm 3. For this reason we still maintain the old charts for version 1.1, but we will not maintain future versions after 1.1. Those will only be available in the `akv2k8s` Chart.
