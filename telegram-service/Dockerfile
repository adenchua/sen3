FROM python:3.14.11-alpine

WORKDIR /app/telegram-service

# upgrade OS packages to pick up security fixes newer than the base image
# need curl command for healthcheck
RUN apk upgrade --no-cache && \
    apk add --no-cache curl

COPY ./telegram-service/requirements.txt .

# pip is not needed at runtime and bundles its own vulnerable dependencies
RUN pip3 install --no-cache-dir --upgrade pip && \
    pip3 install --no-cache-dir -r requirements.txt && \
    pip3 uninstall -y pip

COPY ./telegram-service .

ENV PYTHONUNBUFFERED=1
ENV PYTHONPATH=/app/telegram-service/src

# single worker: each worker process holds its own long-lived Telegram client,
# so one worker keeps a single shared client/event loop for the service
CMD ["gunicorn", "--workers", "1", "--bind", "0.0.0.0:5099", "src.main:create_app()"]
