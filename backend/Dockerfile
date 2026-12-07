FROM python:3.12-slim
# No .pyc files, and logs appear immediately in `docker logs`
ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    PIP_NO_CACHE_DIR=1 \
    HF_HOME=/models
WORKDIR /app
# Run as a non-root user and create the model cache folder
RUN useradd --create-home appuser \
    && mkdir /models \
    && chown appuser:appuser /models /app
# Install dependencies first so Docker can cache this layer
COPY requirements.txt .
RUN pip install torch --index-url https://download.pytorch.org/whl/cpu \
    && pip install -r requirements.txt
# Copy the application code last (changes most often)
COPY --chown=appuser:appuser . .
USER appuser
EXPOSE 8000
# Create the sample database, then start the API
CMD ["sh", "-c", "python database.py && uvicorn main:app --host 0.0.0.0 --port 8000"]