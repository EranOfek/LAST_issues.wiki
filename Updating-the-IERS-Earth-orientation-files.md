This page describes `last-iers-update`, the tool that keeps the IERS Earth-orientation
files on the LAST machines up to date.

Background: [AstroPack #1396](https://github.com/EranOfek/AstroPack/issues/1396).

# Why the files must be kept current

The pipeline converts image times from UTC to TT with `celestial.time.tt_utc`, which
reads the IERS files in `/home/ocs/matlab/data/SolarSystem/Time`. If these files do not
reach at least 60 days before the current date, the conversion returns NaN, and every
attempt to write transient candidates to the database fails.

IERS publishes the slowest of these files (`EOP_C01_IAU2000_1846-now.txt`) about one
month late. So after the last update, the files remain usable for about one more month.
Before 2026-10-13, the installed files ended on 2026-07-20, so from 2026-09-18 the
conversion returned NaN. That was the main reason why no transients were written to the
database after that date.

| File | Source |
|---|---|
| `finals2000A.data.csv` | https://datacenter.iers.org/data/csv/finals2000A.data.csv |
| `finals2000A.daily.csv` | https://datacenter.iers.org/data/csv/finals2000A.daily.csv |
| `EOP_14_C04_IAU1980_one_file_1962-now.txt` | https://datacenter.iers.org/data/latestVersion/EOP_14_C04_IAU1980_one_file_1962-now.txt |
| `EOP_C01_IAU2000_1846-now.txt` | https://datacenter.iers.org/data/latestVersion/EOP_C01_IAU2000_1846-now.txt |

# What the tool does

1. Downloads the four files into a temporary folder.
2. Checks each file:
   - it is at least 10 kB and not much smaller (under 90 %) than the installed copy;
   - the CSV files have their `MJD` header line;
   - the new `EOP_C01` file reaches at least as far as the installed one.
3. Only if every download and every check succeeds:
   - copies the current set to `Time.prev`;
   - replaces the four files.

Each file is replaced in one step, so the pipeline never reads a half-written file.
On any failure nothing is changed, and the reason is logged.

# How it runs

It is distributed by _last-tool_ (LAST_tools `8f19202`, `e353070`, `a53f69b`; package
`1.0.9782.34798`) and is installed on all 20 LAST machines since 2026-10-13.

The systemd timer `last-iers-update.timer` runs it every **Monday at 14:00 UTC**,
with a random delay of up to 30 minutes per machine. At that time the pipelines are
generally not using the data. The timer runs the service `last-iers-update.service`
as user `ocs`. If a machine was off at that time, the update runs as soon as the
machine is up again.

The machines reach the internet only through the Weizmann web proxy
(`http://bcproxy.weizmann.ac.il:8080`). The service sets this proxy itself, since a
systemd service does not get the proxy settings of a login shell.

# Manual use

Check only (downloads and checks, changes nothing):

```
last-iers-update -n
```

Update now, on one machine or on all unit machines (`-u`; this also includes last11e/w and
last21e/w, where the timer is not enabled):

```
last-asroot -H last09e -c "systemctl start last-iers-update.service"
last-asroot -u -c "systemctl start last-iers-update.service"
```

Last result on a machine:

```
journalctl -u last-iers-update.service --no-pager | tail
systemctl list-timers last-iers-update.timer
```

A successful run logs, for example:

```
last-iers-update: updated /home/ocs/matlab/data/SolarSystem/Time: EOP_C01_IAU2000_1846-now.txt now ends at MJD 61295.961 (was 61295.961)
```

To go back to the previous set, copy the files from `Time.prev` into `Time`.

# Notes

- When run by hand from a login shell, the tool uses the shell's proxy settings.
  Without them, the download fails with `download failed: <url> - nothing changed`.
- When a new _last-tool_ version changes the unit files, run
  `systemctl daemon-reload` on the machines. On 2026-10-13 the package
  installation did not reload them by itself.
