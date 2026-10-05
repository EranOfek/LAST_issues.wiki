This page describes `last-remove-unreducible-raw`, the tool that removes science raw
images which can never be reduced from the cameras' `new/` directories.

Background and the first fleet-wide cleanup: [#236](https://github.com/EranOfek/LAST_issues/issues/236).

# Why images get stuck in `new/`

The pipeline (v0 and v1 alike) builds a visit only from a run of **at least 10
consecutive image counters**, with the images ordered by the timestamp in their
names (`tools.find.groupCounter`, `MinInGroup = 10`). A shorter run — a visit that
stopped after one or a few exposures, or the tail of a sequence after missing
images — is never processed, and nothing ever removes it, so it stays in `new/`
for ever.

On 2026-10-04 these images were 81 % of everything in `new/`: about 36,000 images,
4.4 TB on 40 cameras, two thirds of them single images. They grow by roughly
240 images (25 GB) a day.

# What the tool deletes, and what it never touches

An image `new/*_sci_raw_*.fits` is deleted only if **all** of these hold:

1. its counter run in `new/` is shorter than 10;
2. its run is still shorter than 10 when the images in the camera's other
   non-dated directories (`failedv0/`, `failed/`, `parked.*/`, `retry*/`, `new1/`, …)
   are counted too — so a fragment whose other part is waiting to be released
   into `new/` is kept;
3. its **ctime** is older than `--min-age-days` (default 7). Moving a file into
   `new/` updates its ctime but keeps its mtime, so images released from another
   directory recently count as young, however old they are;
4. no process is working on a non-dated directory of that camera (a release or
   a retry run); the camera is then skipped as BUSY.

It never touches dark, flat, focus or `test_raw` images, `.fits.fz` files, names that
do not parse, symlinks, or the dated `YYYY/MM/DD/` archive. Just before each file is
removed its inode, size, mtime, ctime and real path are checked again; a file that
changed in between is kept and counted as *Refused*.

Only the host's own disks are scanned (`/<hostname>/data[0-9]/archive/LAST.NN.NN.NN/new`),
never the partner machine's autofs mounts.

# Usage

The tool is distributed by _last-tool_ (LAST_tools `c86291c`), installed on all 20 LAST
machines since 2026-10-05 (package `1.0.9774.12162`). It is **not** run from cron: cleaning is manual for
now, to be revisited after the new pipeline has run for 1–2 months.

Preview on every machine (deletes nothing):

```
last-asocs --cmd "last-remove-unreducible-raw --autonomous --dry-run"
```

Delete on one machine:

```
last-remove-unreducible-raw --autonomous
```

Two-step run, deleting exactly what was reviewed (an image that changed since the
preview, or is no longer a candidate, is left alone and counted under Notes):

```
last-remove-unreducible-raw --autonomous --dry-run --list /tmp/unreducible.tsv
less /tmp/unreducible.tsv
last-remove-unreducible-raw --autonomous --only-listed /tmp/unreducible.tsv
```

Other options: `--interactive` (asks once per camera), `--camera LAST.NN.NN.NN`
(repeatable), `--min-age-days N` (0 turns the age guard off), `--busy-pattern ERE`
(a command line matching it marks every camera busy; default `v1t_release`),
`--log FILE` (default `./remove_unreducible_raw.log`, one line per file).
`last-remove-unreducible-raw --help` has the details.

The table printed per camera:

| column | meaning |
|---|---|
| Scanned | `*_sci_raw_*.fits` entries in `new/` |
| Unparsed | not a regular file, or a name that does not parse — never deleted |
| Visit | in a run of 10 or more in `new/` — the pipeline will reduce it |
| Guarded | the run reaches 10 with the images in the other directories |
| Young | ctime inside the age guard |
| Cand | candidates (0 when the camera is BUSY) |
| Deleted | removed (*would delete* with `--dry-run`) |
| Refused | changed between the listing and the deletion — kept |
