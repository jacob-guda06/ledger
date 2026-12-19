# ledger

A lightweight, terminal-first task tracker and activity log built with Python's standard library and SQLite.

## Goals

- Keep **open tasks** (things you still need to do) separate from the **activity log** (what you actually finished).
- Run fast from anywhere in the terminal with zero external dependencies.
- Practice clean boundaries: SQLite storage, validation/business logic, and CLI I/O live in separate modules.

---

## Project Layout

```text
~/Documents/Projects/personal/ledger/
├── .gitignore
├── README.md
├── NOTES.md
├── ledger/
│   ├── __init__.py
│   ├── db.py        # Path resolution (~/.local/share/ledger/ledger.db), schema init, queries
│   ├── service.py   # Validation, task/log operations, business rules
│   └── cli.py       # argparse, stdout/stderr, exit codes
└── tests/
    └── test_service.py
```
