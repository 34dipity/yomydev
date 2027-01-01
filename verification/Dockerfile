FROM rust:1.101.0-slim-bookworm@sha256:10e9d0e7bc695c6f844ec35262b0a51f29fcb879180c638b4e819acff2e6b4a1
RUN apt-get update \
    && apt-get install --yes --no-install-recommends curl=7.88.1-10+deb12u15 \
    && rm -rf /var/lib/apt/lists/* \
    && CARGO_BUILD_JOBS=2 cargo install --locked kani-verifier --version 0.68.0 \
    && cargo kani setup
WORKDIR /workspace
