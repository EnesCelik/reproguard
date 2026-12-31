ReproGuard
==========

ReproGuard is an open, machine-readable trust-signal service for open
source projects. It focuses on a gap that existing supply-chain tooling
does not cover: test suite reliability.

Build-reproducibility verification (e.g. reproducible-builds.org
<https://reproducible-builds.org/>, Google OSS Rebuild
<https://github.com/google/oss-rebuild>, Reproducible Central
<https://github.com/jvm-repo-rebuild/reproducible-central>) already
checks whether a published artifact matches its claimed source.
ReproGuard is a complementary layer: it detects and reports flaky tests
-- tests that pass or fail non-deterministically -- which silently erode
a project's ability to catch real regressions.

Status: early-stage, pre-code. This repository currently holds the
project's scope, architecture sketch and signal schema, not a working
implementation.

Problem
-------

A flaky test looks the same as a reliable one until it fails for no
reason. Once a team stops trusting a test's failures, it stops acting on
them -- real regressions get merged. There is no standard, public,
cross-project signal that says "this test (or this project's suite) is
flaky, and here is the evidence."

Approach (phase 1 scope)
------------------------

ReproGuard addresses two problems across four build-tool ecosystems --
Maven, Gradle (Java/JVM), pip (Python/PyPI) and npm (JavaScript) -- but
not symmetrically, to avoid duplicating work that existing tools already
do well:

1. Flaky-test detection -- produced by ReproGuard itself, for all four
   tools/ecosystems. Method: rerun-based detection (run a project's test
   suite N times under controlled conditions, measure pass/fail variance
   per test) plus the category heuristics documented in the flaky-test
   literature (order-dependency, async/timing waits, concurrency).
   Validation: precision/recall against the idoft / International
   Dataset of Open Source Flaky Tests
   <https://github.com/TestingResearchIllinois/idoft> ground truth,
   which is Java-heavy -- so Java/Maven-Gradle is the first ecosystem
   brought to validated quality, with pip and npm following.

2. Build-reproducibility signal -- for npm and pip, ReproGuard does not
   re-verify reproducibility itself; it ingests and republishes the
   existing signal from Google OSS Rebuild (see below). For Maven/Gradle
   (Java), a dedicated effort already exists too: Reproducible Central
   rebuilds and verifies Maven Central releases at real scale (3,785
   releases across 659 projects at last published count), but coverage
   is opt-in -- a project only appears once someone has written and
   submitted a .buildspec recipe for it. ReproGuard consumes
   Reproducible Central's result wherever a pilot repository already
   has one, and runs its own rebuild-and-diff logic only for
   repositories that don't yet -- ideally contributing the recipe
   upstream afterward rather than permanently duplicating coverage.

Output:
  - A public, machine-readable trust signal per project/test (see
    schema/trust-signal.schema.json), queryable via a small, read-only
    API and usable from CI.
  - A public web dashboard for maintainers: build-hash comparisons,
    per-test pass/fail rates, and interrupted-run status, plus an
    opt-in form for maintainers to submit their repository to the
    pilot.

Relationship to existing projects
----------------------------------

- reproducible-builds.org -- verifies build determinism across many
  distributions (Debian, Arch, coreboot, F-Droid, NixOS, and others), at
  the distribution/package level. ReproGuard does not duplicate this;
  it can ingest reproducibility signals as additional context for a
  project's overall trust profile.

- Google OSS Rebuild -- verifies published-artifact provenance for npm,
  PyPI and crates.io at scale, with SLSA attestation. ReproGuard treats
  this as the authoritative reproducibility signal for npm and pip, and
  does not attempt to reproduce that work.

- Reproducible Central -- the Java/JVM effort within
  reproducible-builds.org; rebuilds and verifies Maven Central releases
  at scale (3,785 releases / 659 projects at last published count),
  though only for projects with a submitted .buildspec recipe.
  ReproGuard treats its result as authoritative wherever one already
  exists, and only runs its own Maven/Gradle rebuild-and-diff logic for
  repositories that don't -- contributing recipes upstream where
  practical rather than duplicating coverage.

- idoft / iDFlakies / FlakeFlagger -- academic flaky-test datasets and
  research. ReproGuard treats these as validation ground truth, not as
  something it replaces.

Who this is for
----------------

Primary user: open source maintainers, who can see which of their own
tests are unreliable and why. Secondary consumers: package registries,
distro maintainers and CI platforms that want an aggregate reliability
signal.

AI use
------

AI tools are used only to check dependencies and third-party code for
known security vulnerabilities, not to write this document, the project
code, or the funding proposal.

License
-------

Copyright 2026 VersHub.

Licensed under the Apache License, Version 2.0 -- see LICENSE.

Status / contact
-----------------

Pre-code, scope and schema stage.

Applicant organisation: VersHub.

Team:
- Ahmet Enes Celik - Flaky Classifier, Diffing, Schema & CI Examples.
  GitHub: github.com/EnesCelik
- Mete Arslan - Dashboard, API & Opt-in Form. metearslan.work
- Mustafa Kirilmaz - Sandbox, Runner, Storage & Attestation Ingestion.
  linkedin.com/in/mustafa-k-4b6b687a
- Aysenur Celik - CEO & Coordination, Outreach & Budget.
