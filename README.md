# CKNE Prerequisite 02b-1 — Kubernetes Services & NodePort

Hands-on lab files for the CKNE course.

**Video:** https://youtu.be/vkL-P344hrk

Build `KUBE-SERVICES`, `KUBE-SVC`, and `KUBE-SEP` iptables chains by hand to see
how kube-proxy implements ClusterIP Services, random load balancing, DNAT to Pod
endpoints, and NodePort.

## What you will do

- Run a disposable netshoot container and inspect its network namespace rules.
- Build a two-endpoint ClusterIP Service chain with `KUBE-SERVICES` → `KUBE-SVC-DEMO` → `KUBE-SEP-DEMO1`/`KUBE-SEP-DEMO2`.
- Read rule counters to prove the first SYN matched the Service chain.
- Capture the translated SYN with `tcpdump` and inspect `tcp.flags.syn == 1` in Wireshark.
- Add `KUBE-NODEPORTS` and verify NodePort 30080 reuses the same Service chain.

## Contents

- `tasks.md` — the hands-on tasks, reference commands, and verification steps.

## Requirements

- Linux host with Docker and permission to run containers.
- No Kubernetes cluster is required; the lab simulates kube-proxy on a single node.
- The container needs `CAP_NET_ADMIN` for iptables and `CAP_NET_RAW` for ping.
- The walkthrough uses `nicolaka/netshoot:latest`, which includes iptables, iproute2, netcat, and tcpdump.

## Run

```bash
docker run --rm -it --cap-add NET_ADMIN --cap-add NET_RAW \
  --name p02-netlab nicolaka/netshoot:latest bash
```

Then follow [`tasks.md`](tasks.md). The fake Service endpoints are not real
servers: the goal is to prove that kube-proxy's DNAT rules run, not to receive an
application response.

## Companion material

The video, recordings, slides, narration scripts, and rendering configuration
live outside this repository. The prerequisite builds on **CKNE Prerequisite 02a
— iptables Fundamentals** and continues with **CKNE Prerequisite 02b-2 — Egress NAT
& NetworkPolicy** and **CKNE Prerequisite 02b-3 — iptables Persistence
& Counters**.

## Trademarks

Linux® is the registered trademark of Linus Torvalds in the U.S. and other countries. Kubernetes® and CKNE are trademarks or registered trademarks of The Linux Foundation. KubeKernel is not affiliated with, sponsored by, or endorsed by The Linux Foundation or the Cloud Native Computing Foundation.
