# hall-py: the Python every pmbb-hall-nf bin/ script runs in.
# Built and pushed by .github/workflows/containers.yml to ghcr.io/halllab/hall-py:<VERSION>.
# Code and dependencies only: no data, no credentials.
FROM python:3.12.8-slim-bookworm

# procps: Nextflow needs `ps` inside the container for its task metrics.
RUN apt-get update \
 && apt-get install -y --no-install-recommends procps \
 && rm -rf /var/lib/apt/lists/*

COPY requirements.txt /tmp/requirements.txt
RUN pip install --no-cache-dir -r /tmp/requirements.txt && rm /tmp/requirements.txt

LABEL org.opencontainers.image.source="https://github.com/HallLab/pmbb-hall-nf" \
      org.opencontainers.image.description="Python env for pmbb-hall-nf bin/ scripts"
