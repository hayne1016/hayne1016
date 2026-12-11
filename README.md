## Merged upstream

**SeaweedFS**

- [#13453](https://github.com/seaweedfs/seaweedfs/pull/13453) — a worker at capacity now rejects a task instead of blocking the manager loop.
- [#13520](https://github.com/seaweedfs/seaweedfs/pull/13520) — disk usages are iterated under the topology lock, and atomic counters are snapshotted before use.
- [#13673](https://github.com/seaweedfs/seaweedfs/pull/13673) — the EC source-deletion gate checks the ratio the shards were actually encoded in, not the ratio the job asked for.
