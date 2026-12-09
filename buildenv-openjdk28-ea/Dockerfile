
# WARNING: generated file, use update.py for updates

FROM fedora:45
LABEL org.opencontainers.image.authors="horky@d3s.mff.cuni.cz"
LABEL maintainer="horky@d3s.mff.cuni.cz"
LABEL name=renaissance-buildenv
LABEL version=v20-openjdk28-ea
LABEL vendor=renaissance.dev
LABEL org.opencontainers.image.description "Build environment for Renaissance benchmarks (variant openjdk28-ea)"

RUN dnf -y --setopt install_weak_deps=false --repo fedora --repo updates install ca-certificates git unzip \
    && dnf clean all && rm -rf /var/log/*

RUN curl -L "https://download.java.net/java/early_access/jdk28/27/GPL/openjdk-28-ea+27_linux-x64_bin.tar.gz" | tar -xz -C /opt \
    && alternatives --install /usr/bin/java java /opt/jdk-28/bin/java 10 \
    && for i in /opt/jdk-28/bin/*; do \
        ii="$( basename "$i" )"; \
        [ "$ii" != "java" ] \
            && alternatives --add-slave java "/opt/jdk-28/bin/java" "/usr/bin/$ii" "$ii" "/opt/jdk-28/bin/$ii"; \
    done \
    && mkdir -p /opt/jdk-28/lib/security/ \
    && ln -sf /etc/pki/java/cacerts /opt/jdk-28/lib/security/ \
    && /opt/jdk-28/bin/java -version

CMD ["/bin/bash"]
