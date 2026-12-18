FROM python:3.11-slim

# Debian mirror. Defaults to CERNET's mirrorz-302 mirrorlist; pass an empty
# APT_MIRROR to keep deb.debian.org.
ARG APT_MIRROR=https://mirrors.cernet.edu.cn
RUN if [ -n "$APT_MIRROR" ]; then \
        base="${APT_MIRROR%/}"; \
        case "$base" in http://*|https://*) ;; *) base="https://$base" ;; esac; \
        if [ -f /etc/apt/sources.list ]; then \
            sed -i "s#https\?://deb.debian.org/debian-security#${base}/debian-security#g; \
                    s#https\?://deb.debian.org/debian#${base}/debian#g" /etc/apt/sources.list; \
        fi; \
        for f in /etc/apt/sources.list.d/*.sources; do \
            [ -f "$f" ] || continue; \
            sed -i "s#^URIs:.*deb\.debian\.org/debian-security.*#URIs: mirror+${base}/api/apt/mirrorlist/debian-security?official_index=1#g; \
                    s#^URIs:.*deb\.debian\.org/debian.*#URIs: mirror+${base}/api/apt/mirrorlist/debian#g" "$f"; \
        done; \
        echo 'Acquire::http::Pipeline-Depth "0";' > /etc/apt/apt.conf.d/99nopipelining; \
    fi

WORKDIR /workspace

RUN apt-get update && apt-get install -y \
    ffmpeg \
    curl \
    && rm -rf /var/lib/apt/lists/*

# Install API dependencies.
#
# This is the DEV image, and it installs requirements-dev.txt: the test tooling
# now lives there rather than in requirements.txt, and every documented way to
# run the suite goes through a container built from this file
# (CONTRIBUTING.md, docs/contributing.md, AGENTS.md, the PR template). The
# production image is Dockerfile.prod and deliberately stays on
# requirements.txt, which is what keeps pytest out of production.
#
# requirements-dev.txt opens with `-r requirements.txt`, so both have to be
# copied even though only one is installed.
COPY apps/api/requirements.txt apps/api/requirements-dev.txt /workspace/apps/api/
ARG PIP_INDEX_URL=https://mirrors.cernet.edu.cn/pypi/web/simple
RUN if [ -n "$PIP_INDEX_URL" ]; then \
        pip install --no-cache-dir --timeout 120 --retries 5 \
            --index-url "$PIP_INDEX_URL" -r /workspace/apps/api/requirements-dev.txt; \
    else \
        pip install --no-cache-dir --timeout 120 --retries 5 \
            -r /workspace/apps/api/requirements-dev.txt; \
    fi

# Copy transcoder package and API
COPY packages/transcoder /workspace/packages/transcoder
COPY apps/api /workspace/apps/api

# Stay in /workspace so imports work as packages
WORKDIR /workspace

CMD ["uvicorn", "apps.api.main:app", "--host", "0.0.0.0", "--port", "8000"]
