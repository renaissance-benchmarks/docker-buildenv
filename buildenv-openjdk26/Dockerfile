
# WARNING: generated file, use update.py for updates

FROM fedora:45
LABEL org.opencontainers.image.authors="horky@d3s.mff.cuni.cz"
LABEL maintainer="horky@d3s.mff.cuni.cz"
LABEL name=renaissance-buildenv
LABEL version=v20-openjdk26
LABEL vendor=renaissance.dev
LABEL org.opencontainers.image.description "Build environment for Renaissance benchmarks (variant openjdk26)"

RUN dnf -y --setopt install_weak_deps=false --repo fedora --repo updates install ca-certificates git unzip \
    && dnf clean all && rm -rf /var/log/*

RUN curl -L "https://download.java.net/java/GA/jdk26.0.2.1/3b8e6c7ec6274148a7aa15e7e7dfb53c/1/GPL/openjdk-26.0.2.1_linux-x64_bin.tar.gz" | tar -xz -C /opt \
    && alternatives --install /usr/bin/java java /opt/jdk-26.0.2.1/bin/java 10 \
    && for i in /opt/jdk-26.0.2.1/bin/*; do \
        ii="$( basename "$i" )"; \
        [ "$ii" != "java" ] \
            && alternatives --add-slave java "/opt/jdk-26.0.2.1/bin/java" "/usr/bin/$ii" "$ii" "/opt/jdk-26.0.2.1/bin/$ii"; \
    done \
    && mkdir -p /opt/jdk-26.0.2.1/lib/security/ \
    && ln -sf /etc/pki/java/cacerts /opt/jdk-26.0.2.1/lib/security/ \
    && /opt/jdk-26.0.2.1/bin/java -version

CMD ["/bin/bash"]
