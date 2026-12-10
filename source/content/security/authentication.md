---
title: "Authentication with Azure Key Vault"
description: "Learn about the different options for authenticating with Azure Key Vault."
---

**For new installations, use [Azure Workload Identity](../installation/with-azure-workload-identity) wherever your cluster supports it.** Configure it for the akv2k8s Controller and Env-Injector service accounts. This uses short-lived federated credentials instead of a reusable client secret.

| Configuration | When to use it |
| --- | --- |
| Workload Identity with `environment-azidentity` | Recommended. Requires an OIDC issuer, the Workload Identity webhook, and a federated credential for each akv2k8s service account. Setting the auth mode alone does not enable Workload Identity. |
| `azureCloudConfig` with managed identity | Compatibility option for existing deployments. The cloud config selects a managed identity and does not need a service-principal client secret. |
| `azureCloudConfig` with a service-principal client secret in `azure.json` | Legacy compatibility only. Do not use this for new installations or mount a cluster-wide client secret into the Env-Injector. Migrate existing installations to Workload Identity or managed identity. |
| `environment` with a dedicated service principal | Legacy fallback if federation and managed identity are unavailable. Use a least-privilege identity and reference an [existing Kubernetes Secret](../installation/outside-azure-aks#legacy-fallback-with-a-client-secret). |

The Helm chart defaults to `azureCloudConfig` for compatibility. That default does not tell you whether your deployment uses managed identity or a client secret; the contents of the cloud config determine that. Likewise, `environment-azidentity` selects the Azure SDK credential chain and can use other credentials if configured. Remove old client-secret environment variables and Secret references when migrating to Workload Identity.

## AKV Authentication with the Controller

The Controller reads Azure Key Vault objects and syncs them to Kubernetes Secrets or ConfigMaps. Grant its identity only the [Key Vault permissions](authorization) it needs. `controller.keyVaultAuth` overrides `global.keyVaultAuth` for the Controller.

For more details, see the [akv2k8s Helm chart](https://github.com/SparebankenVest/public-helm-charts/tree/master/stable/akv2k8s/README.md).

## AKV Authentication with the Env-Injector

The Env-Injector is the admission webhook. It may need read access to a private registry to inspect the image's startup command. The injected `azure-keyvault-env` process runs inside the workload pod and reads Key Vault at startup.

With `env_injector.authService: true`, the workload obtains a Key Vault access token from the injector's auth service. Workload Identity on the injector does not give each application its own Azure identity. If you disable the auth service for per-workload credentials, the injected `azure-keyvault-env` process in the 1.8 release line uses the legacy environment credential provider; it does not consume the projected Workload Identity token directly. `env_injector.keyVaultAuth` overrides `global.keyVaultAuth` for the injector, not for the injected process.

### Using Azure Workload Identity

Set the Key Vault auth mode to `environment-azidentity` to make akv2k8s use Azure SDK `DefaultAzureCredential`.

```yaml
global:
  keyVaultAuth: environment-azidentity
```

When used with Azure Workload Identity, the workload identity webhook injects the environment variables and token file required by `DefaultAzureCredential`. See [Installing with Azure Workload Identity](../installation/with-azure-workload-identity) for the required labels, service account annotations, and federated credentials.

## Custom AKV Authentication Options

Prefer federation to long-lived credentials. The options below describe the credential providers; `DefaultAzureCredential` is used by the Controller and Env-Injector with `environment-azidentity`.

| Authentication type |	Environment variable         | Description |
| ------------------- | ---------------------------- | ------------ |
| Azure SDK DefaultAzureCredential | `AZURE_CLIENT_ID` | Used by `environment-azidentity`, including Azure Workload Identity. Other environment variables are injected by Azure Workload Identity or configured according to Azure SDK credential support. |
| Client credentials 	| `AZURE_TENANT_ID` 	         | The ID for the Active Directory tenant that the service principal belongs to. |
|                     |	`AZURE_CLIENT_ID` 	         | The name or ID of the service principal. |
|                     |	`AZURE_CLIENT_SECRET`        | The secret associated with the service principal. |
| Certificate 	      | `AZURE_TENANT_ID`            | The ID for the Active Directory tenant that the certificate is registered with. |
|                     | `AZURE_CLIENT_ID`            | The application client ID associated with the certificate. |
|                     | `AZURE_CERTIFICATE_PATH`     | The path to the client certificate file. |
|                     | `AZURE_CERTIFICATE_PASSWORD` | The password for the client certificate. |
| Username/Password   | `AZURE_TENANT_ID`            | The ID for the Active Directory tenant that the user belongs to. |
|                     | `AZURE_CLIENT_ID`            | The application client ID. |
|                     | `AZURE_USERNAME`             | The username to sign in with.
|                     | `AZURE_PASSWORD`             | The password to sign in with. |

Store sensitive values in an existing Kubernetes `Secret` and reference it from the chart. Do not put client secrets or passwords in Helm command-line arguments or values files.

See the [Azure SDK for Go authentication overview](https://learn.microsoft.com/en-us/azure/developer/go/sdk/authentication/authentication-overview) for environment-based authentication details.
