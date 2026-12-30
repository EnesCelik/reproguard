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

External signals (e.g. reproducible-builds.org, OSS Rebuild attestations) are
optional inputs referenced in a signal document, not produced by this
project — see `externalSignals` in the schema.

Validation: detector output is checked against the idoft labeled dataset
(precision/recall), not only self-reported confidence.
