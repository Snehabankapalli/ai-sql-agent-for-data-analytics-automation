# Pipeline failure diagnosis and Snowflake alerts

When a column starts filling up with nulls, I want to know how far it moved from its baseline and which table to check first. I built this project to put that context in the alert.

## Follow a check

1. [The scheduler](src/agent/main.py) checks two configured Snowflake tables every 60 seconds.
2. [The monitor](src/monitors/snowflake_monitor.py) produces anomalies with observed values and baselines.
3. [The diagnosis engine](src/agent/diagnosis_engine.py) asks Claude for a possible cause, severity and suggested action. It also accepts pipeline error context separately.
4. At a score of 60 or higher the scheduler sends a [Slack alert](src/tools/slack_notifier.py).

The threshold trades fewer notifications for the risk of suppressing a useful warning. I treat generated SQL as a suggestion for review. The scheduler does not run repairs or poll Airflow and Glue.

## Run the tests

From the repository root in a Python 3.11 virtual environment:

~~~sh
python -m pip install -r requirements.txt pytest-cov
python -m pytest tests --cov=src --cov-report=term-missing
~~~

The tests use fixtures and mocks. Start with [alert routing](tests/test_main.py) and [notification failures](tests/test_slack_notifier.py). A single affected table should trigger one notification even when two tables are polled.

## Live integration boundaries

Review the table list and configuration in [main.py](src/agent/main.py) before starting the scheduler with `python -m src.agent.main`. It reads ANTHROPIC_API_KEY, SLACK_WEBHOOK_URL, SNOWFLAKE_ACCOUNT, SNOWFLAKE_USER and SNOWFLAKE_PASSWORD. Use an isolated sandbox with synthetic records. Context sent to external services can include sample rows. Model calls and warehouse queries can incur charges.

I would measure missed incidents and false alarms on a labeled replay before tuning the threshold. The included tests establish control flow, not diagnostic accuracy.
