# DNS backup for gsheetagent.app

The Route 53 zone was deleted on December 31, 2026, because the domain no longer resolved.
`gsheetagent.app.json` holds its four records. The zone's own NS and SOA records are left out, because a new zone gets new ones.

To bring it back:

1. Register the domain again, if it has lapsed.
2. `aws route53 create-hosted-zone --name gsheetagent.app --caller-reference "$(date +%s)"`
3. `aws route53 change-resource-record-sets --hosted-zone-id <new zone ID> --change-batch file://aws/dns/gsheetagent.app.json`
4. Set the new zone's name servers at the registrar.

The CloudFront addresses in the file only work while those distributions exist.
