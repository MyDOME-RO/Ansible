# flux_bootstrap

Bootstrap Flux on K3s servers from the
[k3s-manifests](https://github.com/MyDOME-RO/k3s-manifests) repository, and keep
it bootstrapped. The role:

1. Clones the repository on the Ansible controller over SSH with a read-only
   deploy key, checking GitHub's pinned host keys.
2. Copies `clusters/production/flux-system/gotk-components.yaml` and
   `gotk-sync.yaml` into the K3s auto-deploy directory
   (`/var/lib/rancher/k3s/server/manifests`) as `flux-system-*.yaml`.
3. Writes the `flux-system` Secret (deploy key and known hosts) next to them,
   so Flux can read the repository after it becomes private. The key never
   goes to Git.
4. Writes the `sops-age` Secret (age private key) so Flux can decrypt
   SOPS-encrypted manifests such as the root CA.
5. Waits until the `flux-system` Kustomization is ready.

K3s applies the files itself, and Flux then manages `clusters/production`
from Git, including its own components. `playbooks/k3s_deployment.yaml` runs
the role after both the install (`site`) and the upgrade paths.

## Requirements

- Ansible Core 2.17 or newer, with `git` and `ssh` on the controller.
- K3s servers in the inventory's `server` group, and root access on them.

## Deploy key setup

1. Generate a key pair: `ssh-keygen -t ed25519 -N '' -C flux-k3s-manifests -f flux_deploy_key`.
2. Add `flux_deploy_key.pub` as a **read-only** deploy key under the
   repository's *Settings > Deploy keys*.
3. Store the private key in the inventory vault as
   `vault_flux_bootstrap_ssh_private_key`, and map it in
   `group_vars/k3s_cluster`:

   ```yaml
   flux_bootstrap_ssh_private_key: "{{ vault_flux_bootstrap_ssh_private_key }}"
   ```

4. Delete the local key files.

## SOPS age key

Store the age private key (the `AGE-SECRET-KEY-1...` line, with its comment
lines) in the vault as `vault_flux_sops_age_key`, and map it:

```yaml
flux_bootstrap_sops_age_key: "{{ vault_flux_sops_age_key }}"
```

Its public key is the `age` recipient in k3s-manifests' `.sops.yaml`.

## Variables

| Variable | Default | Description |
| --- | --- | --- |
| `flux_bootstrap_ssh_private_key` | `""` | Deploy key private key. Required. |
| `flux_bootstrap_sops_age_key` | `""` | SOPS age private key. Required. |
| `flux_bootstrap_sops_secret_name` | `sops-age` | Secret referenced by `spec.decryption` in Flux Kustomizations. |
| `flux_bootstrap_repo_url` | `ssh://git@github.com/MyDOME-RO/k3s-manifests` | Repository the controller clones. |
| `flux_bootstrap_branch` | `main` | Branch to clone. |
| `flux_bootstrap_repo_path` | `clusters/production/flux-system` | Folder holding the bootstrap manifests. |
| `flux_bootstrap_manifests` | `[gotk-components.yaml, gotk-sync.yaml]` | Files copied from that folder. |
| `flux_bootstrap_known_hosts` | GitHub host keys | SSH known hosts, for both the clone and Flux. |
| `flux_bootstrap_namespace` | `flux-system` | Namespace of the Secret and Flux objects. |
| `flux_bootstrap_secret_name` | `flux-system` | Secret referenced by the `GitRepository`. |
| `flux_bootstrap_k3s_manifests_dir` | `/var/lib/rancher/k3s/server/manifests` | K3s auto-deploy directory. |
| `flux_bootstrap_k3s_bin` | `/usr/local/bin/k3s` | K3s binary used for the readiness check. |
| `flux_bootstrap_wait` | `true` | Wait for the `flux-system` Kustomization to become ready. |
| `flux_bootstrap_wait_retries` / `flux_bootstrap_wait_delay` | `40` / `15` | Readiness polling (about 10 minutes). |

## Updating Flux

Regenerate the components in k3s-manifests with the new CLI
(`flux install --export > clusters/production/flux-system/gotk-components.yaml`)
and push. Flux upgrades itself from Git; the next playbook run refreshes the
K3s copy so a K3s restart does not reapply an older version.

Deleting the `flux-system-*.yaml` files from the K3s manifests directory does
not uninstall Flux; K3s only stops reapplying them. Do not pass
`--disable=flux-system-*` to K3s: disabled add-ons are uninstalled.
