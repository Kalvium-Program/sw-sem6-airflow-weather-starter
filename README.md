# Airflow practice: schedule the pipeline (mentor demo)

Needs **Python 3.12** (the course pins 3.12; see `.python-version`) and Git. No Docker is needed for this lesson.
On Windows, use **WSL2 (Ubuntu)**: Airflow does not run on native Windows. Open the Ubuntu terminal and run every command there.

```bash
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt \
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

## 3. Optional: Inspect a manual run in the Airflow UI

Use a disposable starter copy. Start with the original dependency if you want to reproduce the saved failure. Do not run `check_dag.py` at the same time: both paths write the lab's trusted JSON file.

```bash
source .venv/bin/activate
export AIRFLOW_HOME="$PWD/.airflow"
export AIRFLOW__CORE__DAGS_FOLDER="$PWD/dags"
export AIRFLOW__CORE__LOAD_EXAMPLES=False
airflow standalone
```

1. Leave that terminal running. Open [http://localhost:8080](http://localhost:8080). Sign in as `admin` with the password from the terminal. If this copy has already been started, check `.airflow/simple_auth_manager_passwords.json.generated` locally. Do not share it in screenshots.
2. Open **Dags**, find `daily_rain` (or `daily_rides` in the student starter), and turn its pause toggle off if paused. Enabling a DAG also allows scheduled runs; do not confuse one with the manual run below.
3. Select **Trigger DAG** and confirm. Open the run you just triggered (look for its `manual__` run ID), then open **Graph** or **Grid**. Select `check_candidate` and click **Logs** to see the duplicate-date error. Select `publish_report` and compare its state. With the original arrow it can succeed despite the failed check; with the fixed arrow it is `upstream_failed` on the duplicate fixture.
4. Pause the DAG when finished and press **Ctrl+C** in the standalone terminal. If port 8080 is occupied, stop the other local service you own or use the CLI check; the assignment does not require the UI.

This is a new manual run, not the `dag.test()` run from `check_dag.py` and not evidence of a scheduled run.

## Files

- `dags/daily_rain.py`: the DAG: four tasks and their dependencies.
- `dags/steps.py`: the four steps (load, build, check, publish). You do not need to change it.
- `data/tonight_rain.json`: tonight's file. `data/trusted.json`: the trusted report the dashboard reads.
