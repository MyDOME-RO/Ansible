# flux_cli

Install and manage the official Flux CLI binary on Linux. This role does not
install Flux controllers, bootstrap Flux, or modify Kubernetes resources.

The role defaults to the pinned Flux CLI `2.10.2`. Its archive checksums are
pinned per architecture from the `digest` values for the release assets in the
official GitHub Releases API. TLS certificate validation remains enabled.

## Requirements

- Ansible Core 2.17 or newer.
- Linux; Ubuntu is the repository's deployment target.
- `x86_64` (`amd64`) or `aarch64` (`arm64`).
- Root access to create or replace the executable under the install directory.

## Variables

| Variable | Default | Description |
| --- | --- | --- |
| `flux_cli_version` | `"2.10.2"` | Explicit Flux CLI release version (without the `v` prefix). |
| `flux_cli_install_dir` | `/usr/local/bin` | Absolute directory in which `flux` is installed. |
| `flux_cli_check_prerequisites` | `false` | Run read-only `flux check --pre` after binary verification. |
| `flux_cli_kubeconfig` | `/etc/rancher/k3s/k3s.yaml` | Absolute kubeconfig path for shell defaults and the prerequisite check. |
| `flux_cli_configure_shell` | `true` | Manage `/etc/profile.d/flux-cli.sh` for login shells; disabling removes the managed file. |
| `flux_cli_check_prerequisites_become` | `true` | Run the optional prerequisite check as the become user (normally root), to read K3s's protected kubeconfig. |
| `flux_cli_checksums` | See `defaults/main.yml` | Version-to-architecture SHA-256 map. An unmapped release fails before download. |

## Usage

The dedicated playbook targets the inventory's `server` group, not the K3s
worker group:

```sh
ansible-playbook -i inventories/MyDOME/all.yaml playbooks/flux_cli.yaml
```

Override version or enable the optional compatibility check as needed:

```sh
ansible-playbook -i inventories/MyDOME/all.yaml playbooks/flux_cli.yaml \
  -e flux_cli_version=2.10.2 \
  -e flux_cli_check_prerequisites=true
```

The role detects the existing CLI version and skips an identical installation.
Changing the configured version performs either an upgrade or an explicit
downgrade. It downloads only the matching archive from the official FluxCD
GitHub release, verifies the pinned SHA-256 before extraction, verifies the
staged binary, and installs it atomically with root ownership and mode `0755`.
Temporary staging files are removed even when installation fails. Flux reports
its version as YAML (for example, `flux: v2.10.2`); the role matches this
against the configured version without the `v` prefix.

## K3s kubeconfig

K3s writes its administrator kubeconfig to `/etc/rancher/k3s/k3s.yaml`.
Without a kubeconfig, Flux may try `localhost:8080`. The role sets a default
`KUBECONFIG` in `/etc/profile.d/flux-cli.sh` for new login shells. An already
set, nonempty `KUBECONFIG` is preserved. This shell default also affects other
Kubernetes clients, such as kubectl. For the current shell, source the file:

```sh
. /etc/profile.d/flux-cli.sh
```

Non-login shells and automation may not read `/etc/profile.d`; the role passes
`KUBECONFIG` explicitly to its optional prerequisite check and runs that check
with privilege escalation by default. For manual checks with the default
root-readable K3s configuration, use:

```sh
sudo env KUBECONFIG=/etc/rancher/k3s/k3s.yaml /usr/local/bin/flux check --pre
```

Setting an environment variable does not grant permission to read the file.
The role does not copy, create, or loosen permissions on the kubeconfig, which
contains cluster-admin credentials. Do not make it world-readable. For non-K3s
hosts or a dedicated non-root administration account, configure an appropriate
kubeconfig and access permissions separately:

```yaml
flux_cli_kubeconfig: /home/admin/.kube/config
flux_cli_configure_shell: false
flux_cli_check_prerequisites_become: false
```

The kubeconfig need not exist to install the CLI; it must exist and be readable
by the execution user for cluster commands. Shell configuration is managed even
when the desired CLI version is already installed. No cluster resources are
created or changed.

## Updating or rolling back a version

1. Select an explicit, validated Flux release; do not use `latest`.
2. Review the release in the official [FluxCD releases](https://github.com/fluxcd/flux2/releases).
3. Verify the release's `checksums.txt` signature bundle using the upstream
   Sigstore/Cosign release identity and issuer. Compare the intended archive's
   SHA-256 with the corresponding asset `digest` in the official GitHub Releases
   API.
4. Update `flux_cli_version` and add the verified amd64 and arm64 digests under
   that version in `flux_cli_checksums`.
5. Review the source and checksum changes together. For rollback, restore a
   previously reviewed version and its checksum mapping; the role supports
   explicit downgrades.

Signature verification is intentionally a maintainer-side release-update step:
the role does not download and trust a checksum file alongside the archive, and
does not add Cosign or another verifier as a target-host dependency. Runtime
integrity is checked against the checksum committed in Ansible configuration.

## Verification and validation

On the managed host:

```sh
/usr/local/bin/flux version --client
```

Optional read-only compatibility check:

```sh
sudo env KUBECONFIG=/etc/rancher/k3s/k3s.yaml /usr/local/bin/flux check --pre
```

Repository validation commands:

```sh
yamllint --strict \
  roles/flux_cli/defaults/main.yml \
  roles/flux_cli/meta/main.yml \
  roles/flux_cli/tasks/main.yml \
  roles/flux_cli/tasks/install.yml \
  roles/flux_cli/tasks/verify.yml \
  playbooks/flux_cli.yaml
ansible-playbook -i inventories/MyDOME/all.yaml playbooks/flux_cli.yaml --syntax-check
ansible-lint roles/flux_cli playbooks/flux_cli.yaml
ansible-playbook -i localhost, roles/flux_cli/tests/kubeconfig.yml
ansible-playbook -i inventories/MyDOME/all.yaml playbooks/flux_cli.yaml --check --diff
```

The Ansible repository currently has no Molecule or role integration-test
framework. The local kubeconfig regression test uses a mock CLI in a temporary
directory, needs no cluster or sudo, and verifies that the prerequisite command
receives a custom kubeconfig path (including spaces). The other commands cover
YAML, playbook parsing, lint, and check-mode
planning; install, repeat-run, upgrade, downgrade, checksum-failure, and
temporary-file behavior should additionally be exercised in a disposable Linux
test host before production use.

## Troubleshooting

- **Release unavailable or download fails:** confirm the exact pinned version,
  release asset name, target network access, and TLS trust store.
- **Checksum mapping missing or invalid:** add the verified 64-character
  lowercase SHA-256 digest for the selected version and architecture.
- **Unsupported architecture or OS:** this role currently supports Linux
  `x86_64` and `aarch64` hosts only.
- **Permission denied:** ensure the Ansible connection can become root for
  changes under `flux_cli_install_dir`.
- **Version mismatch:** the role validates the staged and installed output;
  confirm the release archive and configured version/checksum pair.
- **Prerequisite check fails:** the CLI is still installed and verified, but
  the optional `flux check --pre` reports cluster compatibility or access
  issues. Confirm `flux_cli_kubeconfig` exists and the execution user can read
  it. K3s Kubernetes `v1.31.12+k3s1` is below the supported range for recent Flux
  releases; configuring kubeconfig does not resolve that compatibility issue.
  This role does not upgrade Kubernetes or alter the cluster.
