This page describes how LAST data are shipped from the observatory to the WIS
machines, which tools do it, with which parameters, and how to keep the total
within what the link can actually carry.

Background and the measurements behind the numbers: [#226](https://github.com/EranOfek/LAST_issues/issues/226).
Current state of the raw-move campaign, per telescope: [discussion #216](https://github.com/EranOfek/LAST_issues/discussions/216).

# What has to travel

| data | from | to | tool | when |
|---|---|---|---|---|
| pipeline products (`proc/`, `coadd`, catalogs) | every observing node | `euclid` | `last-backup` | continuously, during the night |
| raw images (`raw/`) | node archive | `marvin` | `last-moveRAW2external` (as `last-moveraw@` units) | campaign, months at a time |
| calibration frames (`calib/`) | node archive | `marvin` | `last-copyCALIB2external` | on demand, then pruned |

Products are *copied* and stamped; raw images are *moved* (`--remove-source-files`,
the local copy disappears); calibration frames are *copied* and only later pruned,
and never automatically.

# The link, and the one rule that matters

Measured 2026-09-15 and confirmed since:

* round-trip time observatory → WIS: **65–70 ms**
* intrinsic packet loss: **~0.4 %** on an idle path
* a policer on the path caps the site at **≈ 45 MB/s**; above ~35–40 MB/s loss
  climbs steeply (5–35 % has been observed) and *total* throughput drops
* congestion control: **BBR + fq** on every node (`net.ipv4.tcp_congestion_control=bbr`,
  `net.core.default_qdisc=fq`). CUBIC on a 65 ms / 0.4 % path gives ~0.2 MB/s
  per flow and was the original reason raw moves looked hopeless.

Everything else follows from one budget rule — the sum over the whole site, not
per machine:

```
raw streams x 0.35 MB/s  +  calib streams x 0.5 MB/s  +  products (<= 1.2 MB/s per observing node)  <=  ~35 MB/s
```

A second, independent constraint: **all streams of one run share one ssh
connection** (ControlMaster). Many short-lived connections trip the remote
`sshd MaxStartups` and whole nights were silently dropped before multiplexing
was introduced. Keep the parallelism of a single run below the remote
`MaxSessions`.

# Tools and the parameters in use

## `last-backup` — pipeline products to euclid

Launched once per visit, from two places: **by the pipeline itself**
(`DemonLAST` / `PipelineDemon`, `Args.Backup`): `last-backup --source <procdir> &`, and
by the **`last-products-watcher`** systemd service (active on all 20 machines), which
starts `last-backup` as soon as a visit's `.status` gets its `ready-for-transfer` line.
A daily `cron` entry (user `ocs`) sweeps whatever was left behind and removes local
visits already transferred:

```
0 6 * * * /usr/local/share/last-tool/bin/last-backup --remove
```

(last01e/w and last02e/w still carry an older `-p 10` in this line; under the
bandwidth budget `-p` is ignored, see below.)

Relevant flags (defaults are the production values):

| flag | default | meaning |
|---|---|---|
| `-b, --bwlimit KBPS` | `1200` | bandwidth budget **for the whole node** in KiB/s, shared by all concurrent instances; `0` = unlimited |
| `-M, --max-instances N` | `6` | at most N instances transfer at once on this node; the rest **wait for a slot** (`flock` on `/var/lock/last-backup-slots/slotN`) |
| `-p, --processes` | — | ignored under a budget: one rsync stream per instance |

Design points worth knowing:

* a night produces far more `last-backup` instances than slots (~190 per node
  has been seen). They queue. **The wait is unbounded on purpose** — a bounded
  wait lets the queue spill past the cap, which is exactly how the site reached
  43 MB/s at 11 % loss on 2026-09-18.
* each slot gets a **fixed** share `bwlimit / max_instances` (1200/6 = 200 KiB/s),
  not a share of what happens to be running; otherwise streams starve each other
  as instances come and go.
* one stream per instance, not chunked: splitting a visit by file count leaves a
  lone tail chunk and the instance then uses a fraction of its own budget.
* transfer state lives in `.status` inside the visit directory:
  `ready-for-transfer` → `transfered`. Never `SIGSTOP` a `last-backup` rsync.

## `last-moveRAW2external` — raw archive to marvin

```
last-moveRAW2external -n NODE -y YEAR -m MM[-MM] [-d DD[-DD]] [-p PARALLEL] [-b KBPS] [-L LOGDIR] [-r USER@HOST]
```

| flag | production value | meaning |
|---|---|---|
| `-n NODE` | 1,2 on `lastNNe`; 3,4 on `lastNNw` | camera; odd nodes on `data1`, even on `data2` |
| `-y` / `-m` / `-d` | one month per unit | the slice to move |
| `-p PARALLEL` | **2** | rsync streams, sharing one ssh connection |
| `-b KBPS` | **350** | rate limit **per stream** (so 0.7 MB/s per camera) |
| `-L LOGDIR` | `/var/lib/last-moveraw` under systemd | run log and the `.fail` list |

* one run per camera at a time, enforced by `/var/lock/last-moveRAW2external_nodeNN.lock`
* `rsync --partial --remove-source-files`: the move is self-checkpointing, so
  "resume" is simply "start it again"
* failed directories are retried (3 attempts, 30/60/120 s backoff) and listed in
  the `.fail` file

With 32–38 cameras moving at once, `2 x 350` gives ~25–27 MB/s fleet-wide. At
`2 x 500` the site reached 45 MB/s — past the policer — and loss went to 5–35 %.

## `last-moveraw@` systemd units (LAST_Ansible, `roles/last_moveraw`)

A raw move takes days and must survive reboots and link drops; started from an
ssh session it dies with the session. The role installs a wrapper
(`/usr/local/sbin/last-moveraw`) and a **template unit**, one instance per slice:

```
systemctl enable --now last-moveraw@1-2025-12.service      # camera 1, 2025/12
systemctl enable --now last-moveraw@1-2025-11-12.service   # camera 1, Nov-Dec 2025
```

* slices are declared per host in `inventory/production/host_vars/<host>.yml`
  as `last_moveraw_instances`; the list is empty by default, because enabling an
  entry starts deleting local data
* `Restart=on-failure`, `RestartSec=300`, burst 10/hour — a finished slice exits
  0 and stays enabled but idle; remove it from `host_vars` when done
* all slices of one camera are enabled at once and **queue on a gate flock**
  (`/var/lock/last-moveraw_nodeNN.gate`), so exactly one runs per camera and the
  next starts by itself. Do not use pgrep-style polling here: it races.
* state (log, `.fail` list) goes to `StateDirectory=last-moveraw`, not to `/tmp`
  under a PID-named file the next run cannot find

## `last-copyCALIB2external` — calibration frames to marvin

```
last-copyCALIB2external -n NODE [-b KBPS] [-L LOGDIR]                       # copy
last-copyCALIB2external -n NODE --prune-before YYYYMMDD [--delete]          # prune
```

* **copy mode** (`-b 500`, one stream per camera): `calib/` stays on the node,
  rsync skips what is already on marvin, so re-running brings the remote up to date
* **prune mode** never copies. It lists the top-level files dated up to the given
  day, keeping every `*_dark_*` file and every subdirectory (`calibO`, `extra`),
  and removes only those a dry-run rsync confirms are on marvin with the same
  size and mtime. Without `--delete` it only reports.
* copy runs are ordinary processes — unlike the moves they are **not** restarted
  after a reboot; check them after a node comes back

## `last-remove-statusless-proc-dirs` — visits that died mid-write

```
last-remove-statusless-proc-dirs --autonomous --min-age-days N [--dry-run] [--log FILE]
```

Removes `proc/` directories with **no `.status` file, or an empty one** — the
pipeline creates the file first and stamps it afterwards, so a zero-length
`.status` marks a visit that died in the middle and whose output is partial.
The age guard (`--min-age-days`) keeps it away from the night in progress.

# Operating recipes

**Idle nights (no observations).** Products are ~0, so the raw moves may take
the whole budget: every slice enabled, `2 x 350` per camera, ~27 MB/s, plus any
calib copies at 0.5 MB/s each. Check that the total stays ≲ 35 MB/s.

**Observing nights.** Products come first — they are the science output and they
are produced in real time. Leave the per-node product budget at 1200 KiB/s and
**trim the number of running move units** so that raw takes what is left
(~10 MB/s for the moves, ~22–24 MB/s for the products at 19 observing nodes).

**How to check, from any node:**

```bash
# per-flow congestion control, rtt, retransmits, delivery rate
ss -tin dst 10.140.39.10      # marvin
ss -tin dst 10.150.28.18      # euclid

# what this node is actually sending
awk '/enp6[79]s0:/{print $10}' /proc/net/dev    # bytes, sample twice

# what is running
systemctl list-units 'last-moveraw@*'
pgrep -af last-moveRAW2external
pgrep -fc 'last-backup --source'
```

Healthy looks like: loss **0.00–0.03 %**, rtt 64–70 ms, every stream at the
`--bwlimit` it was given. Loss above ~1 % means the site is over the policer —
reduce streams or `-b`, do not add more.

# Traps that cost us time

* **A bounded wait for a transfer slot is not a cap.** The queue simply walks
  past it. Wait indefinitely.
* **Chunking by file count starves a stream.** Under a budget, one stream per
  instance.
* **`systemctl enable --now` does not return** for a unit already in auto-restart;
  use `--no-block` and `systemctl reset-failed`.
* **Jobs started with `setsid nohup ... &` ignore SIGINT.** Use SIGTERM.
* **Packaging drift.** The `last-tool` deb installs `/usr/local/bin/<tool>` as a
  *symlink* into `/usr/local/share/last-tool/bin/`. A hand-copied regular file in
  `/usr/local/bin` shadows the packaged script and cron (which uses the `share`
  path) then runs a different version than your shell does. Before debugging any
  tool's logic: `readlink -f /usr/local/bin/<tool>`. `last-tool check` /
  `last-tool enforce` verify every script in `share/bin` and repair the links.
* **One 39-byte text file at a destination directory path** on the remote blocks
  every transfer into it, forever, with an unhelpful rsync error.
