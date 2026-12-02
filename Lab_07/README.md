# Облік результатів наукових експериментів — лабораторна №7

## Description

**Дисципліна:** Професійний Python. Індивідуальний variant: **15**.
Тема роботи: «Робота з базами даних у Python». Наскрізний проєкт за лабораторними №1–7; предметна область — наукові експерименти.
Усі файли цієї лабораторної розміщено в каталозі `Lab_07`. Перевірений PDF: `report/Pikhotskyi_Pavlo_Lab07_V15.pdf`.

Реалізовано `researchers` (один дослідник — багато експериментів) та `experiments` з полями `name`, `researcher_id`, `parameter`, `result`, `date`, `notes`; PRIMARY KEY/FK, `UNIQUE`, `CHECK`, індекси, SQLite DB-API, параметризований SQL із плейсхолдерами `?`, SQLAlchemy 2.0 ORM, два Repository, Service Layer, commit/rollback, Alembic, fixture окремої тестової SQLite-БД. Збережені попередні модулі Lab01–06.

## Requirements

Windows 10/11, Python 3.12 (підтримується Python 3.11+), VS Code + PowerShell, Git.

## Installation

Відкрийте VS Code у `Pikhotskyi_Pavlo_Lab07`, а в терміналі виконайте:

```powershell
cd "D:\Labs\prof PY\Pikhotskyi_Pavlo_Lab07\Lab_07"
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -e ".[dev]"
```

Пакети `SQLAlchemy` і `Alembic` встановлюються автоматично. Якщо PowerShell забороняє активацію, користуйтеся ` .\.venv\Scripts\python.exe ` без `Activate.ps1`.

## Run

```powershell
.\.venv\Scripts\python.exe -m student_manager.lab07.main --db data/experiments_lab07.sqlite3 --reset
.\.venv\Scripts\python.exe -m student_manager.lab07.main --db data/experiments_lab07.sqlite3
.\.venv\Scripts\python.exe -m alembic -c alembic.ini heads
.\.venv\Scripts\python.exe -m pytest -v
```

Для явного застосування міграцій (якщо БД ще немає):

```powershell
.\.venv\Scripts\python.exe -m alembic -c alembic.ini upgrade head
.\.venv\Scripts\python.exe -m alembic -c alembic.ini current
```

Альтернативний запуск у вже активованому середовищі: `python -m student_manager.lab07.main --reset`.

Стандартна конфігурація Alembic працює з `data/experiments.sqlite3`; команда `--db` створює іншу демонстраційну БД та самостійно застосовує міграції.

## Project structure

```text
Lab_07/
├── README.md                 # порядок запуску
├── pyproject.toml            # пакування та залежності
├── alembic.ini               # налаштування міграцій
├── migrations/
│   ├── env.py
│   └── versions/
│       ├── 0001_initial.py
│       └── 0002_add_experiment_notes.py
├── sql/examples.sql          # SELECT, JOIN, GROUP BY, AVG/MIN/MAX
├── src/student_manager/
│   ├── main.py, models.py, services.py ...
│   ├── lab02/, lab03/, lab04/, lab05/, lab06/
│   └── lab07/
│       ├── database.py, models.py, dto.py
│       ├── repositories.py, services.py
│       ├── dbapi.py, main.py
│       └── __init__.py
├── tests/                    # pytest, окремі тимчасові БД
├── data/                     # вхідні дані CSV; SQLite створюється під час запуску
├── results/                  # виконання, тести та SQL-результати
├── docs/                     # схема БД, додаткові матеріали
└── report/
    └── Pikhotskyi_Pavlo_Lab07_V15.pdf
```

## Database schema

- `researchers(id INTEGER PRIMARY KEY, name TEXT UNIQUE NOT NULL)`.
- `experiments(id INTEGER PRIMARY KEY, name TEXT NOT NULL, researcher_id INTEGER NOT NULL REFERENCES researchers(id), parameter TEXT NOT NULL, result REAL NOT NULL, date DATE NOT NULL, notes TEXT)`.
- Для `result`, `name`, `parameter` реалізовані `CHECK`; зовнішні ключі включаються `PRAGMA foreign_keys = ON`; `notes` з'являється після ревізії Alembic `0002_notes`.

## Test matrix

- `tests/test_database.py` — CRUD, relationship, constraints, SQL injection, параметризований пошук, агрегати, date ordering, rollback.
- `tests/test_migrations.py` — `upgrade`, `downgrade` й повторний `upgrade` на окремих тимчасових SQLite-файлах.
- `tests/test_main.py` — повторний запуск CLI й сталість записів.
- Усі тести попередніх робіт залишилися у `tests/`, `tests/unit/` та `tests/integration/`.
- `Test-Path .\report\Pikhotskyi_Pavlo_Lab07_V15.pdf` — наявність звіту для Checker.

## Author

**Піхоцький Павло**, група **ФеП-31**. Викладач: **Свелеба Сергій Андрійович**. Варіант №15.
