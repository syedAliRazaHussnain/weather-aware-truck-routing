# The API image, built in three stages:
#   deps    - Python and the runtime packages (cached until requirements.txt changes)
#   test    - adds the dev packages and runs lint + tests; the build fails if they fail
#   runtime - the image that ships: runtime packages and app code only, run as a non-root user
#
#   docker build --target test .   # run the checks
#   docker build -t truck-api .    # build the image that ships

FROM python:3.14-slim AS deps
# No .pyc files on disk, and logs go straight to the console instead of a buffer.
ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    PIP_NO_CACHE_DIR=1 \
    PIP_DISABLE_PIP_VERSION_CHECK=1
WORKDIR /app
# Copy only the requirements first, so code changes don't reinstall every package.
COPY requirements.txt .
RUN pip install -r requirements.txt


FROM deps AS test
COPY requirements-dev.txt .
RUN pip install -r requirements-dev.txt
COPY . .
RUN ruff check . && ruff format --check . && python -m pytest -q


FROM deps AS runtime
# Ships without the tests, so the image is smaller and has nothing it doesn't run.
COPY . .
RUN rm -rf planner/tests requirements-dev.txt pytest.ini ruff.toml \
    && useradd --create-home --uid 1000 app
USER app
EXPOSE 8000
# Docker marks the container unhealthy if the health endpoint stops answering.
HEALTHCHECK --interval=30s --timeout=5s --start-period=10s --retries=3 \
    CMD python -c "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8000/api/health', timeout=4)"
# Secrets (DJANGO_SECRET_KEY, ORS_API_KEY) come from the environment at run time, never the image.
CMD ["gunicorn", "config.wsgi:application", "--bind", "0.0.0.0:8000", "--workers", "2", "--timeout", "60", "--access-logfile", "-"]
