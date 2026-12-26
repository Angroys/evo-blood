# evo-blood: an evo alternative in Blood for automated git repository experiments

evo-blood is a standalone port of the local engine of [evo](https://github.com/evo-hq/evo) written in [Blood](https://github.com/anomalyco/blood) for running automated experiments in a git repository without Python or model calls. Each experiment gets its own branch and git worktree, runs your proposal command and benchmark, and keeps changes only when the score holds or improves and all gates pass. This first version is not a full copy of evo yet and is not made or endorsed by the evo authors. Blood is pre-alpha (made with 0.0.23), and so is this tool.

> **Not a full copy yet.** This first version does part of what evo does. The goal is an exact copy, and the missing parts
> are listed below.

Part of [Mac on Blood](https://github.com/Angroys/mac-on-blood), a collection of open source tools and Python libraries rebuilt in Blood.

## Build

    blood build --release evo.main -o evo-blood

It needs git and `/bin/sh`. Tests: `blood test`, and the end-to-end checks:

    blood build --release evo.e2e.main -o e2e-tests && ./e2e-tests ./evo-blood

## Use

    evo-blood init --target train.py --benchmark 'python3 bench.py {target}' --metric max --gate 'cd {worktree} && make test'
    evo-blood new --parent root -m baseline
    evo-blood run exp_0000
    evo-blood new --parent exp_0000 -m 'larger batches'     # prints the worktree; edit the files there
    evo-blood run exp_0001                                  # COMMITTED, EVALUATED or FAILED
    evo-blood status
    evo-blood tree
    evo-blood failures

The benchmark runs in the repository's top folder. `{target}` and `{worktree}` stand for the experiment's paths. It
writes `{"score": 1.5}` to `$EVO_RESULT_PATH`, or prints only that. A result may have a `tasks` object with a score per
task; files named `$EVO_TRACES_DIR/task_NAME.json` are kept with the attempt.

Kept changes are commits on `evo/RUN/ID` branches; your own branch is never touched. Everything else is in `.evo`,
which git shows as untracked unless you ignore it. `evo-blood --help` lists all commands.

### The loop

    evo-blood loop --propose 'sh propose.sh' --rounds 20 --patience 5

Each round makes an experiment from the best kept result, runs your command in its worktree, measures the change, and
keeps or discards it. The first line your command prints describes the change. It finds these variables:
`EVO_WORKTREE`, `EVO_TARGET`, `EVO_EXPERIMENT_ID`, `EVO_PARENT_ID`, `EVO_PARENT_SCORE`, `EVO_METRIC`, `EVO_ROUND`, and
`EVO_FAILURES`, a file that lists what was tried and why it failed. `--top N` takes turns building on the N best.

The commands you give run with your rights, without a sandbox.

## Missing

The dashboard, agent hosts, skills and dispatch, telemetry, pool and remote and gitdir backends, `evo env` and runtime
hooks, the random and per-task frontier strategies, `scratchpad`, `report`, `--from-artifact`, `workspace`, and the
file commands (`read`, `write`, `edit`, `glob`, `grep`, `bash`). A workspace that uses another backend, runtime hooks
or stored variables is refused, not run differently.

## Different from evo 0.8.0

The files in `.evo` have the same format and locks, so both can work on one workspace.

- `loop` and `failures` are new.
- A timeout, Ctrl-C or `abort` ends everything the benchmark started, not only its shell, and is recorded.
- Scores must be finite numbers.
- `diff.patch` includes new files; `done` commits the change it keeps, so `gc` can't lose it.
- `restore` refuses an experiment whose change was never committed.
- `frontier` uses `argmax` by default. git's own messages are not shown. Some error texts differ.

## Measured

Median time and highest peak memory of 3 runs on a busy Apple silicon Mac, so approximate. Memory is that of the
largest process, git included.

| | evo 0.8.0 | evo-blood |
|---|---|---|
| `--version` | 0.06 s, 35 MB | under 0.01 s, 2 MB |
| `status`, 10 experiments | 0.11 s, 41 MB | under 0.01 s, 3 MB |
| `status`, 500 experiments | 0.13 s, 44 MB | under 0.01 s, 5 MB |
| `status`, 5000 experiments (6.5 MB of state) | 0.17 s, 68 MB | 0.04 s, 22 MB |
| `set --tag`, 5000 experiments | 0.28 s, 75 MB | 0.04 s, 32 MB |
| `new` | 0.20 s, 41 MB | 0.04 s, 6 MB |
| `run`, trivial benchmark | 0.22 s, 42 MB | 0.09 s, 6 MB |
| `run`, 40 MB log | 0.29 s, 118 MB | 0.13 s, 6 MB |
| `run`, result with 400,000 tasks | 0.91 s, 234 MB | 0.46 s, 123 MB |

## Questions

### Can evo-blood replace evo?

No, this pre-alpha first version built on pre-alpha Blood 0.0.23 only covers evo's local experiment engine. It is missing the dashboard, agent hosts, skills and dispatch, telemetry, pool/remote/gitdir backends, `evo env`, runtime hooks, random and per-task frontier strategies, `scratchpad`, `report`, `--from-artifact`, `workspace`, and the file commands. Workspaces using another backend, runtime hooks, or stored variables are refused.

### Can evo-blood and evo 0.8.0 share the same repository workspace?

Yes, the files and locks in `.evo` use the same format, so evo-blood and evo 0.8.0 can work on one workspace as long as it does not rely on unsupported backends, hooks, or stored variables. evo-blood also adds `loop` and `failures` commands and differs in details such as requiring finite scores, committing kept changes on `done`, and using `argmax` by default for `frontier`.

### How do evo-blood speed and memory compare to evo 0.8.0?

In approximate 3-run medians measured by this project on an Apple silicon Mac, `status` on 5000 experiments took 0.04 s and 22 MB versus 0.17 s and 68 MB for evo 0.8.0. Running a benchmark with a 40 MB log took 0.13 s and 6 MB versus 0.29 s and 118 MB, and a result with 400,000 tasks took 0.46 s and 123 MB versus 0.91 s and 234 MB.

## Licence

Apache-2.0, like evo: see `LICENSE` and `NOTICE`. evo is copyright 2026 evo-hq.
