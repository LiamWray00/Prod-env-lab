# nat
Source NAT (masquerade) on lab-1, out ens18 (uplink).
Lab segments 10.10.10.0/24 and 10.10.20.0/24 leave as lab-1's home-network IP.

Config is in ../firewall/nftables.conf (`table ip nat`), so there is one file to load.

Verified: `ping 1.1.1.1` from lab-2 works.
