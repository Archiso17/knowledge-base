# Wildfly And Java Setup

```bash
#!/bin/bash

WILDFLY_VERSION="27.0.1.Final"
WILDFLY_HOME=/opt/wildfly
WILDFLY_DOWNLOAD_URL="https://github.com/wildfly/wildfly/releases/download/${WILDFLY_VERSION}/wildfly-${WILDFLY_VERSION}.tar.gz"
JAVA_VERSION="21.0.6+7"
JAVA_VERSION_FILE="${JAVA_VERSION/+/_}.tar.gz"
JAVA_DOWNLOAD_URL="https://github.com/adoptium/temurin21-binaries/releases/download/jdk-${JAVA_VERSION}/OpenJDK21U-jdk_x64_linux_hotspot_${JAVA_VERSION_FILE}"
SQL_DRIVER_VERSION="12.10.0"
SQL_DRIVER_URL="https://github.com/microsoft/mssql-jdbc/releases/download/v${SQL_DRIVER_VERSION}/mssql-jdbc-${SQL_DRIVER_VERSION}.jre11.jar"

DATABASE_IP="192.168.25.30" #need to change this
DATABASE_PORT="1433"
DATABASE_NAME="DB_Temp" #need to change this
DATASOURCE_NAME="TEST-DB" #need to change this
DATABASE_USERNAME="test" #need to change this
DATABASE_PASSWORD="<your-password>" #need to change this
MIN_POOL_SIZE="10" #need to change this
MAX_POOL_SIZE="100" #need to change this
MANAGEMENT_USER="test" #need to change this
MANAGEMENT_PASS="test@1234" #need to change this
MANAGEMENT_IP="0.0.0.0" #need to change this
#running the command as a root user or sudo user and inside the /opt directory
if [ `id -u` -ne 0 ];then
	echo -e "Please run the script as root\n"
	exit
fi
if [ `pwd` != "/opt" ];then
	echo -e "[*] Changing Directory to opt\n"
	cd /opt
else
	echo -e "[+] Already on Dir:/opt\n"
fi

	
#updating system and installing packages
dnf update -y
dnf install wget unzip tar curl telnet lsof -y

download_java() {
	wget ${JAVA_DOWNLOAD_URL} -c /opt
}

install_java() {
	tar -xzvf OpenJDK21U-jdk_x64_linux_hotspot_${JAVA_VERSION_FILE}
	ln -s /opt/jdk-${JAVA_VERSION} /opt/java
	alternatives --install /usr/bin/java java /opt/java/bin/java 1
	alternatives --auto java
}

download_wildfly() {
	curl -L -O "${WILDFLY_DOWNLOAD_URL}" -o /opt/
}

extract_wildfly() {
	tar -xzvf wildfly-${WILDFLY_VERSION}.tar.gz
}
misc() {
	ln -s /opt/wildfly-${WILDFLY_VERSION} ${WILDFLY_HOME}
	groupadd -r wildfly
	useradd -r -g wildfly -d ${WILDFLY_HOME} -s /sbin/nologin wildfly
	mkdir /etc/wildfly
	cp /opt/wildfly/docs/contrib/scripts/systemd/wildfly.conf /etc/wildfly/
	cp /opt/wildfly/docs/contrib/scripts/systemd/wildfly.service /etc/systemd/system/
	cp /opt/wildfly/docs/contrib/scripts/systemd/launch.sh ${WILDFLY_HOME}/bin/
	#systemctl enable --now wildfly.service
	#systemctl start wildfly.service
	firewall-cmd --add-port=8080/tcp --permanent
	firewall-cmd --add-port=9990/tcp --permanent
	firewall-cmd --add-service=http --permanent
	firewall-cmd --add-service=https --permanent
	firewall-cmd --reload
	chown -R wildfly:wildfly /opt/wildfly-${WILDFLY_VERSION}
	systemctl enable --now wildfly.service
	#${WILDFLY_HOME}/bin/user-add.sh -u ${MANAGEMENT_USER} -p ${MANAGEMENT_PASS} -s
	sed -i "s/\(jboss.bind.address.management:\)[^}]*\}/\1${MANAGEMENT_IP}}/" "${WILDFLY_HOME}/standalone/configuration/standalone.xml"

}

download_jdbc() {
	wget ${SQL_DRIVER_URL}
}

setup_jdbc() {
	systemctl stop wildfly;sleep 10s
	systemctl start wildfly;sleep 10s
	${WILDFLY_HOME}/bin/user-add.sh -u ${MANAGEMENT_USER} -p ${MANAGEMENT_PASS} -s
	JDBC="/opt/mssql-jdbc-${SQL_DRIVER_VERSION}.jre11.jar"
	#Add the driver as a module
	${WILDFLY_HOME}/bin/jboss-cli.sh --connect --command="module add --name=com.microsoft.sqlserver --resources=${JDBC} --dependencies=javax.api,javax.transaction.api"

	#Register the jdbc driver in wildfly
	${WILDFLY_HOME}/bin/jboss-cli.sh --connect --command="/subsystem=datasources/jdbc-driver=sqlserver:add(driver-name=sqlserver,driver-module-name=com.microsoft.sqlserver,driver-class-name=com.microsoft.sqlserver.jdbc.SQLServerDriver)"
}

setup_database_source() {
	${WILDFLY_HOME}/bin/jboss-cli.sh --connect --command="/subsystem=datasources/data-source=${DATASOURCE_NAME}:add(jndi-name=java:/jboss/datasources/${DATASOURCE_NAME},driver-name=sqlserver,connection-url=\"jdbc:sqlserver://${DATABASE_IP}:${DATABASE_PORT};databaseName=${DATABASE_NAME};encrypt=true;trustServerCertificate=true;\",user-name=${DATABASE_USERNAME},password=<your-password>,min-pool-size=${MIN_POOL_SIZE},max-pool-size=${MAX_POOL_SIZE},enabled=true)"
}
download_java
install_java
download_wildfly
extract_wildfly
misc
download_jdbc
setup_jdbc
setup_database_source
```

maven setup: 
update-alternatives --install /usr/bin/mvn mvn /opt/apache-maven-3.8.2/bin/mvn 1
alternatives --auto mvn
