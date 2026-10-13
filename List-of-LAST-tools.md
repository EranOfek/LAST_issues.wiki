This page lists the command-line tools available on the LAST machines, with a short
description of each and a link to the full documentation where there is one.

All of them are distributed by the _last-tool_ Debian package (source:
[LAST_tools](https://github.com/blumzi/LAST_tools)) and are in everybody's `PATH`
(`/usr/local/bin/last-*`). Every tool prints its own help with `-h` or `--help`.
Tools that delete data have a dry-run option; use it first.

# Data management

Moving, copying, compressing and removing images and pipeline products on the
LAST machines. State as of 2026-10-05 (_last-tool_ `1.0.9774.19624` on all 20 machines).

| Tool | What it does | How it runs | Removes data | Details |
|---|---|---|---|---|
| `last-backup` | Copies pipeline products (`proc/` visits, without the individual `Image`/`Mask`/`PSF` files and `raw/`) to euclid and stamps the visit's `.status` as `transfered`. With `--remove`, deletes local visits that are already transferred and older than 36 h. | Per visit, by the pipeline and by `last-products-watcher`; daily cron sweep `last-backup --remove` at 06:00 | yes, with `--remove` | [Transferring data to WIS](Transferring-data-to-WIS-(bandwidth-budget-and-tools)#last-backup--pipeline-products-to-euclid), [LAST_tools wiki](https://github.com/blumzi/LAST_tools/wiki/tools#last-backup) |
| `last-products-watcher` | Watches the data disks and starts `last-backup` as soon as a visit's `.status` says `ready-for-transfer`. | systemd service, always on | no | [LAST_tools wiki](https://github.com/blumzi/LAST_tools/wiki/services) |
| `last-products-catchup` | Starts `last-backup` for every visit that is `ready-for-transfer` but was never transferred (e.g. after a link outage). | Manual, not scheduled | no | `--help` |
| `last-products-reconcile` | For visits still marked "not transferred", checks whether their files are in fact already on euclid (same names and sizes) and, with `--go`, writes the missing `transfered` stamp instead of sending them again. Never transfers, never deletes. | Manual | no | `--help`, [#230](https://github.com/EranOfek/LAST_issues/issues/230) |
| `last-moveRAW2external` | Moves `raw/` directories of one camera, for a given year/month(s)/day(s), to marvin (rate-limited rsync, local copy removed after transfer). | Manual, or as `last-moveraw@` systemd units (LAST_Ansible) | yes, after a successful transfer | [Transferring data to WIS](Transferring-data-to-WIS-(bandwidth-budget-and-tools)#last-moveraw2external--raw-archive-to-marvin) |
| `last-copyCALIB2external` | Copies a camera's `calib/` directory to marvin. In a separate prune mode, removes old non-dark calibration files that are confirmed to be on marvin. | Manual | yes, only in prune mode with `--delete` | [Transferring data to WIS](Transferring-data-to-WIS-(bandwidth-budget-and-tools)#last-copycalib2external--calibration-frames-to-marvin) |
| `last-compress-raw-images` | Compresses the `raw/*.fits` images with `fpack` (replaces each file with `.fits.fz`). | Daily cron at 10:00 | replaces originals by compressed copies | `--help` |
| `last-prune-individual-images` | Deletes the individual proc images (`_sci_proc_Image_`, `_Mask_`, `_PSF_`) and the focus raw images older than 36 h. | Daily cron at 12:30 | yes | `--help` (`-n` = count only) |
| `last-remove-statusless-proc-dirs` | Deletes `proc/` visit directories without a `.status` file, or with an empty one (pipeline died mid-write, partial output). Visits younger than 7 days are never touched. | Manual | yes | [Transferring data to WIS](Transferring-data-to-WIS-(bandwidth-budget-and-tools)#last-remove-statusless-proc-dirs--visits-that-died-mid-write) |
| `last-remove-unreducible-raw` | Deletes science raw images in `new/` that can never be reduced (their run of consecutive counters is shorter than 10), with guards for images waiting in other directories, recent moves and running jobs. | Manual | yes | [Removing unreducible raw images from new](Removing-unreducible-raw-images-from-new), [#236](https://github.com/EranOfek/LAST_issues/issues/236) |
| `last-requeue-failed` | Moves files from a camera's `failed/` back into `new/` (newer than a given time), so the pipeline processes them again. | Manual | no (moves only) | [LAST_tools wiki](https://github.com/blumzi/LAST_tools/wiki/tools#last-requeue-failed) |

# System data

Keeping data files that the pipeline needs up to date.

| Tool | What it does | How it runs | Removes data | Details |
|---|---|---|---|---|
| `last-iers-update` | Downloads the IERS Earth-orientation files used for the UTC to TT conversion and replaces the installed ones, only if all downloads pass the checks. The previous set is kept in `Time.prev`. | systemd timer, Mondays at ~14:00 UTC (_last-tool_ `1.0.9782.34798`, since 2026-10-13) | no (previous set kept) | [Updating the IERS Earth orientation files](Updating-the-IERS-Earth-orientation-files), [AstroPack #1396](https://github.com/EranOfek/AstroPack/issues/1396) |

The data management tools work only on the disks of the machine they run on. To run one on every
machine use `last-asocs` (or `last-asroot`), e.g.:

```
last-asocs --cmd "last-remove-unreducible-raw --autonomous --dry-run"
```
