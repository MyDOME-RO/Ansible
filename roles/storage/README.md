# storage

Local replacement for `fedora.linux_system_roles.storage` on Ubuntu, using
`community.general` LVM/filesystem modules and `ansible.posix.mount`. It does
not require Blivet or distribution-specific Blivet package variables.

Uses the existing `storage_pools` list and `storage_safe_mode: true`. Each pool
supports `name`, `type: lvm`, `state: present`, `disks` (absolute device paths),
and optional `volumes`. Each volume supports `name`, `size`, `fs_type` (xfs or
ext4), `mount_point`, optional `mount_options`, and `state: present`. Sizes such
as `15 GiB` are accepted. A pool without volumes creates only the volume group,
leaving its space available for OpenEBS. The existing `storage_pool_openebs`
variable is passed as `storage_pools` by the server play.

This is intentionally a non-destructive subset of the upstream role. Unsupported
settings and `storage_safe_mode: false` fail explicitly. It never shrinks logical
volumes, removes physical volumes, overwrites filesystems, or mounts over a
nonempty unmounted directory. Existing mounts must use the intended LV.
Run with privilege escalation and gathered facts. The required collections
are already included in the Ansible requirements.

**Existing K3s nodes:** the role will refuse to mount over populated
`/var/lib/kubelet` or `/var/lib/containerd`. Stop their users and perform a
planned data migration first; this role does not migrate data or stop services.
Do not remove live data to bypass this guard. Ensure each configured disk is
the intended, unused device before applying the playbook.

The mount-safety tests can be run with `ansible-playbook -i <linux-inventory>
roles/storage/tests/preflight.yml`. They use an isolated temporary directory
and do not provision disks. The role requires `community.general >= 10.4.0`
for non-destructive volume-group extension.
