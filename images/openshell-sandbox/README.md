# openshell-sandbox

NVIDIA OpenShell's sandbox, `openshell-sandbox`, built from OpenShell's
source at v0.1.10 with Frontseat's patch applied
(`packages/openshell-sandbox`): an IPv4-mapped loopback connect is
local, so a dual-stack socket reaching 127.0.0.1 is not refused by an
offline sandbox. Nothing else: a static `/openshell-sandbox`, where
OpenShell's own sandbox image has it.

`ghcr.io/frontseat-dev/openshell-sandbox`
