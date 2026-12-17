# containerd_apparmor

Preload containerd's default AppArmor profile, `cri-containerd.apparmor.d`,
with the stacked-peer fix from
[containerd/containerd#14487](https://github.com/containerd/containerd/pull/14487).

On Ubuntu kernels with `kernel.apparmor_restrict_unprivileged_unconfined=1`
(the default on the MyDOME nodes, Ubuntu 26.04), containers are labeled
`cri-containerd.apparmor.d//&unconfined`. containerd's built-in profile only
allows signals and ptrace for the plain label, so processes in the same
container cannot signal each other. PostgreSQL then fails with
`could not signal for checkpoint: Permission denied`.

containerd does not write its own profile when one with this name is already
loaded, so this profile replaces it. The role installs the profile under
`/etc/apparmor.d`, so `apparmor.service` loads it at boot before K3s starts.
It also loads it immediately, which updates running containers too. Hosts
without AppArmor are skipped.

## Removal

Remove this role once K3s bundles a containerd release with the fix (the
`release/2.0`, `2.3`, and `2.4` backports were merged in November 2026;
containerd `v2.3.7`, bundled with K3s `v1.36.7+k3s1`, does not include it).
Otherwise this copy hides future changes to containerd's default profile.
To remove it, delete `/etc/apparmor.d/cri-containerd.apparmor.d` and reboot
the node, so containerd loads its own profile again.

## Variables

| Variable | Default | Description |
| --- | --- | --- |
| `containerd_apparmor_profile_name` | `cri-containerd.apparmor.d` | Profile name containerd uses for `runtime/default`. |
| `containerd_apparmor_profile_path` | `/etc/apparmor.d/cri-containerd.apparmor.d` | Installed profile file. |
