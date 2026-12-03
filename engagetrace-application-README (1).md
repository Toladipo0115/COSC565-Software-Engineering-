# EngageTrace application

Live application: https://engagetrace-online.chippercress.chatgpt.site/?v=5

A working demonstration of the EngageTrace detector: a Python/SQLite service and a browser dashboard that imports OULAD-format files, prepares weekly activity, runs the detector variants, and shows flagged students with their evidence. It was built as a separate software project and is not part of the experiments reported in the EngageTrace paper; the research code and results for the paper are in a separate repository.

The files in `examples/` are small synthetic demonstration data, not real students. No OULAD data or student-level file is included.

## Application implementation

US-01 adds a local Python CSV ingestion command and SQLite staging. See [setup, usage and acceptance evidence](docs/US-01.md).

```sh
python -m engagetrace import --input-dir examples/oulad-synthetic --database data/demo.sqlite3
python -m unittest discover -s tests -v
```

## Complete interactive application

The repository now includes the working EngageTrace application: a Python/SQLite service and an accessible browser dashboard. It imports real OULAD-format files, prepares weekly activity, executes and saves five detector variants, displays reviewable evidence and timelines, exports flags, and reopens prior runs.

```sh
sh run_engagetrace.sh
```

On Windows, double-click `run_engagetrace.bat`. Then open <http://127.0.0.1:8000>. Use `examples/engagetrace-demo` for a complete 24-student demonstration. See [docs/APPLICATION.md](docs/APPLICATION.md) for the workflow, implemented requirements, tests, and scientific boundaries.
