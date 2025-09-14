FROM python:3.12-bookworm

WORKDIR /workspace

RUN apt-get update && \
    apt-get install -y --no-install-recommends \
    git \
    procps \
    && rm -rf /var/lib/apt/lists/*

# COPY requirements.txt .
# RUN pip install --no-cache-dir -r requirements.txt
