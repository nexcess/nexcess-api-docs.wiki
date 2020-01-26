### Overview
Needing a way to express both cloud creation and orchestration in a single succinct and NocWorx-readable format we developed the FIAT templating system.  These are used by NocWorx to map packages to actual infrastructure/application comobos.

### V1 Format [Managed Hosting]

```yaml
---

environment:
  hardware:
    servers:
      - role: "lb"
        image: "< openstack image name >"
        flavor: "< openstack flavor >"
        public_ip: true # if omitted - defaults to false
        hostname: "lb01.lwclient.net" # if omitted will be auto-generated
        cloudinit:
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
