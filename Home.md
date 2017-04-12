## Overview an Status

Odoo SaaS via Rancher/Docker: March 2 Beta Release Date

Will provide test beta production capacity via Rancher GUI.

## AdHoc, S.A. Argentina Rancher Odoo as a Service Catalog

Even though the source code is mainly elsewhere we will coordinate the different moving parts (in hierarchical order) in this GitHub Project & Wiki:

1. Stacks: Base (One per node), Odoo (One per instance).
2. Services: Several per Stack (Base: Aeroo, Postfix, Nginx, DNS, Zabbix. Odoo: Odoo, Postgres).
3. Containers: One or more per service (E.g. Odoo: Odoo and Odoo sidekick for stack scoped storage).
4. Monitoring: External Zabbix.

### Stacks

### Services

### Containers

### Monitoring

### Use Cases/Features/Requirements

[Use Cases](https://github.com/unxs0/adhoc-rancher/wiki/Use-Cases)