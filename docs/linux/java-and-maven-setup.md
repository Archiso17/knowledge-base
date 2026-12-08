# Java And Maven Setup

```bash

#!/bin/bash

###################Global Variables######################
JAVA_VERSION="11.0.27+6"
JAVA_INITIAL_VERSION="11"
JAVA_VERSION_FILE="${JAVA_VERSION/+/_}.tar.gz"
JAVA_DOWNLOAD_URL="https://github.com/adoptium/temurin${JAVA_INITIAL_VERSION}-binaries/releases/download/jdk-${JAVA_VERSION}/OpenJDK${JAVA_INITIAL_VERSION}U-jdk_x64_linux_hotspot_${JAVA_VERSION_FILE}"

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
	tar -xzvf OpenJDK${JAVA_INITIAL_VERSION}U-jdk_x64_linux_hotspot_${JAVA_VERSION_FILE}
        ln -s /opt/jdk-${JAVA_VERSION} /opt/java
        alternatives --install /usr/bin/java java /opt/java/bin/java 1
        alternatives --auto java
}
do_it(){
update_package
download_java
install_java
}

do_it
```
