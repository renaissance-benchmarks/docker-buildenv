
# WARNING: generated file, use update.py for updates

FROM fedora:45
LABEL org.opencontainers.image.authors="horky@d3s.mff.cuni.cz"
LABEL maintainer="horky@d3s.mff.cuni.cz"
LABEL name=renaissance-buildenv
LABEL version=v20-openjdk25
LABEL vendor=renaissance.dev
LABEL org.opencontainers.image.description "Build environment for Renaissance benchmarks (variant openjdk25)"

RUN dnf -y --setopt install_weak_deps=false --repo fedora --repo updates install ca-certificates git unzip \
    && dnf clean all && rm -rf /var/log/*

RUN curl -L "https://download.java.net/java/GA/jdk25.0.2/b1e0dfa218384cb9959bdcb897162d4e/10/GPL/openjdk-25.0.2_linux-x64_bin.tar.gz" | tar -xz -C /opt \
    && alternatives --install /usr/bin/java java /opt/jdk-25.0.2/bin/java 10 \
    && for i in /opt/jdk-25.0.2/bin/*; do \
        ii="$( basename "$i" )"; \
        [ "$ii" != "java" ] \
            && alternatives --add-slave java "/opt/jdk-25.0.2/bin/java" "/usr/bin/$ii" "$ii" "/opt/jdk-25.0.2/bin/$ii"; \
    done \
    && mkdir -p /opt/jdk-25.0.2/lib/security/ \
    && ln -sf /etc/pki/java/cacerts /opt/jdk-25.0.2/lib/security/ \
    && /opt/jdk-25.0.2/bin/java -version

CMD ["/bin/bash"]
