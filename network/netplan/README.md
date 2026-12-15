# netplan
Static network configs. On each VM the file is /etc/netplan/60-lab.yaml;
renamed here by host because they share a filename.
- lab-1.yaml → router (ens19 servers, ens20 clients)
- lab-2.yaml → client, vmbr2, 10.10.20.10
- lab-3.yaml → DNS server, vmbr1, 10.10.10.10
- 99-disable-network-config.cfg → /etc/cloud/cloud.cfg.d/ on lab-2 and lab-3
  (stops cloud-init from overwriting the static config)

Files are chmod 600 permisions on the VMs. Apply with `sudo netplan apply`.
