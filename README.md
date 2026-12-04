# Spanish Worksheets

**Homework straight to my inbox.**

A Django app deployed to Railway with a Github Action CRON job. The CRON runs every second day and generates Spanish homework via DeepSeek LLM, and then sends an email of the homework via Mailgun's API. x

## Setup
### first time setup locally

1. `poetry init`
2. `poetry install`
3. `poetry run django-admin startproject config .`
4. `poetry run python manage.py runserver`
5. `poetry run python manage.py migrate`
6. `poetry run python manage.py createsuperuser`

Set `REDIS_URL` in `.env` (see `.env.example`). Worksheet delivery uses **django-rq**: `POST /api/worksheet/delivery/` only enqueues a job. Run a worker in a second terminal:

```bash
poetry run python manage.py rqworker default
```

### Railway / production

Use the same repo for **two** Railway services, both with `DATABASE_URL`, `REDIS_URL`, and the same env as the web app:

- **Web:** `./start.sh` (Railway service name: `spanish-worksheets`, the main server)
- **Worker:** `.venv/bin/python manage.py rqworker default` (Railway service name: `capable-cooperation`, the RQ worker)

Do not start an RQ worker from the web service. Without the worker service, jobs accumulate in Redis and emails are never sent, while HTTP clients may still see `202 Accepted`.

Use `.venv/bin/python`, not `poetry run python`, for both services' runtime commands. Railpack's deploy image is a minimal Debian base that only guarantees the app's own built venv (`.venv/`) is present — it does not guarantee a working system Python for Poetry's own `mise`-managed venv, so `poetry run` at runtime can fail with a `Fatal Python error: init_fs_encoding` / `No module named 'encodings'` crash before your code ever runs, even though the exact same command works fine locally and during the build.

### creating a new subsection

1. `poetry run python manage.py startapp NEW_APP`
2. Register the app in config/settings.py
3. `poetry run python manage.py makemigrations`
4. `poetry run python manage.py migrate`

### adding a new dependency

`poetry add DEPENDENCY`

## Verifying Email Provider

I used Mailgun for sending emails. I had to edit the DNS records for wherever your site is hosted which was Netlify in my case.
