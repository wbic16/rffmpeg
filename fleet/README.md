# Fleet deployment — Bickford Llama Ranch

rffmpeg rollout ordered by Will Bickford, 2026-11-30: "roll that out to the
cluster, make sure all ffmpeg workloads are dispatched evenly."
Rolled out 2026-11-30 (EE 1649–1655).

## Shape

- Submitter: aletheia-core (the hub). It originates the ffmpeg bursts (CW
  render pipeline) and submits through rffmpeg; it sits last in the host
  order and is the local fallback.
- Workers: every reachable ranch node. All run the identical ffmpeg build
  (Ubuntu 6.1.1-3ubuntu5) on 16 cores. No worker daemon: workers only run
  the ffmpeg they are handed over SSH.
- Media paths must exist at the same path on submitter and worker, and
  must be ABSOLUTE — rffmpeg does not carry the submitter's working
  directory. The fleet NFS tree (/mnt/mirrorborn/...) is mounted
  identically everywhere and satisfies this. Hub-local paths (~/cw-*) do
  NOT dispatch until staged under /mnt/mirrorborn/shared — that cutover is
  the CW pipeline owner's.

## Weights — why every host is weight 1

Upstream's picker computes `weighted = active_processes // weight` and
takes the first host with the strictly lowest weighted count. With weight
16, a host absorbs 16 concurrent jobs before its weighted count moves —
the first host in order stacks everything. Verified live: at weight 16,
three concurrent jobs all landed on the first host.

At weight 1 everywhere, the weighted count is the raw count and dispatch
spreads one-per-host in order — even dispatch on uniform hardware. The
hub is last in insertion order, so it is picked only when its raw count
is strictly the lowest: it claims last, and still serves as fallback.

Known upstream race: jobs launched in the same millisecond can still
stack (all instances read the state DB before any process row lands).
Verified live. Real bursts arrive seconds apart and spread correctly
(verified: 2-second stagger → three jobs, three different workers). A
true atomic claim belongs to the future map/reduce queue, not this tool.

## Host pool (registered on the submitter, all weight 1)

ashfall-haven 100.102.119.123 · best-willow 100.107.167.84 ·
elven-path 100.120.211.72 · halycon-vector 100.127.194.115 ·
jacked-kite 100.82.52.27 · kaleidoscope-one 100.90.192.78 ·
lighthouse-omen 100.112.181.52 · logos-prime 100.107.204.62 ·
moon-beam 100.115.80.55 · ni-knight 100.93.140.59 ·
orchid-flow 100.65.205.17 · plain-view 100.71.109.124 ·
quacked-hill 100.109.77.116 · scroll-central 100.69.30.79 ·
uncanny-valley 100.103.106.5 · west-lincoln 100.80.198.30 ·
yeet-max 100.98.16.99 · trust-fall.local (via the hub's LAN) ·
aletheia-core 100.88.154.1 (last; coordinator + fallback)

Pending: rock-mountain, delta-wood, great-white, aurora-continuum,
victory-galleon (unreachable — add when they return); free-fall (powered
down).

## Opt-in

The shims live at /opt/ffshim/ffmpeg and /opt/ffshim/ffprobe on the hub
(symlinks to /usr/local/bin/rffmpeg). They do NOT shadow the system
ffmpeg. The shim path must not contain the string "rffmpeg" anywhere:
upstream decides control-vs-wrapper mode by testing whether argv[0]
contains "rffmpeg", so a shim under /opt/rffmpeg/... would run the
control CLI instead of dispatching. (/opt/ffshim is safe.)

A job dispatches by putting the shim first in PATH:

    PATH=/opt/ffshim:$PATH ffmpeg -i /abs/path/in.mp4 /abs/path/out.mp4

or by calling /opt/ffshim/ffmpeg directly. Always absolute paths.

## Verification (EE 1655, evidence in the submitter log
/var/log/rffmpeg/rffmpeg.log)

- Single transcode of a shared-NFS clip through the shim executed on
  ashfall-haven; output sha256 bb33dd9147e5… — bit-identical to the same
  encode run locally on the hub.
- Three jobs at a 2-second stagger landed on three different workers
  (ashfall-haven, best-willow, elven-path).
- Three jobs in the same millisecond stacked on one host (the upstream
  race above) — recorded, not smoothed over.
