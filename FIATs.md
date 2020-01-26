### Overview
Needing a way to express both cloud creation and orchestration in a single succinct and NocWorx-readable format we developed the FIAT templating system.  These are used by NocWorx to map packages to actual infrastructure/application comobos.

### V1 Format [Managed Hosting]

```yaml
---

environment:
  hardware:
    servers:
      - role: "fs"
        image: "< openstack image name >"
        flavor: "< openstack flavor >"
        public_ip: false
      - role: "web"
        image: "< openstack image name >"
        flavor: "< openstack flavor >"
        public_ip: false
        quantity: 3
      - role: "db"
        image: "< openstack image name >"
        flavor: "< openstack flavor >"
        public_ip: false
      - role: "lb"
        image: "< openstack image name >"
        flavor: "< openstack flavor >"
        public_ip: true
```

### V1 Format [Managed Apps]
