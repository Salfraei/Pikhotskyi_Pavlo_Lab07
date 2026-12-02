# ЛР №7 — перевірка вимог методички, варіант №15

| Вимога | Реалізація | Перевірка |
|---|---|---|
| SQLite і дві таблиці | `lab07/models.py`, `migrations/versions/0001_initial.py` | `test_sqlite_tables_pk_fk` |
| PRIMARY/FOREIGN KEY та CHECK | `models.py`, `database.py` (`PRAGMA foreign_keys=ON`) | `test_update_invalid_and_db_constraints`, `test_foreign_keys_enabled_even_in_dbapi` |
| CRUD дослідників і експериментів | `lab07/repositories.py` | `test_researcher_create_read_list_update_delete`, `test_experiment_full_crud` |
| ORM/relationship one-to-many | `lab07/models.py`, `repositories.py` | `test_one_to_many_researcher` |
| DB-API parameterized queries | `lab07/dbapi.py` | `test_sql_injection_not_executed`, `test_dbapi_range_error` |
| AVG/MIN/MAX і сортування за датою | `lab07/repositories.py`, `sql/examples.sql` | `test_aggregation_avg_min_max`, `test_date_sorting` |
| Транзакція з commit/rollback | `lab07/services.py` | `test_batch_insert_commit`, `test_batch_rollback_on_duplicate_id` |
| Alembic migration notes + downgrade | `migrations/versions/0002_add_experiment_notes.py` | `test_migration_upgrade_0001_to_head`, `test_migration_downgrade_and_restore` |
| Незалежна тестова БД | `tests/conftest.py` (`tmp_path`) | всі integration tests |
| Звіт PDF і src-layout | `report/Pikhotskyi_Pavlo_Lab07_V15.pdf` | `test_methodology_readme.py` |

Демонстрація: `python -m student_manager.lab07.main --db data/verification_lab07.sqlite3 --reset`. Після перевірки файл SQLite можна видалити: він генерується автоматично й не потрібен у Git.
