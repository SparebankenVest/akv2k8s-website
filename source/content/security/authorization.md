---
title: "Authorization"
description: "Learn how to set the proper access rights in Azure Key Vault"
---

No matter which [authentication](authentication) option is used, the authenticated account will need `get` permissions to the different object types in Azure Key Vault.

Grant access to the identity configured for each akv2k8s component. Prefer a dedicated identity and scope permissions to the vaults and object types it needs.

## Vaults using Azure RBAC

For secrets, assign **Key Vault Secrets User** at the vault scope. Use the identity's principal (object) ID, not its application client ID. See [Azure Key Vault RBAC roles](https://learn.microsoft.com/en-us/azure/key-vault/general/rbac-guide) for certificate and key permissions.

## Vaults using access policies

Grant `get` only for the types akv2k8s reads. The examples use the Azure identity's client ID with `--spn`.

Azure Key Vault Secrets:

```bash
az keyvault set-policy \
  --name "$KEYVAULT_NAME" \
  --secret-permissions get \
  --spn "$AZURE_CLIENT_ID"
```

Azure Key Vault Certificates:

```bash
az keyvault set-policy \
  --name "$KEYVAULT_NAME" \
  --certificate-permissions get \
  --spn "$AZURE_CLIENT_ID"
```

Azure Key Vault Keys:

```bash
az keyvault set-policy \
  --name "$KEYVAULT_NAME" \
  --key-permissions get \
  --spn "$AZURE_CLIENT_ID"
```
