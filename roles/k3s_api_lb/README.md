# K3s API load balancer

The K3s deployment playbook installs HAProxy and Keepalived on each server
before upgrading or installing K3s. It follows the
[K3s HAProxy/Keepalived example](https://docs.k3s.io/datastore/cluster-loadbalancer),
adapted to run alongside K3s: HAProxy listens on TCP 7443 and forwards to
all server addresses on TCP 6443. TCP checks remove unreachable backends.
Keepalived uses unicast VRRP on `eth0`; a failed HAProxy service relinquishes
the VIP. The servers are updated one at a time.

The API registration address is `https://172.16.11.109:7443`. New servers
and agents use it through the K3s collection's `api_endpoint` and `api_port`.
The K3s configuration includes the VIP and `k3s.srv.mydome.ro` as TLS SANs.
Existing external kubeconfigs are not rewritten; update their server URL to
the VIP and port, or use the DNS name if it resolves to the VIP. Kube-vip
continues to manage Kubernetes Service addresses independently.

Before deploying, reserve the VIP, ensure VRID 51 is unused on this network,
and permit TCP 7443, TCP 6443 between servers, and IP protocol 112 (unicast
VRRP) between their `eth0` addresses. All servers must share the VIP's layer-2
network, and the network must allow the floating address and gratuitous ARP.
The inventory addresses must be the primary IPv4 addresses of that interface.
This role owns `/etc/haproxy/haproxy.cfg` and
`/etc/keepalived/keepalived.conf`.

Run the normal K3s deployment playbook from the Ansible directory:

```sh
ansible-playbook -i inventories/MyDOME/all.yaml playbooks/k3s_deployment.yaml
```

Verify the VIP appears on exactly one server with `ip addr show dev eth0`,
and check the API through `https://172.16.11.109:7443`. Test failover during a
maintenance window by stopping HAProxy on the VIP owner, confirming the VIP
moves and the API remains reachable, then starting HAProxy again. Existing
connections may need to reconnect. Three servers provide etcd quorum only
when at least two are available; a shared hypervisor remains a single point
of failure.
