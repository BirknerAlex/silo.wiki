# Silo

Self-hosted package registry for **RPM**, **Alpine APK**, **npm**, and **pacman** (Arch Linux). Publish over gRPC; `dnf`, `apk`, `npm` and `pacman` consume the results as real repositories over plain HTTP. Packages live in S3-compatible object storage, everything else lives in Postgres.

## Pages

- [[Introduction]] — what silo is, why it exists, and how it's built
- [[Setup]] — running silo with Docker Compose or Helm
- [[Usage]] — tokens, repo modes, and links to the per-format client guides
  - [[Usage-RPM]]
  - [[Usage-APK]]
  - [[Usage-npm]]
  - [[Usage-Pacman]]
- [[Maintenance]] — background jobs and retention-based package pruning
- [[Contributing]] — building and running silo locally, the dev container, and the checks CI runs
