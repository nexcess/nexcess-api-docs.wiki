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
        security_groups:
          - "ping"
          - "ssh"
          - "fileserver"
      - role: "web"
        image: "centos-7-x86_64-1704"
        flavor: "nex1.small"
        public_ip: false
        quantity: 3
        security_groups:
          - "ping"
          - "ssh"
          - "web"
      - role: "fpm"
        image: "centos-7-x86_64-1704"
        flavor: "nex1.small"
        public_ip: false
        security_groups:
          - "ping"
          - "ssh"
          - "fpm"
      - role: "db"
        image: "centos-7-x86_64-1704"
        flavor: "nex1.small"
        public_ip: false
        security_groups:
          - "ping"
          - "ssh"
          - "database"
      - role: "lb_web"
        image: "centos-7-x86_64-1704"
        flavor: "nex1.small"
        public_ip: false
        security_groups:
          - "ping"
          - "ssh"
          - "web"
          - "secure-web"
          - "haproxy-stats"
      - role: "lb_fpm"
        image: "centos-7-x86_64-1704"
        flavor: "nex1.small"
        public_ip: false
        security_groups:
          - "ping"
          - "ssh"
          - "fpm"
          - "haproxy-stats"
      - role: "lb_external"
        image: "centos-7-x86_64-1704"
        flavor: "nex1.small"
        public_ip: true
        security_groups:
          - "ping"
          - "ssh"
          - "web"
          - "secure-web"
          - "haproxy-stats"
    links:
      lb_external:
        - type: "public" # Special tag, no role required since it's connecting to everyone
        - role: "lb_varnish"
          type: "internal" # The default
      lb_varnish:
        - role: "varnish"
      varnish:
        - role: "lb_web"
      lb_web: 
        - role: "web"
      web:
        - role: "lb_fpm"
        - role: "fs"
      lb_fpm:
        - role: "fpm"
      fpm:
        - role: "fs"
        - role: "lb_redis"
        - role: "lb_db"
      lb_redis:
        - role: "redis"
      redis:
        - role: "lb_db"
      lb_db:
        - role: "db"
deploy:
  hooks:
    pre: |
      "echo deploy_hi"
    post: |
      "echo deploy_ho"
```

### V1 Format [Managed Apps]

```yaml
---

environment:
  hooks:
    pre: |
      "echo hi"
    post: |
      "echo ho"
  cron:
    - name: "test"
      minute: "0"
      hour: "5,2"
      job: "echo 'hi' > /dev/null'"
  software:
    php:
      version: "7.1.10"
      base_packages:
        - "php-ldap"
      pecl_modules:
        - "php-pecl-redis"
      ini_config:
        - name: "memory_limit"
          value: "1024M"
        - name: "max_execution_time"
          value: 49
  hardware:
    servers:
      - role: "fs"
        image: "centos-7-x86_64-1704"
        flavor: "nex1.small"
        public_ip: false
        security_groups:
          - "ping"
          - "ssh"
          - "fileserver"
      - role: "web"
        image: "centos-7-x86_64-1704"
        flavor: "nex1.small"
        public_ip: false
        quantity: 3
        security_groups:
          - "ping"
          - "ssh"
          - "web"
      - role: "fpm"
        image: "centos-7-x86_64-1704"
        flavor: "nex1.small"
        public_ip: false
        security_groups:
          - "ping"
          - "ssh"
          - "fpm"
      - role: "db"
        image: "centos-7-x86_64-1704"
        flavor: "nex1.small"
        public_ip: false
        security_groups:
          - "ping"
          - "ssh"
          - "database"
      - role: "lb_web"
        image: "centos-7-x86_64-1704"
        flavor: "nex1.small"
        public_ip: false
        security_groups:
          - "ping"
          - "ssh"
          - "web"
          - "secure-web"
          - "haproxy-stats"
      - role: "lb_fpm"
        image: "centos-7-x86_64-1704"
        flavor: "nex1.small"
        public_ip: false
        security_groups:
          - "ping"
          - "ssh"
          - "fpm"
          - "haproxy-stats"
      - role: "lb_external"
        image: "centos-7-x86_64-1704"
        flavor: "nex1.small"
        public_ip: true
        security_groups:
          - "ping"
          - "ssh"
          - "web"
          - "secure-web"
          - "haproxy-stats"
    links:
      lb_external:
        - type: "public" # Special tag, no role required since it's connecting to everyone
        - role: "lb_varnish"
          type: "internal" # The default
      lb_varnish:
        - role: "varnish"
      varnish:
        - role: "lb_web"
      lb_web: 
        - role: "web"
      web:
        - role: "lb_fpm"
        - role: "fs"
      lb_fpm:
        - role: "fpm"
      fpm:
        - role: "fs"
        - role: "lb_redis"
        - role: "lb_db"
      lb_redis:
        - role: "redis"
      redis:
        - role: "lb_db"
      lb_db:
        - role: "db"
deploy:
  hooks:
    pre: |
      "echo deploy_hi"
    post: |
      "echo deploy_ho"
```