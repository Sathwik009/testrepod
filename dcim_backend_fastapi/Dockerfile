# Stage 1: Builder
# Use RedHat UBI8 Python 3.11 image as builder
# We use the full image for building to ensure we have all headers/compilers if needed
FROM registry.redhat.io/ubi8/python-311 AS builder

USER 0
WORKDIR /app

# Create virtual environment
# Using /opt/venv allows easy copying
RUN python3 -m venv /opt/venv
ENV PATH="/opt/venv/bin:$PATH"

# Upgrade pip and wheel to minimize issues
RUN pip install --upgrade pip wheel

# Copy requirements
COPY app/requirements.txt .

# Install dependencies
# --no-cache-dir to keep the layer small (though this layer is discarded)
# We assume 'oracledb' is in requirements.txt. By default it installs as Thin Mode compatible.
RUN pip install --no-cache-dir -r requirements.txt

# Remove non-essential files from venv to save space (tests, cache, etc)
RUN find /opt/venv -name "*.pyc" -delete && \
    find /opt/venv -name "__pycache__" -delete

# Stage 2: Final
# Use UBI8 Minimal
FROM registry.redhat.io/ubi8/ubi-minimal:8

# Install Python 3.11 minimal runtime and shadow-utils for user creation
# microdnf is the package manager for ubi-minimal
RUN microdnf install -y python3.11 shadow-utils && \
    microdnf clean all && \
    rm -rf /var/cache/yum

# Copy virtual environment from builder
COPY --from=builder /opt/venv /opt/venv

# Enable venv
ENV PATH="/opt/venv/bin:$PATH"

WORKDIR /app

# Copy application code
COPY . .

# Create non-root user
RUN groupadd -r appgroup && \
    useradd -r -g appgroup -u 1001 appuser && \
    chown -R appuser:appgroup /app

# Switch to non-root user
USER 1001

# Expose port
EXPOSE 8000

# Health check (using python to avoid installing curl if not present, saves space)
# Simple python script to check health endpoint
HEALTHCHECK --interval=30s --timeout=5s \
  CMD python3 -c "import urllib.request; urllib.request.urlopen('http://localhost:8000/health').read()" || exit 1

# Run application
# env file is passed at runtime via docker run --env-file
CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
