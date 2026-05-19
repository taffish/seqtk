ARG SEQTK_VERSION=1.5
ARG SEQTK_RUNTIME_VERSION=1.5-r133
ARG SEQTK_TAG=v1.5
ARG SEQTK_SOURCE_SHA256=384aa1e3cecf4f70403839d586cbb29d469b7c6f773a64bc5af48a6e4b8220a6
ARG DEBIAN_MIRROR=http://deb.debian.org/debian
ARG DEBIAN_SECURITY_MIRROR=http://deb.debian.org/debian-security

FROM debian:12-slim AS builder

ARG SEQTK_VERSION
ARG SEQTK_RUNTIME_VERSION
ARG SEQTK_TAG
ARG SEQTK_SOURCE_SHA256
ARG DEBIAN_MIRROR
ARG DEBIAN_SECURITY_MIRROR

ENV DEBIAN_FRONTEND=noninteractive

RUN set -eux; \
    sed -i \
      -e "s|http://deb.debian.org/debian-security|${DEBIAN_SECURITY_MIRROR}|g" \
      -e "s|http://deb.debian.org/debian|${DEBIAN_MIRROR}|g" \
      /etc/apt/sources.list.d/debian.sources; \
    for attempt in 1 2 3 4 5 6; do \
      if apt-get -o Acquire::Retries=3 update \
       && apt-get -o Acquire::Retries=3 install -y --no-install-recommends \
            ca-certificates \
            curl \
            gcc \
            make \
            zlib1g-dev; then \
        break; \
      fi; \
      if [ "$attempt" = "6" ]; then exit 1; fi; \
      apt-get clean; \
      rm -rf /var/lib/apt/lists/*; \
      sleep 5; \
    done; \
    rm -rf /var/lib/apt/lists/*

WORKDIR /tmp/build

RUN set -eux; \
    curl -fsSL \
      -o /tmp/seqtk.tar.gz \
      "https://github.com/lh3/seqtk/archive/refs/tags/${SEQTK_TAG}.tar.gz"; \
    echo "${SEQTK_SOURCE_SHA256}  /tmp/seqtk.tar.gz" | sha256sum -c -; \
    mkdir -p seqtk; \
    tar -xzf /tmp/seqtk.tar.gz -C seqtk --strip-components=1; \
    cd seqtk; \
    grep -F "Release ${SEQTK_RUNTIME_VERSION}" NEWS.md >/dev/null; \
    make clean all; \
    mkdir -p \
      /opt/seqtk/bin \
      /opt/seqtk/share/doc/seqtk \
      /opt/seqtk/share/licenses/seqtk; \
    install -m 0755 seqtk /opt/seqtk/bin/seqtk; \
    install -m 0644 README.md NEWS.md /opt/seqtk/share/doc/seqtk/; \
    install -m 0644 LICENSE /opt/seqtk/share/licenses/seqtk/LICENSE; \
    { /opt/seqtk/bin/seqtk 2>&1 || true; } | grep -F "Version: ${SEQTK_RUNTIME_VERSION}" >/dev/null

FROM debian:12-slim

LABEL maintainer="taffish@163.com"

ARG SEQTK_VERSION
ARG SEQTK_RUNTIME_VERSION
ARG DEBIAN_MIRROR
ARG DEBIAN_SECURITY_MIRROR

ENV DEBIAN_FRONTEND=noninteractive

RUN set -eux; \
    sed -i \
      -e "s|http://deb.debian.org/debian-security|${DEBIAN_SECURITY_MIRROR}|g" \
      -e "s|http://deb.debian.org/debian|${DEBIAN_MIRROR}|g" \
      /etc/apt/sources.list.d/debian.sources; \
    for attempt in 1 2 3 4 5 6; do \
      if apt-get -o Acquire::Retries=3 update \
       && apt-get -o Acquire::Retries=3 install -y --no-install-recommends \
            gzip \
            zlib1g; then \
        break; \
      fi; \
      if [ "$attempt" = "6" ]; then exit 1; fi; \
      apt-get clean; \
      rm -rf /var/lib/apt/lists/*; \
      sleep 5; \
    done; \
    rm -rf /var/lib/apt/lists/*

COPY --from=builder /opt/seqtk /opt/seqtk

RUN set -eux; \
    ln -sf /opt/seqtk/bin/seqtk /usr/local/bin/seqtk

ENV PATH=/opt/seqtk/bin:${PATH}

RUN set -eux; \
    command -v seqtk >/dev/null; \
    command -v gzip >/dev/null; \
    command -v ldd >/dev/null; \
    { seqtk 2>&1 || true; } | grep -F "Version: ${SEQTK_RUNTIME_VERSION}" >/dev/null; \
    { seqtk sample 2>&1 || true; } | grep -F "Usage:   seqtk sample" >/dev/null; \
    ldd "$(command -v seqtk)" | grep -F "libz.so" >/dev/null; \
    mkdir -p /tmp/seqtk-check-fastx; \
    cd /tmp/seqtk-check-fastx; \
    printf '@r1\nACGTNN\n+\nFFFFFF\n@r2\nTTAGGGTTAGGG\n+\nFFFFFFFFFFFF\n' > reads.fq; \
    gzip -c reads.fq > reads.fq.gz; \
    seqtk seq -a reads.fq.gz > reads.fa; \
    grep -F ">r1" reads.fa >/dev/null; \
    grep -F "TTAGGGTTAGGG" reads.fa >/dev/null; \
    printf '>chr1\nACGTACGTNNNNACGT\n>chr2\nTTAGGGTTAGGGCCCTAA\n' > ref.fa; \
    seqtk seq -R ref.fa > both.fa; \
    grep -F ">chr1+" both.fa >/dev/null; \
    grep -F ">chr1-" both.fa >/dev/null; \
    seqtk size ref.fa > size.txt; \
    grep -F "$(printf '2\t34')" size.txt >/dev/null; \
    seqtk comp ref.fa > comp.txt; \
    grep -F "$(printf 'chr1\t16')" comp.txt >/dev/null; \
    printf 'r1\n' > names.txt; \
    printf 'chr1\t4\t12\n' > regions.bed; \
    seqtk subseq reads.fq names.txt > r1.fq; \
    grep -F "@r1" r1.fq >/dev/null; \
    ! grep -F "@r2" r1.fq >/dev/null; \
    seqtk subseq ref.fa regions.bed > sub.fa; \
    grep -F ">chr1:5-12" sub.fa >/dev/null; \
    seqtk seq -M regions.bed ref.fa > masked.fa; \
    grep -F "ACGTacgtnnnnACGT" masked.fa >/dev/null; \
    seqtk trimfq -b 1 -e 1 reads.fq > trim.fq; \
    grep -F "CGTN" trim.fq >/dev/null; \
    seqtk fqchk reads.fq > fqchk.txt; \
    grep -F "avg_len: 9.00" fqchk.txt >/dev/null; \
    seqtk hpc ref.fa > hpc.fa; \
    grep -F "ACGTACGTNACGT" hpc.fa >/dev/null; \
    seqtk gap -l 2 ref.fa > gap.bed; \
    grep -F "$(printf 'chr1\t8\t12')" gap.bed >/dev/null; \
    seqtk split -n 2 chunk ref.fa; \
    test -s chunk.00001.fa; \
    test -s chunk.00002.fa; \
    seqtk telo -P ref.fa > telo.bed 2> telo.count; \
    grep -F "$(printf '0\t34')" telo.count >/dev/null; \
    rm -rf /tmp/seqtk-check-fastx

WORKDIR /root

ENV TAFFISH_ENV=TAFFISH
ENV TAFFISH_NAME=seqtk
