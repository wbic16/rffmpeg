# Fleet deployment — Bickford Llama Ranch

rffmpeg rollout ordered by Will Bickford, 2026-11-30: "roll that out to the
cluster, make sure all ffmpeg workloads are dispatched evenly."

## Shape

- Submitter: aletheia-core (the hub). It originates the ffmpeg bursts (CW
  render pipeline) and submits through rffmpeg; it is weighted last and is
  the local fallback.
- Workers: every reachable ranch node. All run the identical ffmpeg build
  (Ubuntu 6.1.1-3ubuntu5) on 16 cores, so all workers carry equal weight
  (16, one per core); rffmpeg's busy-marking plus equal weights on equal
  hardware is what makes dispatch even.
- No worker daemon: workers only run the ffmpeg they are handed over SSH.
- Media paths must exist at the same path on submitter and worker. The
  fleet NFS tree (/mnt/mirrorborn/...) is mounted identically everywhere
  and satisfies this. Hub-local paths (~/cw-*) do NOT dispatch until staged
  under /mnt/mirrorborn/shared — that cutover is the CW pipeline owner's.

## Host pool (registered on the submitter, EE 1649)

Workers, weight 16 each, registered by tailnet IP:
ashfall-haven 100.102.119.123 · best-willow 100.107.167.84 ·
elven-path 100.120.211.72 · halycon-vector 100.127.194.115 ·
jacked-kite 100.82.52.27 · kaleidoscope-one 100.90.192.78 ·
lighthouse-omen 100.112.181.52 · logos-prime 100.107.204.62 ·
moon-beam 100.115.80.55 · ni-knight 100.93.140.59 ·
orchid-flow 100.65.205.17 · plain-view 100.71.109.124 ·
quacked-hill 100.109.77.116 · scroll-central 100.69.30.79 ·
uncanny-valley 100.103.106.5 · west-lincoln 100.80.198.30 ·
yeet-max 100.98.16.99

Hub: aletheia-core, weight 1 (coordinator; claims last; localhost fallback).

Pending: trust-fall (ffmpeg install, then add at weight 16);
rock-mountain, delta-wood, great-white, aurora-continuum, victory-galleon
(unreachable — add when they return); free-fall (powered down).

## Opt-in

The shims live at /opt/rffmpeg/shim/ffmpeg and /opt/rffmpeg/shim/ffprobe on
the hub (symlinks to /usr/local/bin/rffmpeg). They do NOT shadow the system
ffmpeg. A job dispatches by putting the shim first in PATH:

    PATH=/opt/rffmpeg/shim:$PATH ffmpeg -i in.mp4 out.mp4

or by calling /opt/rffmpeg/shim/ffmpeg directly.

## Verification

Recorded in the rollout RESULTS (workspace rffmpeg-rollout/RESULTS.md):
one real transcode of a shared-NFS clip through the shim, confirmed
worker-side; output sha256 compared with a local encode; three-job fan-out
landing on three different workers.
