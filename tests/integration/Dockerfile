# Integration-test runner: `docker compose run --rm tests` from dev/ (see dev/docker-compose.yml).
FROM python:3.15.3-slim-trixie@sha256:b70a7fb3e60ceaf202ec9643be7d05cfddd334840ec58c54cda64242d743e41d

ENV PYTHONDONTWRITEBYTECODE=1 PYTHONUNBUFFERED=1 PIP_DISABLE_PIP_VERSION_CHECK=1
WORKDIR /tests
COPY requirements.txt .
RUN pip install --no-cache-dir --require-hashes -r requirements.txt
COPY *.py pytest.ini ./

# -rA: list every outcome (pass, xfail, skip) at the end; JUnit XML for CI
ENTRYPOINT ["pytest", "-rA", "--junitxml=/results/junit.xml"]
