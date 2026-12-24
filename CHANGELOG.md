# Changelog

## [Unreleased]

- Post AirspeedVelocity benchmark results as a comment on pull requests from forks too.

## [0.1.7]

- [#59](https://github.com/KristianHolme/MultiProgressManagers.jl/pull/59) Add headless CLI query commands: `mpm list|show|tasks <folder> …` with human tables and `--json` (JSON.jl), exit codes `0/1/2`, and shared `.db` discovery with the dashboard. Bare `mpm <folder>` still opens Tachikoma.

## [0.1.6]

- [#57](https://github.com/KristianHolme/MultiProgressManagers.jl/pull/57) Dashboard: coerce non-numeric SQLite TEXT in task integer/float columns instead of crashing with `MethodError` in `_snapshot_int` when selecting a run.
- Fix individual task progress bars freezing at 0% or 1%: the poller no longer treats an untouched `0/0` worker slot as an explicit reset (that wiped `total_steps` or killed the listener), opening an existing database skips schema/`PRAGMA` write-locks, and the dashboard keeps the last task snapshot across transient SQLite busy/locked reads.

## [0.1.5]

- [#54](https://github.com/KristianHolme/MultiProgressManagers.jl/pull/54) Dashboard: catch per-database SQLite I/O and read errors during poll so one bad `.db` file does not crash the TUI; show failed DB count in the status bar and list unreadable files on the Runs tab.
- Fix AirspeedVelocity remote benchmarks: load worker step code into `Main.BenchSteps` with `@everywhere` so `remotecall` no longer looks up `AirspeedVelocityRunner` on Distributed workers.

## [0.1.4]

- Clamp Details-tab task-list scroll at the last visible row so extra down-arrow presses at the bottom do not require matching up-arrow presses.

## [0.1.3]

- Document coalesced local/remote `ProgressTask` updates in the README after the recent performance work, and fix the same-process Quick Start example.

- [#44](https://github.com/KristianHolme/MultiProgressManagers.jl/pull/44) Speed up worker progress reporting: coalesce queued task updates on the master, write local tasks directly to the listener sink, run the listener on the interactive threadpool, serialize SQLite access on each handle, and skip the extra per-update `SELECT` on the write path.

- Keep local `update!` off the shared channel: in-process tasks write a per-task overwrite-latest slot, the poller copies dirty slots and flushes SQLite, and remote workers still pump `RemoteChannel` messages into the same slots.

- Keep remote `update!` off the per-step `RemoteChannel` path: Distributed workers write a process-local overwrite-latest slot and send at most one coalesced message every 10 ms (and always on `finish!` / `fail!`).

- Add AirspeedVelocity.jl benchmarks in `benchmark/` for local `Threads.@spawn` callers with a 3 ms busy-spin (`mpm` vs no-manager baseline), a single ultrafast local caller with no spin, an ultrafast Distributed `:remote` worker, and a matching remote busy-spin suite (`addprocs` workers, 1 and 4 callers).

- Post AirspeedVelocity benchmark results as a pull request comment (`pull-requests: write`) instead of only the Actions job summary.

- [#43](https://github.com/KristianHolme/MultiProgressManagers.jl/pull/43) Speed up the Tachikoma dashboard poll loop: stop issuing unused per-experiment speed/sparkline/ETA queries, skip the extra running-experiments query, read task snapshots without allocating DataFrames, cache the local timezone, and render at 30 fps.

## [0.1.1]

- [#15](https://github.com/KristianHolme/MultiProgressManagers.jl/pull/15) Require Tachikoma 2 in compat
- [#17](https://github.com/KristianHolme/MultiProgressManagers.jl/pull/17) Rename `create_dril_callback` to `create_drill_callback`
- [#18](https://github.com/KristianHolme/MultiProgressManagers.jl/pull/18) Do not error when the log directory is empty
- [#23](https://github.com/KristianHolme/MultiProgressManagers.jl/pull/23) Export `create_drill_callback` from the base package
- [#27](https://github.com/KristianHolme/MultiProgressManagers.jl/pull/27) CI: remove deprecated TagBot `workflow_dispatch` lookback input
- [#28](https://github.com/KristianHolme/MultiProgressManagers.jl/pull/28) Display dashboard timestamps in local timezone (TimeZones.jl)
- [#29](https://github.com/KristianHolme/MultiProgressManagers.jl/pull/29) Smarter experiment ETA from per-task progress
- [#30](https://github.com/KristianHolme/MultiProgressManagers.jl/pull/30) Folder-only dashboard and CLI; remove single-file mode
- [#35](https://github.com/KristianHolme/MultiProgressManagers.jl/pull/35) Fix Started column time on Runs tab (DateFormat `mm` vs `MM`)
- [#36](https://github.com/KristianHolme/MultiProgressManagers.jl/pull/36) Fix experiment duration (UTC vs local clock)
- [#37](https://github.com/KristianHolme/MultiProgressManagers.jl/pull/37) Simplify status line (drop redundant `Folder:` prefix)
- [#41](https://github.com/KristianHolme/MultiProgressManagers.jl/pull/41) Dynamic column widths and aligned headers on Runs tab

## [0.1.0]

- Rewrite to use Tachikoma.jl
