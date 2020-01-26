### Overview
Needing a way to express both cloud creation and orchestration in a single succinct and NocWorx-readable format we developed the FIAT templating system.  These are used by NocWorx to map packages to actual infrastructure/application comobos.

### V1 Format [Managed Hosting]

```yaml
---

environment:
  hardware:
    servers:
      - role: "lb"                        # required
        image: "< openstack image name >" # required
        flavor: "< openstack flavor >"    # required
        public_ip: true                   # optional: default=false
        hostname: "lb01.lwclient.net"     # optional: default=auto-generate a hostname
        cloudinit:                        # optional: default=<none>
          ssh_authorized_keys:
            - "< key >"
          runcmd:
            - "< cmd >"
          bootcmd:
            - "< cmd >"
      - role: "fs"
        image: "< openstack image name >"
        flavor: "< openstack flavor >"
      - role: "web"
        image: "< openstack image name >"
        flavor: "< openstack flavor >"
        quantity: 3
      - role: "db"
        image: "< openstack image name >"
        flavor: "< openstack flavor >"
```

### V1 Format [Managed Apps]
