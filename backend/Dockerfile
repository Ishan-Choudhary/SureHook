FROM python:3.14-slim

WORKDIR /code

COPY ./requirements.txt .

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONBUFFERED=1 

RUN python3 -m pip install --no-cache-dir -r requirements.txt

COPY ./SureHook_Backend .

CMD ["python3", "manage.py", "runserver", "0.0.0.0:8000"]
