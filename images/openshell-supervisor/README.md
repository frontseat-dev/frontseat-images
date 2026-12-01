# openshell-supervisor

NVIDIA OpenShell's supervisor, `openshell-supervisor`, built from
OpenShell's source at v0.1.10 with Frontseat's patch applied
(`packages/openshell-supervisor`): an IPv4-mapped loopback connect is
local, so a dual-stack socket reaching 127.0.0.1 is not refused by an
offline sandbox. Nothing else: `/openshell-supervisor`, where OpenShell's
own supervisor image has it.

`ghcr.io/frontseat-dev/openshell-supervisor`
