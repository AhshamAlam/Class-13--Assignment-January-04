# Install python version 3.12
FROM python:3.12-slim

# Set working directory
WORKDIR /app

# Copy all files to working directory
COPY . .

# Install uv
RUN pip install uv

# Install dependencies
RUN uv sync

# Expose FastAPI port
EXPOSE 8000

# Run FastAPI app
CMD ["uv", "run", "uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]


