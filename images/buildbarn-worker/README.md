# buildbarn-worker

The grid runs `/app/bb_worker` as the entrypoint on native workers and
mounts it into the runner on workers using FUSE. The recorder indexes
successful actions by weak key and records the inputs they used
(`observe=v2`). On Linux, metadata-only lookups can be distinguished
from reads of immutable files. The worker supports fixed action
directories, FUSE page caching and private copies of writable inputs
whose changes it reports with `changes=v1`.

[The package](../../packages/buildbarn-worker/melange.yaml) builds this
image's program and [the scheduler](../buildbarn-scheduler) from the
same commit of Frontseat's Buildbarn fork. Keep that commit in sync
with Frontseat's `go.work`. Deploy the pair together and use matching
recorder settings in the scheduler queues and clients.

`ghcr.io/frontseat-dev/buildbarn-worker`
