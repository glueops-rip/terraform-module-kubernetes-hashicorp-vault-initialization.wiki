# Prerequisites

## Ensure Pods are Running

- Before you do anything with Vault, ensure all the pods are `Running`.

```bash
kubectl get pods -n glueops-core-vault
```
Expected output:

<img width="560" alt="image" src="https://user-images.githubusercontent.com/6570292/231230655-d8dfc275-9afd-4a30-9c6c-625c6636ec68.png">

- If they are in a non `Running` status such as: `Pending`, `Container Creating`, or `CrashbackLooping` you will need to diagnosis what is wrong before you can continue.

## Establish a connection to the vault cluster

```bash
kubectl -n glueops-core-vault port-forward svc/vault-ui 8200:8200
```

### Next Steps

- Now that you have a connection open to Vault, on the same machine open a new terminal and run `export VAULT_SKIP_VERIFY=true`
  - We use a self-signed certificate for vault and this ignores the self-signed certificate errors.
- You can now run your terraform commands to either initialize or unseal the cluster.
