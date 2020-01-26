### Overview
Needing a way to express both cloud creation and orchestration in a single succinct and NocWorx-readable format we developed the FIAT templating system.  These are used by NocWorx to map packages to actual infrastructure/application comobos.

### V1 Format [Managed Hosting]

```yaml
---

environment:
  hardware:
    servers:
      - role: "lb"                        # required: [a-zA-Z]+
        image: "< openstack image name >" # required: must be valid in OpenStack
        flavor: "< openstack flavor >"    # required: must be valid in OpenStack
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
