# Reprocessing status table (`reproc_visit`)

A database table keeps the state of the reprocessing of all LAST raw images, one row per visit. It is filled automatically from the raw file lists and the pipeline logs, so nothing in the pipeline had to change and no raw files have to be moved. The table is the source of the "Rejected by quality checks" numbers in the progress comment of [#243](https://github.com/EranOfek/LAST_issues/discussions/243); it was introduced in [AstroPack #943](https://github.com/EranOfek/AstroPack/issues/943#issuecomment-6909347538).

**Where:** PostgreSQL on euclid (`euclid.weizmann.ac.il`, port 5432), database `lastdb`, table `reproc_visit`. A read-only user `last` is available for queries (credentials on request). The server accepts connections only from listed machines; if yours is not listed yet, tell me and I will add it.

**What a row is:** one visit, built from the raw frames in the same way PipelineDemon builds visits: for each camera and night, the frames are put in time order, split wherever the frame counter does not rise by 1, and cut into visits of at most 20 frames. Runs (or leftover pieces) of fewer than 10 frames are never processed by the pipeline; they get the state `too_short`. All raw frames are included: the euclid and marvin archives and the raw, new, failed and failedv0 folders on the LAST computers.

**Columns:**

| Column | Meaning |
|---|---|
| `camera` | e.g. `LAST.01.05.01` |
| `node`, `cam_num` | mount and camera numbers |
| `night_yyyy`, `night_mm`, `night_dd` | night of the visit (the date of the night folder) |
| `start_jd` | time of the first frame (JD) |
| `first_raw` | file name of the first raw frame |
| `n_raw` | number of frames in the visit |
| `raw_dir` | folder of the first raw frame: `host:path` on a LAST computer or marvin, or a path on euclid |
| `field` | field name from the file name |
| `assigned_to` | computer that processes or processed the visit (a LAST computer, archimedes, WRX80, euler, newton, camilla, gauss); empty = not scheduled yet |
| `state` | `waiting`, `running`, `done`, `rejected`, `crashed` or `too_short` (see below) |
| `reason` | for `rejected`: the first failed quality check of each frame; for `crashed`: the error message |
| `release` | pipeline release of the outcome (`lv1.2.0` ... `lv1.2.3`); see the note below |
| `products_dir` | product folder of the visit, `host:YYYY/MM/DD/proc/HHMMSSv1` |
| `on_euclid` | true when the products have arrived on euclid |
| `n_tries` | number of processing attempts seen in the pipeline logs since 2026-10-22 |
| `updated` | time of the last change of this row |

The key is (`camera`, `first_raw`). There are indexes on `state`, on (`assigned_to`, `state`) and on the night.

**States:**
- `waiting` – not processed yet
- `running` – handed to a computer and not finished (frames sit in `new/`, or a reprocessing computer is working on that night)
- `done` – processed; `on_euclid` tells whether the products are already on euclid
- `rejected` – the quality checks of the first pipeline stage rejected all frames, so there are no products
- `crashed` – the pipeline stopped with an error
- `too_short` – fewer than 10 frames, never processed

A visit that was tried more than once keeps one row; `state` and `reason` follow the latest attempt. The table does not keep a history of earlier attempts.

**Note on `release`:** it is filled only for outcomes from 2026-10-22 on, when lv1.2 was deployed, and it is worked out from the time of the outcome and the deployment time on each computer. An empty `release` on a done/rejected/crashed row means an older release (lv1.0/lv1.1). So "rejected by lv1.2" is `state = 'rejected' AND release LIKE 'lv1.2%'`.

**How it is kept up to date:** a job on WRX80 (`~sasha/lastproc/visitdb/collect.sh`) runs every 2 hours. It lists the raw frames on the LAST computers (every run) and in the euclid and marvin archives (once a day), reads the product folders and the pipeline logs of all processing computers, and writes only the rows that changed. If a computer does not answer, its previous file list is kept, so a network problem cannot remove rows.

**Current content (2026-11-16):** 980,700 visits, 40 cameras, 2022 to 2026:

| State | Visits |
|---|---:|
| waiting | 745,972 |
| running | 1,407 |
| done | 198,609 |
| rejected | 1,880 |
| crashed | 60 |
| too_short | 32,772 |

Most of the `too_short` visits of 2024 (about 18,000, mostly on 01.10.01 and 01.08.01) come from frames missing in the euclid raw archive (frame counters 001, 003, 005, ...); the pipeline could not process those either.

**Reading it from MATLAB** (AstroPack `db.DbQuery`):
```matlab
Q = db.DbQuery([], 'Host','euclid.weizmann.ac.il', 'DatabaseName','lastdb', ...
               'UserName','last', 'Password',Password);
% visits of one camera rejected by lv1.2
T = Q.select('*', 'TableName','reproc_visit', ...
             'Where',"camera='LAST.01.02.03' AND state='rejected' AND release LIKE 'lv1.2%'", ...
             'Order','start_jd', 'OutType','table');
% visits per state for one night
T = Q.select('state, count(*) AS n', 'TableName','reproc_visit', ...
             'Where','night_yyyy=2026 AND night_mm=11 AND night_dd=15 GROUP BY state', ...
             'OutType','table');
```
(`select` puts `GROUP BY` at the end of the `Where` text.) The `Host` has to be given explicitly, because the default `lastdb` entry in the configuration points to another server.
