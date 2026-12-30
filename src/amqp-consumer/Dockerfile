FROM ubuntu:20.04
WORKDIR /app
COPY CMakeLists.txt consumer.cpp Makefile /app/
RUN apt-get update && apt-get install -y --no-install-recommends libev-dev && rm -rf /var/lib/apt/lists/*
RUN mkdir /app/build && cd /app/build && cmake .. && make
RUN useradd --create-home appuser && chown -R appuser /app
USER appuser
