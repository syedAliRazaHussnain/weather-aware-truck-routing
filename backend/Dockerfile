# The API image, built in stages:
#   deps    - Python and the runtime packages (cached until requirements.txt changes)
#   test    - adds the dev packages and runs lint + tests; the build fails if they fail
#   source  - the app code with tests removed (never ships)
#   runtime - the image that ships: runtime packages and app code only, run as a non-root user
#
#   docker build --target test .   # run the checks
#   docker build -t truck-api .    # build the image that ships

FROM python:3.14-slim AS deps
# No .pyc files on disk, logs go straight to the console, and pip keeps no download cache.
ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    PIP_NO_CACHE_DIR=1 \
    PIP_DISABLE_PIP_VERSION_CHECK=1 \
    PIP_ROOT_USER_ACTION=ignore
WORKDIR /app
# Copy only the requirements first, so code changes don't reinstall every package.
COPY requirements.txt .
RUN pip install -r requirements.txt


FROM deps AS test
COPY requirements-dev.txt .
RUN pip install -r requirements-dev.txt
COPY . .
RUN ruff check . && ruff format --check . && python -m pytest -q


FROM deps AS source
# The app code without tests and dev config. Deleting them here, in a stage that never ships,
# matters: deleting them in the runtime stage would still leave them in its earlier COPY layer.
COPY . .
RUN rm -rf planner/tests requirements-dev.txt pytest.ini ruff.toml config/test_settings.py


FROM deps AS runtime
# A non-root user: if the app were ever compromised, the attacker isn't root in the container.
RUN useradd --create-home --uid 1000 app
# Only the cleaned code. It stays owned by root, so the app can't modify its own code.
COPY --from=source /app /app
USER app
EXPOSE 8000
# Docker marks the container unhealthy if the health endpoint stops answering.
HEALTHCHECK --interval=30s --timeout=5s --start-period=10s --retries=3 \
    CMD ["python", "-c", "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8000/api/health', timeout=4)"]
# Secrets (DJANGO_SECRET_KEY, ORS_API_KEY) come from the environment at run time, never the image.
# Exec form, so gunicorn is PID 1 and gets Docker's stop signal for a graceful shutdown.
CMD ["gunicorn", "config.wsgi:application", "--bind", "0.0.0.0:8000", "--workers", "2", "--timeout", "60", "--access-logfile", "-"]
