FROM python:3.11-slim

WORKDIR /app

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    HelloMessage="Hello world!"

RUN apt-get update && apt-get install -y --no-install-recommends \
    build-essential \
 && rm -rf /var/lib/apt/lists/*

COPY python/requirements.txt /app/requirements.txt

RUN pip install --no-cache-dir -r requirements.txt

COPY python/ /app/

EXPOSE 8080

CMD ["python", "app.py"]

