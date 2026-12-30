# Architecture sketch (draft)

This is a scope-stage sketch, not an implementation plan. Components and
boundaries will change once development starts.

```
                 +-------------------+
                 |  CI test history  |   (GitHub Actions / GitLab CI
                 |  ingestion        |    API, per target repo)
                 +---------+---------+
                           |
                           v
                 +-------------------+
                 |  Rerun engine     |   runs a project's test suite
                 |  (flaky detector) |   N times, measures pass/fail
                 +---------+---------+   variance per test
                           |
                           v
                 +-------------------+
                 |  Signal store     |   trust-signal.schema.json
                 |  (per project)    |   documents produced here
                 +---------+---------+
                           |
                  +--------+--------+
                  v                 v
          +---------------+  +---------------+
          |  Public API   |  |  Dashboard    |
          |  (query       |  |  (maintainer- |
          |   signals)    |  |   facing view)|
          +---------------+  +---------------+
```

Scope note: flaky-test detection runs across all four tools/ecosystems
(Maven, Gradle, pip, npm). Build-reproducibility is produced by ReproGuard
itself only for Maven/Gradle (Java) — a gap existing tooling doesn't cover.
For pip and npm, the reproducibility field is populated by ingesting Google
OSS Rebuild's published attestations, not by re-running our own rebuild
checks — see `buildReproducibility.source` in the schema.

Validation: detector output is checked against the idoft labeled dataset
(precision/recall), not only self-reported confidence.
