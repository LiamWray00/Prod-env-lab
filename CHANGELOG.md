# Change log

## 2026-11-22
- Created Proxmox bridges vmbr1 (servers) and vmbr2 (clients), no physical ports
- Snapshot lab-1 "before-router"
- Added net1 (vmbr1) and net2 (vmbr2) to lab-1
- Next: static IPs on ens19/ens20, enable IP forwarding

## 2026-11-23
- Snapshot lab-1 "before-static-ips"
- Assigned router interfaces 10.10.10.1/24 (ens19, servers) and 10.10.20.1/24 (ens20, clients) via /etc/netplan/60-lab.yaml
- Enabled IP forwarding via /etc/sysctl.d/99-forwarding.conf
- Issue: ip_forward stayed 0 because the key inside the conf file was misspelled; fixed and verified = 1
- Next: move lab-2 onto vmbr2 and test routing

## 2026-12-14
- Confirmed IP forwarding on lab-1 (persistent via /etc/sysctl.d/99-forward.conf)
- Installed dnsutils, tcpdump, netcat-openbsd on lab-2
- Full-cloned lab-2 → lab-3; new hostname and machine-id
- Fixed lab-3 having no IPv4 after cloning (regenerated missing machine-id, restarted systemd-networkd)
- Installed BIND on lab-3; zone lab.internal created and verified with dig @127.0.0.1

## 2026-12-15
- lab-3 moved to vmbr1, static 10.10.10.10, DNS pointed at itself
- lab-2 moved to vmbr2, static 10.10.20.10, DNS pointed at lab-3
- Disabled cloud-init network config on lab-2 and lab-3
- Fixed lab-2 still getting DHCP (192.168.9.x): moved net0 to vmbr2, applied static netplan
- Verified from lab-2: ping 10.10.20.1, ping 10.10.10.1, ping 10.10.10.10, dig lab-3.lab.internal

## 2026-12-16
- nftables firewall on lab-1: forward default-drop; allow clients -> servers DNS (UDP/TCP 53), HTTP, ping
- NAT (masquerade) out ens18; lab-2 and lab-3 now have internet
- Verified from lab-2: dig (UDP + TCP), ping lab-3, SSH to lab-3 blocked, ping 1.1.1.1
- Added firewall/ and nat/ READMEs; updated network layout and Status
- Week 2 complete. Next: Week 3 Wireshark captures
