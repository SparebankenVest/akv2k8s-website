---
title: "Installing with Azure Workload Identity"
description: "Learn how to run akv2k8s with Azure Workload Identity"
---

**Azure Workload Identity is the recommended setup for new akv2k8s installations.** Configure federated credentials for the Controller and Env-Injector service accounts, and set `global.keyVaultAuth: environment-azidentity` so both components can use their projected tokens through Azure SDK `DefaultAzureCredential`.

## Requirements

In addition to the default [requirements](requirements), the Kubernetes cluster must have Azure Workload Identity configured:

* Azure Workload Identity webhook installed
* OIDC issuer URL configured for the cluster
* A managed identity with access to the Azure Key Vault objects akv2k8s should read

On AKS, [enable the OIDC issuer and Workload Identity](https://learn.microsoft.com/en-us/azure/aks/workload-identity-deploy-cluster). On other clusters, see the [Azure Workload Identity documentation](https://azure.github.io/azure-workload-identity/docs/) for cluster setup.

## Create a Managed Identity

```bash
export RG_NAME="<resource-group>"
export USER_ASSIGNED_IDENTITY_NAME="<identity-name>"

az identity create \
  --name "${USER_ASSIGNED_IDENTITY_NAME}" \
  --resource-group "${RG_NAME}"
```

Get the client ID for the service account annotation:

```bash
export USER_ASSIGNED_CLIENT_ID="$(az identity show \
  --resource-group "${RG_NAME}" \
  --name "${USER_ASSIGNED_IDENTITY_NAME}" \
  --query 'clientId' \
  -o tsv)"
```

Grant the identity only the [Key Vault permissions](../security/authorization) it needs. If the Env-Injector uses this identity to inspect private ACR images, also grant the required registry read permissions. The example shares one identity for simplicity; use separate identities and client IDs when the Controller and Env-Injector need different permissions.

## Configure Federated Credentials

Get the cluster OIDC issuer URL. On AKS:

```bash
export AKS_NAME="<aks-name>"
export AKS_RG_NAME="<aks-resource-group>"
export OIDC_ISSUER_URL="$(az aks show \
  --name "${AKS_NAME}" \
  --resource-group "${AKS_RG_NAME}" \
  --query 'oidcIssuerProfile.issuerUrl' \
  -o tsv)"
```

If you are outside AKS, set `OIDC_ISSUER_URL` to your cluster's issuer. Create a federated credential for the controller service account. Use the actual namespace and service account name Helm will deploy; the examples assume release and namespace `akv2k8s`.

```bash
export SERVICE_ACCOUNT_NAMESPACE="akv2k8s"
export SERVICE_ACCOUNT_NAME="akv2k8s-controller"

az identity federated-credential create \
  --name akv2k8s-controller \
  --identity-name "${USER_ASSIGNED_IDENTITY_NAME}" \
  --resource-group "${RG_NAME}" \
  --issuer "${OIDC_ISSUER_URL}" \
  --subject "system:serviceaccount:${SERVICE_ACCOUNT_NAMESPACE}:${SERVICE_ACCOUNT_NAME}"
```

Create a federated credential for the Env-Injector service account:

```bash
export SERVICE_ACCOUNT_NAMESPACE="akv2k8s"
export SERVICE_ACCOUNT_NAME="akv2k8s-envinjector"

az identity federated-credential create \
  --name akv2k8s-envinjector \
  --identity-name "${USER_ASSIGNED_IDENTITY_NAME}" \
  --resource-group "${RG_NAME}" \
  --issuer "${OIDC_ISSUER_URL}" \
  --subject "system:serviceaccount:${SERVICE_ACCOUNT_NAMESPACE}:${SERVICE_ACCOUNT_NAME}"
```

## Install with Helm

Set `global.keyVaultAuth` to `environment-azidentity`, label the Controller and Env-Injector pods, and annotate each service account with its managed identity client ID. For the auth-service setup shown here, the injected process obtains its Key Vault access token from the injector. The values also enable the Env Injector ingress NetworkPolicy (`env_injector.networkPolicy.enabled`, chart 2.9.0 and later), which we recommend for all installations; your cluster's network plugin must enforce NetworkPolicies.

```yaml
global:
  keyVaultAuth: environment-azidentity
controller:
  podLabels:
    azure.workload.identity/use: "true"
  serviceAccount:
    annotations:
      azure.workload.identity/client-id: "<managed-identity-client-id>"
env_injector:
  authService: true
  networkPolicy:
    enabled: true
  podLabels:
    azure.workload.identity/use: "true"
  serviceAccount:
    annotations:
      azure.workload.identity/client-id: "<managed-identity-client-id>"
```

Apply those values when installing or upgrading akv2k8s:

```bash
helm repo add spv-charts https://charts.spvapi.no
helm repo update
helm upgrade --install akv2k8s spv-charts/akv2k8s \
  --namespace akv2k8s \
  --create-namespace \
  --values values.yaml
```

## Authentication Mode

`environment-azidentity` uses Azure SDK `DefaultAzureCredential`. In a Workload Identity setup, the Azure Workload Identity webhook injects the required environment variables and token file into the akv2k8s pods.

When upgrading, remove old client-secret environment variables and Secret references, and check that `controller.keyVaultAuth` and `env_injector.keyVaultAuth` do not override the global setting. Verify that the updated pods receive projected workload identity tokens and that secret sync and injection still work before retiring the old credentials.
