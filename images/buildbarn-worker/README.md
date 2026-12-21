# buildbarn-worker

Buildbarn's worker, `bb_worker`, built from Buildbarn's source at the
commit its scheduler's release is of (582d07f), with Frontseat's patches
applied (`packages/buildbarn-worker`): it can record what each action
touched of its input root and index it by a weak key (`observe=v1`),
naming each action's record beside it in the index, and
run every action of a build directory in one directory of a fixed name,
so that an action runs at the same path on every worker, keep in the
kernel's page cache what it read of a file the CAS backs, which cannot
change, when the file is opened again, and, on a build directory
configured with `inputRootChanges` (`changes=v1`), let an action write
the files of its input root, each its own copy once written, and keep
what it changed of it (every path written, linked or removed) beside its
result. Nothing else:
`/app/bb_worker`, where Buildbarn's own `bb-worker` image has it, so the
grid's charts take either.

`ghcr.io/frontseat-dev/buildbarn-worker`
