# Integration-test runner: `docker compose run --rm tests` from dev/ (see dev/docker-compose.yml).
FROM python:3.15.2-slim-trixie@sha256:08a4c22c92b79ec821a7ad49768480039ee5b7accac3955228e75366e30abc8e

ENV PYTHONDONTWRITEBYTECODE=1 PYTHONUNBUFFERED=1 PIP_DISABLE_PIP_VERSION_CHECK=1
WORKDIR /tests
COPY requirements.txt .
RUN pip install --no-cache-dir --require-hashes -r requirements.txt
COPY *.py pytest.ini ./

# -rA: list every outcome (pass, xfail, skip) at the end; JUnit XML for CI
ENTRYPOINT ["pytest", "-rA", "--junitxml=/results/junit.xml"]
