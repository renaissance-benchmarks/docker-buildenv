
# WARNING: generated file, use update.py for updates

FROM fedora:45
LABEL org.opencontainers.image.authors="horky@d3s.mff.cuni.cz"
LABEL maintainer="horky@d3s.mff.cuni.cz"
LABEL name=renaissance-buildenv
LABEL version=v20-temurin-jdk21
LABEL vendor=renaissance.dev
LABEL org.opencontainers.image.description "Build environment for Renaissance benchmarks (variant temurin-jdk21)"

RUN dnf -y --setopt install_weak_deps=false --repo fedora --repo updates install ca-certificates git unzip \
    && dnf clean all && rm -rf /var/log/*

RUN curl -L "https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jdk_x64_linux_hotspot_21.0.13.1_2.tar.gz" | tar -xz -C /opt \
    && alternatives --install /usr/bin/java java /opt/jdk-21.0.13.1+2/bin/java 10 \
    && for i in /opt/jdk-21.0.13.1+2/bin/*; do \
        ii="$( basename "$i" )"; \
        [ "$ii" != "java" ] \
            && alternatives --add-slave java "/opt/jdk-21.0.13.1+2/bin/java" "/usr/bin/$ii" "$ii" "/opt/jdk-21.0.13.1+2/bin/$ii"; \
    done \
    && mkdir -p /opt/jdk-21.0.13.1+2/lib/security/ \
    && ln -sf /etc/pki/java/cacerts /opt/jdk-21.0.13.1+2/lib/security/ \
    && /opt/jdk-21.0.13.1+2/bin/java -version

CMD ["/bin/bash"]
