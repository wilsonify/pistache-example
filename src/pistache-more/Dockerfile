FROM alpine as builder
RUN mkdir -p /usr/src/app
WORKDIR /usr/src/app
COPY CMakeLists.txt main-api-server.cpp generate.sh README.md ./
COPY api ./api
COPY impl ./impl
COPY model ./model
COPY openapi ./openapi
COPY .openapi-generator ./.openapi-generator
COPY .openapi-generator-ignore ./.openapi-generator-ignore
RUN apk update && apk add git g++ make cmake
RUN rm -rf build && \\
mkdir -p build && \\
cd build && \\
cmake -G "Unix Makefiles" -DCMAKE_BUILD_TYPE=Release .. && \\
make && \\
ENTRYPOINT ['api-server']
