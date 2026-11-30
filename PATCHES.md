# PATCHES.md — wbic16/rffmpeg: divergence from upstream

Fork of joshuaboniface/rffmpeg. Upstream work is Joshua M. Boniface's and
contributors' (GPLv3); we claim none of it. This file is the complete record
of what changed since the fork.

## Branch of record

- `exo` — created 2026-11-30 (EE 1649) from the upstream master tip f54ac84
  ("Merge pull request #99 from jleivo/master"). `master` stays a pristine
  mirror of upstream.

## Changes vs upstream

1. `fleet/rffmpeg.yml` (added) — deployment configuration for the Bickford
   Llama Ranch cluster: remote user wbic16, state at /var/lib/rffmpeg,
   log at /var/log/rffmpeg/rffmpeg.log, remote binaries /usr/bin/ffmpeg and
   /usr/bin/ffprobe (every node runs the identical Ubuntu build
   6.1.1-3ubuntu5). Deployed to /etc/rffmpeg/rffmpeg.yml on the submitter
   (aletheia-core).
2. `fleet/README.md` (added) — rollout record: host pool, the weight-1
   ruling and its evidence, shim placement, opt-in usage, verification.

No upstream code is modified. Deployment decisions that live outside the
tree, recorded here so the record is complete:

- Host weights are all 1 in the submitter's state DB. Upstream's picker
  integer-divides active processes by weight, so weight 16 (the naive
  per-core choice) makes the first host absorb 16 concurrent jobs before
  the picker moves on. Weight 1 = even dispatch on uniform hardware.
  Evidence in fleet/README.md.
- The ffmpeg/ffprobe shims live at /opt/ffshim/ on the submitter, never in
  a path containing "rffmpeg": upstream's mode test is a substring match
  on argv[0].
