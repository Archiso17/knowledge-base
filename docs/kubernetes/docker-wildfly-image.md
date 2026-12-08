# Docker Wildfly Image

```Dockerfile
FROM alpine:latest
LABEL maintainer="Bikash Kunwar"

ENV JAVA_VERSION=jdk-11.0.25+9
ENV WILDFLY_VERSION=20.0.1.Final
ENV JAVA_HOME=/opt/java 
ENV WILDFLY_HOME=/opt/wildfly
ENV PATH=${JAVA_HOME}/bin:${PATH}

#link for downloading JAVA_VERSION : https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.25+9/OpenJDK11U-jre_x64_alpine-linux_hotspot_11.0.25_9.tar.gz

#link for downloading WILDFLY_VERSION : https://download.jboss.org/wildfly/20.0.1.Final/wildfly-20.0.1.Final.tar.gz

RUN apk add --no-cache --virtual .build-deps \
    curl \
    tar 

RUN cd /opt && \ 
# Docker Wildfly Image
    # tar -xzf OpenJDK11U-jdk_x64_alpine-linux_hotspot_11.0.25_9.tar.gz && \
    # rm -rf OpenJDK11U-jdk_x64_alpine-linux_hotspot_11.0.25_9.tar.gz && \
    curl -L -O https://github.com/adoptium/temurin11-binaries/releases/download/${JAVA_VERSION}/OpenJDK11U-jdk_x64_alpine-linux_hotspot_11.0.25_9.tar.gz && \
    tar -xzvf OpenJDK11U-jdk_x64_alpine-linux_hotspot_11.0.25_9.tar.gz && ls && \
    rm -rf OpenJDK11U-jdk_x64_alpine-linux_hotspot_11.0.25_9.tar.gz && \
    ln -s /opt/jdk-11.0.25+9 /opt/java && \ 
    curl -L -O https://download.jboss.org/wildfly/${WILDFLY_VERSION}/wildfly-${WILDFLY_VERSION}.tar.gz && \
    tar -xzf wildfly-${WILDFLY_VERSION}.tar.gz && \
    rm -rf wildfly-${WILDFLY_VERSION}.tar.gz && \
    ln -s /opt/wildfly-${WILDFLY_VERSION} /opt/wildfly && \
    addgroup -S wildfly && adduser -S -h /opt/wildfly -G wildfly -s /sbin/nologin -g "WildFly Application User" wildfly && \
    chown -R wildfly:wildfly /opt/wildfly-${WILDFLY_VERSION} && \
    mkdir -p /u00/uploads/Admin && \
    mkdir -p /u00/uploads/Eshare_Company && \ 
    mkdir -p /u00/uploads/Nepal_Infrastructure_Bank && \
    chown -R wildfly:wildfly /u00/uploads && \
    ${WILDFLY_HOME}/bin/add-user.sh -u webadmin -p webadmin --silent && \
    apk del .build-deps

COPY mssql-jdbc-6.4.0.jre8.jar ${WILDFLY_HOME}/standalone/deployments 
#jar persmission root hunxa.
EXPOSE 8080 9990
CMD ["/opt/wildfly/bin/standalone.sh", "-b", "0.0.0.0", "-bmanagement", "0.0.0.0"]
```
