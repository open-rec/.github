# Security Policy

## Reporting a vulnerability

Keep suspected vulnerabilities out of public issues and discussions. Use **Report a vulnerability**
in the affected repository's Security tab where available. If no private channel is listed,
ask a maintainer in [General](https://github.com/open-rec/openrec/discussions/categories/general)
for a private contact method. Share only the request for a contact method in public.
Send technical details through the private channel.

Include the affected component and version, impact, prerequisites, reproduction steps, and any
suggested mitigation. Do not access data that is not yours, disrupt shared services, or publish the
report before maintainers have coordinated a fix.

Maintainers will acknowledge a complete report as soon as practical, validate its scope, coordinate
fixes across affected repositories, and publish an advisory when users can take corrective action.

## Identify the affected version

Include the [distribution release](https://github.com/open-rec/openrec/releases),
component commit and deployment mode. Use `release/openrec.json` from the affected
checkout to identify the tested component revisions. Note any overrides or custom
builds. Consult that release's notes for migration requirements.

## Deployment responsibility

Example credentials and exposed ports are for isolated development only. Operators must replace
sample secrets, restrict network access, enable authentication where provided, validate TLS
certificates, and follow the deployment security notes before using OpenRec with real data.
