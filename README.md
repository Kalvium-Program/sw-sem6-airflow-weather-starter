# Airflow practice: schedule the pipeline (mentor demo)

Needs **Python 3.12** (the course pins 3.12; see `.python-version`) and Git. No Docker is needed for this lesson.
On Windows, use **WSL2 (Ubuntu)**: Airflow does not run on native Windows. Open the Ubuntu terminal and run every command there.

```bash
python3.12 -m venv .venv
source .venv/bin/activate
pip install "apache-airflow==3.2.2" \
  --constraint "https://raw.githubusercontent.com/apache/airflow/constraints-3.2.2/constraints-3.12.txt"
```

The install takes about a minute. The `--constraint` file pins every library Airflow needs to a tested version.

## 1. The local dependency check (no web UI needed)

```bash
python check_dag.py
```

It prints what each task waits for, checks that `publish_report` waits for `check_candidate`, then runs the DAG once with tonight's file and shows each task's state and what the trusted report holds. The first run also creates Airflow's local database in `.airflow/` (about 20 seconds).

## 2. The schedule and data intervals

```bash
python show_schedule.py
```

## 3. Optional: the Airflow web UI

```bash
export AIRFLOW_HOME="$PWD/.airflow"
export AIRFLOW__CORE__DAGS_FOLDER="$PWD/dags"
export AIRFLOW__CORE__LOAD_EXAMPLES=False
airflow standalone
```

Open http://localhost:8080 and log in as `admin` with the password printed in the terminal (look for `Password for user 'admin'`). Press Ctrl+C to stop.

## Files

- `dags/daily_rain.py`: the DAG: four tasks and their dependencies.
- `dags/steps.py`: the four steps (load, build, check, publish). You do not need to change it.
- `data/tonight_rain.json`: tonight's file. `data/trusted.json`: the trusted report the dashboard reads.
