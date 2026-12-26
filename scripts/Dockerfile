FROM python:3.14.11-alpine

WORKDIR /app/scripts

# upgrade OS packages to pick up security fixes newer than the base image
RUN apk upgrade --no-cache

COPY ./scripts/requirements.txt .

# pip is not needed at runtime and bundles its own vulnerable dependencies
RUN pip3 install --no-cache-dir --upgrade pip && \
    pip3 install --no-cache-dir -r requirements.txt && \
    pip3 uninstall -y pip

COPY ./scripts .

ENV PYTHONUNBUFFERED=1

CMD [ "python3", "main.py"]
