# CI course verification

Main retains the runnable final project and a default-branch compile-comment receiver.
Each codex/lesson-NN branch is an independent snapshot of one chapter. Snapshot PRs preserve actual workflow runs; they are not a merged learning history.
Chapters 01, 18 and 19 read configuration and do not need a synthetic Python script or remote PR. Chapter 20 includes a documentation-only gate experiment.
The comment receiver uses the default branch version: inspect resolves PR identity and head, reply acknowledges reception without claiming build success.
The chapter 17 validation marker is a non-document input used to exercise the unchanged complete pipeline against the final baseline.
