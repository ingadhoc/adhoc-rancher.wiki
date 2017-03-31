## All Use cases

To keep things simple documentation for all use cases will be mentioned here

### Postfix Base Stack Service

1. Odoo must be able to send email via this service.
2. Postfix service must be able to respond to rejected email correctly.

To be determined issues:

1. How to handle per node Postfix service being able to deal with rejections for other Odoo instances on other
nodes.
2. DNS configuration for this service at the MX and A record level.
3. DNS configuration for DKIM and similar technology.
4. Load balancer front for Postfix instances.

