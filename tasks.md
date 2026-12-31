# Foundational Concepts and Tools Prerequisite 02b-1 – Kubernetes Services & NodePort

Builds on Prerequisite 02a – iptables fundamentals.
Continues in Prerequisite 02b-2 – Egress NAT, policy & persistence, which covers MASQUERADE, NetworkPolicy, and save/restore.
The fake demo endpoints are not a working application. See
visual recording and its application in
Lab 02 Service NAT.

**Covers prereqs for:** lab01-cni (KUBE-SERVICES chains), lab02-services-dns (ClusterIP DNAT and NodePort)

This episode shows what kube-proxy generates for ClusterIP and NodePort Services and how to read those chains.

---

## Setup

```bash
# Needs a Linux host with Docker. The container gets CAP_NET_ADMIN so iptables works inside it;
docker run --rm -it --cap-add NET_ADMIN --cap-add NET_RAW \
  --name p02-netlab nicolaka/netshoot:latest bash
# netshoot already ships iptables, iproute2 and netcat; no apt-get install is needed.
# Later, `nc -zv 10.96.0.10 80` tests the fake Service port: -z is zero-I/O mode
# (connect only, no data) and -v is verbose; no endpoint answers, but the first SYN
# triggers DNAT and bumps the rule counters.
# The video runs the same image detached with `sleep infinity` and prefixes each command
# with `docker exec p02-netlab`.
# netshoot also ships tcpdump; Wireshark (or tshark) on the host can open the captured pcap.
```

---

## Task 1 – kube-proxy Chain Pattern (ClusterIP)

When you create a ClusterIP service, kube-proxy creates this pattern. In a real
cluster these nat chains live in the node network namespace; a Pod packet reaches them after
crossing its veth pair. `KUBE-SEP` means **Service EndPoint**: one chain per
ready endpoint, each holding that endpoint's DNAT rule.

```
KUBE-SERVICES
  └── KUBE-SVC-<hash>          (matches clusterIP:port)
        ├── KUBE-SEP-<hash1>   (50% probability → pod1)
        └── KUBE-SEP-<hash2>   (100% = remaining → pod2)

Each KUBE-SEP-* chain:
  └── DNAT --to-destination <podIP>:<podPort>
```

```bash
# Simulate a 2-endpoint ClusterIP service (10.96.0.10:80 → 2 pods)
# Service CIDR 10.96.0.0/12 -> ClusterIP 10.96.0.10; Pod CIDR 10.244.0.0/16 -> Pods 10.244.1.5, 10.244.2.7
CLUSTER_IP="10.96.0.10"
POD1="10.244.1.5"
POD2="10.244.2.7"

iptables -t nat -N KUBE-SVC-DEMO
iptables -t nat -N KUBE-SEP-DEMO1
iptables -t nat -N KUBE-SEP-DEMO2

# Load balancing: 50% to pod1, then all remaining to pod2
# -m statistic loads the statistic match module
iptables -t nat -A KUBE-SVC-DEMO -m statistic --mode random --probability 0.5 -j KUBE-SEP-DEMO1
iptables -t nat -A KUBE-SVC-DEMO -j KUBE-SEP-DEMO2

# Each SEP chain does the actual DNAT
iptables -t nat -A KUBE-SEP-DEMO1 -p tcp -j DNAT --to-destination ${POD1}:8080
iptables -t nat -A KUBE-SEP-DEMO2 -p tcp -j DNAT --to-destination ${POD2}:8080

# Build KUBE-SERVICES and add jump rules from PREROUTING and OUTPUT
iptables -t nat -N KUBE-SERVICES
iptables -t nat -A KUBE-SERVICES -d ${CLUSTER_IP}/32 -p tcp --dport 80 -j KUBE-SVC-DEMO
iptables -t nat -A PREROUTING -j KUBE-SERVICES
iptables -t nat -A OUTPUT -j KUBE-SERVICES

# Inspect
iptables -t nat -L KUBE-SERVICES -n --line-numbers
iptables -t nat -L KUBE-SVC-DEMO -n --line-numbers
iptables -t nat -L KUBE-SEP-DEMO1 -n
# Send a TCP SYN to the fake Service IP: -z = zero-I/O connect test (no data),
# -v = verbose; timeout is expected, but the first packet traverses
# KUBE-SERVICES -> KUBE-SVC -> KUBE-SEP and bumps the counters.
timeout 2 nc -zv 10.96.0.10 80
iptables -t nat -L KUBE-SERVICES -n -v

# Optional: capture the translated SYN with tcpdump while the probe runs.
# timeout -s INT 8 stops tcpdump with SIGINT after 8 seconds; -U flushes each packet;
# -p skips promiscuous mode; -nn keeps numeric addresses and ports;
# -i any listens on all interfaces.
timeout -s INT 8 tcpdump -U -p -nn -i any -w - > packets.pcap &
sleep 0.5
timeout 2 nc -zv 10.96.0.10 80
wait
# On the host: docker cp p02-netlab:/packets.pcap . and open packets.pcap in Wireshark.
# Display filter: tcp.flags.syn == 1
# The translated SYN destination is the Pod endpoint chosen by KUBE-SVC
# (10.244.1.5:8080 or 10.244.2.7:8080), not the Service ClusterIP 10.96.0.10:80.
# Source 172.17.0.2 is the Docker lab container bridge IP, not a Pod IP.
# No SYN-ACK follows because the demo endpoints are not real servers.
```

---

## Task 2 – NodePort Rules

NodePort adds an extra KUBE-NODEPORTS chain:

```bash
# -m addrtype loads the addrtype match module; --dst-type LOCAL matches node-owned addresses
iptables -t nat -N KUBE-NODEPORTS
iptables -t nat -A KUBE-NODEPORTS -p tcp --dport 30080 -j KUBE-SVC-DEMO
iptables -t nat -A KUBE-SERVICES -m addrtype --dst-type LOCAL -j KUBE-NODEPORTS
iptables -t nat -L KUBE-NODEPORTS -n --line-numbers
```

---

---

## Summary: Service chain mapping

| Chain | Lab relevance |
|-------|--------------|
| `KUBE-SERVICES` | lab01 task4, lab02 task4 — list services |
| `KUBE-SVC-*` | lab02 task4 — trace ClusterIP to pods |
| `KUBE-SEP-*` | lab02 task4 — identify endpoint IPs |
| `KUBE-NODEPORTS` | lab02 task1 — NodePort inspection |

---

## Next

Continue with Prerequisite 02b-2 – Egress NAT, policy & persistence.

**Next:** Prerequisite 03 – DNS

## Related CKNE labs

Use this model in Lab 01 and Lab 02.
