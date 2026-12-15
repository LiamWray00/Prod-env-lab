# dns
Internal DNS server config and zone files.

BIND on lab-3 (10.10.10.10), authoritative for `lab.internal`.
- named.conf.local → /etc/bind/named.conf.local (declares the zone)
- db.lab.internal → /etc/bind/db.lab.internal (the records)

Bump the SOA serial on every edit. Check before restarting:
`named-checkconf && named-checkzone lab.internal /etc/bind/db.lab.internal`

Verified from lab-2: `dig lab-3.lab.internal` returns 10.10.10.10 across the router.
