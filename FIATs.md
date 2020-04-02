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
        network_type: "nat|public"        # optional: default=nat. "public" should be used for MH to ensure > 1 IP allowed 
        public_ipv4_count: 0              # optional: number of public IPs to assign to the primary interface.  If NAT network_type is used then this value can only be 1
        password: true                    # optional: auto-generate password and allow password login ssh? default=false
        ssh_keys: [< id >, ... ]          # optional: List of ssh key ids for authorized_keys. default=[]
        hostname: "lb01.lwclient.net"     # optional: default=auto-generate a hostname
        volume_type: "default"            # optional: "default" == local storage, "rbd-1" == ceph
        volume_size: 50                   # optional: Size of boot volume in GB. Defaults to flavor disk size
        cloudinit:                        # optional: default=<none>
          runcmd:                         # only 'runcmd' support (for now)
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
