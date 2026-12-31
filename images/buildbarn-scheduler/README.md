# buildbarn-scheduler

The grid runs `/app/bb_scheduler` with a scheduler configuration
mounted by the deployment. It accounts for CPU and memory across
slots that advertise the same host.

[The worker recipe](../../packages/buildbarn-worker/melange.yaml)
builds the scheduler as a separate package from the same commit.
Deploy it with the matching [worker](../buildbarn-worker).

`ghcr.io/frontseat-dev/buildbarn-scheduler`
