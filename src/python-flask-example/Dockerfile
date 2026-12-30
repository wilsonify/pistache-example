FROM python:3-alpine

RUN mkdir -p /usr/src/app
WORKDIR /usr/src/app

COPY requirements.txt /usr/src/app/

RUN pip3 install --no-cache-dir --only-binary :all: -r requirements.txt

COPY openapi_server.py /usr/src/app/
COPY openapi_server /usr/src/app/openapi_server

RUN adduser -D -H appuser && chown -R appuser /usr/src/app
USER appuser

EXPOSE 8080

ENTRYPOINT ["python3"]

CMD ["-m", "openapi_server"]