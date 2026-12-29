# Use Python 3.12 slim image as base
FROM python:3.12.4-slim

# Set working directory
WORKDIR /app

# Set environment variables
ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    UV_SYSTEM_PYTHON=1

# Install system dependencies
RUN apt-get update && apt-get install -y --no-install-recommends \
    gcc \
    g++ \
    curl \
    && rm -rf /var/lib/apt/lists/*

# Install UV using pip (more reliable in Docker)
RUN pip install --no-cache-dir uv

# Copy dependency files
COPY pyproject.toml uv.lock ./

# Install Python dependencies using UV (creates virtual environment)
RUN uv sync --frozen

# Copy application code
COPY . .

# Create necessary directories
RUN mkdir -p chroma_db

# Expose port
EXPOSE 8000

# Health check
HEALTHCHECK --interval=30s --timeout=10s --start-period=40s --retries=3 \
    CMD python -c "import requests; requests.get('http://localhost:8000/health')" || exit 1

# Run the application with Gunicorn via uv run (uses virtual environment)
# Note: 0.0.0.0 is required for Docker networking to work properly
# When using Docker with reverse proxy, security is maintained by:
# 1. Docker network isolation
# 2. Reverse proxy (Nginx) handling external traffic
# 3. Security groups/firewall rules on EC2
CMD ["uv", "run", "gunicorn", "main:app", "--workers", "2", "--worker-class", "uvicorn.workers.UvicornWorker", "--bind", "0.0.0.0:8000", "--timeout", "120", "--access-logfile", "-", "--error-logfile", "-"]
