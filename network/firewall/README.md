# firewall
nftables on lab-1 (virtual machine 1). On the VM: /etc/nftables.conf, loaded on boot by the nftables service.

## Rules (forward chain, default drop)
- Allowed clients (ens20) -> servers (ens19): DNS (UDP/TCP 53), HTTP (80), ping
- Both segments allowed out ens18 to the internet
- Replies to allowed connections pass (established/related); invalid packets dropped
- Everything else between segments is dropped, e.g. clients -> servers SSH, servers -> clients

NAT (masquerade out ens18) lives in the same file; see ../nat/.

## Apply
`sudo nft -c -f /etc/nftables.conf` (syntax check), then `sudo nft -f /etc/nftables.conf`.
Check what's loaded with `sudo nft list ruleset`.

## Verified from lab-2
- `dig lab-3.lab.internal` and `dig +tcp lab-3.lab.internal` return 10.10.10.10
- `ping 10.10.10.10` works
- `nc -zv -w 3 10.10.10.10 22` times out (drop policy works)
- `ping 1.1.1.1` works (NAT works)
