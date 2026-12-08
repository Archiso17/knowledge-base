# Tomcat Setup Scripts

```bash
#!/bin/bash

#A tomcat setup from scratch

###################Global Variables######################
JAVA_VERSION="21.0.6+7"
JAVA_VERSION_FILE="${JAVA_VERSION/+/_}.tar.gz"
JAVA_DOWNLOAD_URL="https://github.com/adoptium/temurin21-binaries/releases/download/jdk-${JAVA_VERSION}/OpenJDK21U-jdk_x64_linux_hotspot_${JAVA_VERSION_FILE}"

TOMCAT_VERSION="apache-tomcat-11.0.5"
TOMCAT_DOWNLOAD_URL="https://dlcdn.apache.org/tomcat/tomcat-11/v11.0.5/bin/${TOMCAT_VERSION}.tar.gz"
CATALINA_HOME=/opt/tomcat
##########################################################

if [ `id -u` -ne 0 ];then
	echo -e "\e[31mPlease run the script as root\e[0m\n"
	exit
fi

if [ `pwd` != "/opt" ];then
	echo -e "\e[32mChanging directory to /opt:\e[0m\n"
	cd /opt
else
	echo -e "\e[33mAlready on /opt\e[0m\n"
fi

update_package() {
	package=("wget" "vim" "unzip" "tar" "curl" "telnet" "lsof")
	echo -e "\e[1;31mUpdating and Installing package...\e[0m"
	dnf update
	for pkg in ${package[@]}
	do
		dnf install $pkg -y
	done
}

download_java() {
	echo -e "\e[1;31mDownloading java...\e[0m"
	wget ${JAVA_DOWNLOAD_URL} -c /opt
}

install_java() {
	echo -e "\e[1;31mInstalling java...\e[0m"
	tar -xzvf OpenJDK21U-jdk_x64_linux_hotspot_${JAVA_VERSION_FILE}
        ln -s /opt/jdk-${JAVA_VERSION} /opt/java
        alternatives --install /usr/bin/java java /opt/java/bin/java 1
        alternatives --auto java
}

download_tomcat() {
	echo -e "\e[1;31mDownloading tomcat...\e[0m"
	curl -L -O "${TOMCAT_DOWNLOAD_URL}" -o /opt/
}

install_tomcat() {
	echo -e "\e[1;31mInstalling Tomcat...\e[0m"
	tar -xzvf ${TOMCAT_VERSION}.tar.gz
	ln -s /opt/${TOMCAT_VERSION} /opt/tomcat
	groupadd -r tomcat
	useradd -r -g tomcat -d ${CATALINA_HOME} -s /sbin/nologin tomcat
	chown -R tomcat:tomcat "/opt/${TOMCAT_VERSION}"
	firewall-cmd --add-service=http --permanent
	firewall-cmd --add-service=https --permanent
	firewall-cmd --add-port=8080/tcp --permanent
	firewall-cmd --reload
	#tomcat.service files
	cat <<-EOF > tomcat.service
	[Unit]
	Description=Apache Tomcat Web Application Container
	After=syslog.target network.target
				
	[Service]
	Type=forking
	Environment=JAVA_HOME=/opt/java     
	Environment=CATALINA_PID=/opt/tomcat/temp/tomcat.pid
	Environment=CATALINA_HOME=/opt/tomcat
	Environment=CATALINA_BASE=/opt/tomcat
	Environment='CATALINA_OPTS=-Xms512M -Xmx4G -server -XX:+UseParallelGC'
	Environment='JAVA_OPTS=-Djava.awt.headless=true -Djava.security.egd=file:/dev/./urandom'
				
	ExecStart=/opt/tomcat/bin/startup.sh
	ExecStop=/bin/kill -15 $MAINPID
				
	User=tomcat
	Group=tomcat
	UMask=0007
	RestartSec=10
	Restart=always
				
	[Install]
	WantedBy=multi-user.target
	EOF
	mv tomcat.service /etc/systemd/system/tomcat.service
	systemctl daemon-reload
	systemctl enable --now tomcat.service
	systemctl start tomcat
}

update_package
download_java
install_java
download_tomcat
install_tomcat

```
