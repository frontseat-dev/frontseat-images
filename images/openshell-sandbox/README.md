# openshell-sandbox

NVIDIA OpenShell's sandbox, `openshell-sandbox`, built from OpenShell's
source at v0.1.10 with Frontseat's patches applied
(`packages/openshell-sandbox`): an IPv4-mapped loopback connect is
local, so a dual-stack socket reaching 127.0.0.1 is not refused by an
offline sandbox; and a workload may signal a process group of its own
(`kill(0)`, `kill(-pgid)`), while the sandbox's own group and every
process (`kill(-1)`) stay refused. Nothing else: a static `/openshell-sandbox`, where
OpenShell's own sandbox image has it.

`ghcr.io/frontseat-dev/openshell-sandbox`
