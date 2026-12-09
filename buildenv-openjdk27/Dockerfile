
# WARNING: generated file, use update.py for updates

FROM fedora:45
LABEL org.opencontainers.image.authors="horky@d3s.mff.cuni.cz"
LABEL maintainer="horky@d3s.mff.cuni.cz"
LABEL name=renaissance-buildenv
LABEL version=v20-openjdk27
LABEL vendor=renaissance.dev
LABEL org.opencontainers.image.description "Build environment for Renaissance benchmarks (variant openjdk27)"

RUN dnf -y --setopt install_weak_deps=false --repo fedora --repo updates install ca-certificates git unzip \
    && dnf clean all && rm -rf /var/log/*

RUN curl -L "https://download.java.net/java/GA/jdk27.0.1.0.3/b14170c9b2de463d9b89442c6db3e384/1/GPL/openjdk-27.0.1.0.3_linux-x64_bin.tar.gz" | tar -xz -C /opt \
    && alternatives --install /usr/bin/java java /opt/jdk-27.0.1.0.3/bin/java 10 \
    && for i in /opt/jdk-27.0.1.0.3/bin/*; do \
        ii="$( basename "$i" )"; \
        [ "$ii" != "java" ] \
            && alternatives --add-slave java "/opt/jdk-27.0.1.0.3/bin/java" "/usr/bin/$ii" "$ii" "/opt/jdk-27.0.1.0.3/bin/$ii"; \
    done \
    && mkdir -p /opt/jdk-27.0.1.0.3/lib/security/ \
    && ln -sf /etc/pki/java/cacerts /opt/jdk-27.0.1.0.3/lib/security/ \
    && /opt/jdk-27.0.1.0.3/bin/java -version

CMD ["/bin/bash"]
