## Build the browser assets from the committed lockfile.  Generated files in
## container/static/dist are intentionally not trusted as release inputs.
FROM node:26-bookworm-slim@sha256:91800df00693b328158b9ed5ed77eb28d63afdba500fed37789eed57dc17e214 AS frontend-build

WORKDIR /build
COPY frontend/package.json frontend/package-lock.json ./frontend/
RUN npm ci --ignore-scripts --prefix frontend
COPY frontend/index.html frontend/vite.config.js ./frontend/
COPY frontend/public/ ./frontend/public/
COPY frontend/src/ ./frontend/src/
RUN mkdir -p container/templates \
 && npm run build --prefix frontend


## FanBridge runtime image
FROM python:3.15-slim@sha256:614f36057c9e5cc2d5e0f537d9e6986170e27bc010d05aefe969ab3e11da9f5f

RUN apt-get update \
 && apt-get install -y --no-install-recommends ca-certificates tzdata picotool \
 && rm -rf /var/lib/apt/lists/*

WORKDIR /app

LABEL org.opencontainers.image.title="fanbridge" \
      org.opencontainers.image.description="FanBridge - Unraid drive temperature to PWM fan-control bridge" \
      org.opencontainers.image.source="https://github.com/RoBroLabs/fanbridge" \
      org.opencontainers.image.licenses="MIT"

COPY container/requirements.txt ./requirements.txt
# pip is removed afterwards: the app never installs packages at run time, and the
# libraries bundled inside pip are otherwise reported by the image scan.
RUN python -m pip install --no-cache-dir --disable-pip-version-check --only-binary=PyYAML -r requirements.txt \
 && python -m pip uninstall -y --disable-pip-version-check pip

# Runtime allowlist: do not replace this with `COPY container/ /app/`.  Local
# users, session/setup secrets, databases, backups, logs, demo controllers, and
# development configuration deliberately cannot enter the image.
COPY container/app.py ./app.py
COPY container/api/ ./api/
COPY container/core/ ./core/
COPY container/services/ ./services/
COPY container/templates/base.html container/templates/login.html ./templates/
COPY container/static/empty-state-dark.jpg container/static/empty-state-light.jpg ./static/
COPY container/static/fanbridge.png ./static/fanbridge.png
COPY --from=frontend-build /build/container/templates/index.html ./templates/index.html
COPY --from=frontend-build /build/container/static/dist/ ./static/dist/
COPY RELEASE.md ./RELEASE.md
COPY LICENSE /licenses/LICENSE

ENV PYTHONUNBUFFERED=1 \
    HOME=/tmp \
    FANBRIDGE_CONFIG=/config/config.yml \
    FANBRIDGE_DISKS_STALE_WARN_SEC=600 \
    GUNICORN_THREADS=4 \
    GUNICORN_TIMEOUT=30

EXPOSE 8080
HEALTHCHECK --interval=30s --timeout=5s --start-period=10s --retries=3 \
  CMD ["python", "-c", "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8080/health', timeout=3).read()"]

# The application keeps controller sessions and scheduling state in process.
# One threaded process serves concurrent UI requests without duplicating the
# process-local hardware owner.
CMD ["sh", "-c", "exec gunicorn --workers 1 --worker-class gthread --threads \"${GUNICORN_THREADS:-4}\" --timeout \"${GUNICORN_TIMEOUT:-30}\" --bind 0.0.0.0:8080 app:app"]
