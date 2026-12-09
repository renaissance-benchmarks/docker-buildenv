
# WARNING: generated file, use update.py for updates

FROM fedora:45
LABEL org.opencontainers.image.authors="horky@d3s.mff.cuni.cz"
LABEL maintainer="horky@d3s.mff.cuni.cz"
LABEL name=renaissance-buildenv
LABEL version=v20-openj9-openjdk8
LABEL vendor=renaissance.dev
LABEL org.opencontainers.image.description "Build environment for Renaissance benchmarks (variant openj9-openjdk8)"

RUN dnf -y --setopt install_weak_deps=false --repo fedora --repo updates install ca-certificates git unzip \
    && dnf clean all && rm -rf /var/log/*

RUN curl -L "https://github.com/ibmruntimes/semeru8-binaries/releases/download/jdk-8.0.512.0/ibm-semeru-open-jdk_x64_linux_8.0.512.0.tar.gz" | tar -xz -C /opt \
    && alternatives --install /usr/bin/java java /opt/jdk-8.0.512.0/bin/java 10 \
    && for i in /opt/jdk-8.0.512.0/bin/*; do \
        ii="$( basename "$i" )"; \
        [ "$ii" != "java" ] \
            && alternatives --add-slave java "/opt/jdk-8.0.512.0/bin/java" "/usr/bin/$ii" "$ii" "/opt/jdk-8.0.512.0/bin/$ii"; \
    done \
    && mkdir -p /opt/jdk-8.0.512.0/lib/security/ \
    && ln -sf /etc/pki/java/cacerts /opt/jdk-8.0.512.0/lib/security/ \
    && /opt/jdk-8.0.512.0/bin/java -version

CMD ["/bin/bash"]
