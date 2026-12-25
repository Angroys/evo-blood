# evo-blood

Automated experiments for a repository. Each experiment gets its own branch and git worktree, a benchmark gives it a
score, and the change is kept only if the score is at least as good as before and all gates pass. It is the local
engine of [evo](https://github.com/evo-hq/evo) as one small program written in Blood, without Python and without any
model calls. What proposes a change is a command of yours.

Blood is pre-alpha (made with 0.0.23), and so is this tool. It is not made or endorsed by the evo authors.

> **Not a full copy yet.** This first version does part of what evo does. The goal is an exact copy, and the missing parts
> are listed below.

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

## Licence

Apache-2.0, like evo: see `LICENSE` and `NOTICE`. evo is copyright 2026 evo-hq.
