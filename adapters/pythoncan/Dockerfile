# SPDX-License-Identifier: MIT
# canbus-interop adapter: python-can 4.7.0 (LGPL-3.0-only).
# Build context: the repository root (make image-pythoncan).

ARG BASE_REGISTRY=docker.io/library
FROM ${BASE_REGISTRY}/python:3.12-slim-bookworm@sha256:632b142d1919e68b62ff253ce73cec78dc0ea7ae7809f096f50e36311ac3d0b2

ARG ADAPTER_VERSION=dev
ENV UPSTREAM_REVISION=397cd0cf296bf4500c1a746adf6a8575bb9f5dcd \
    ADAPTER_VERSION=${ADAPTER_VERSION} \
    PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    PYTHONPATH=/opt/canbus-interop

# Every package, including the transitive ones, is pinned by version and
# installed only from a wheel whose sha256 requirements.txt lists.
COPY adapters/pythoncan/requirements.txt /opt/canbus-interop/requirements.txt
RUN pip install --no-cache-dir --root-user-action=ignore --no-deps --only-binary=:all: --require-hashes \
        -r /opt/canbus-interop/requirements.txt \
    && pip check

COPY adapters/common/cbi.py adapters/pythoncan/adapter.py /opt/canbus-interop/
COPY fixtures /fixtures
COPY LICENSE THIRD_PARTY_NOTICES.md /usr/share/doc/canbus-interop/
COPY licenses /usr/share/doc/canbus-interop/licenses
# The licence texts again under /licenses/<component>/ (THIRD_PARTY_NOTICES.md).
COPY LICENSE THIRD_PARTY_NOTICES.md /licenses/canbus-interop/
COPY licenses/python-can-LGPL-3.0.txt licenses/python-can-GPL-3.0.txt /licenses/python-can/
COPY licenses/pyserial-BSD-3-Clause.txt /licenses/pyserial/
RUN printf '#!/bin/sh\nexec python3 /opt/canbus-interop/adapter.py "$@"\n' > /usr/local/bin/canbus-interop \
    && chmod 0755 /usr/local/bin/canbus-interop

LABEL org.opencontainers.image.source="https://github.com/otfabric/canbus-interop" \
      org.opencontainers.image.description="canbus-interop adapter: python-can 4.7.0" \
      org.opencontainers.image.version="${ADAPTER_VERSION}" \
      org.opencontainers.image.licenses="MIT AND LGPL-3.0-only"

ENTRYPOINT ["canbus-interop"]
CMD ["print-capabilities"]
