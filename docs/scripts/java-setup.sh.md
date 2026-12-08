# Java Setup.Sh

```bash

#!/bin/bash

#!/bin/bash

set -euo pipefail

err() { echo -e "\033[1;31m[ERROR]\033[0m $1" >&2; exit 1; }
info() { echo -e "\033[1;32m[INFO]\033[0m $1";}
# Java Setup.Sh
JAVA_VERSION=17
OS="$(uname -s | tr '[:upper:]' '[:lower:]')"
ARCH="$(uname -m | sed "s/x86_64/x64/")"
IMAGE_TYPE="jdk"

# --- Preflight check ---
run_preflight_checks() {
	if $EUID -ne 0; then
		err "This script must be run as root. Please use sudo or switch to the root user."
	fi
	# --- Command Check ---
	REQUIRED_CMDS=(curl wget tar unzip)
	MISSING_CMDS=()
	for cmd in "${REQUIRED_CMDS[@]}";do
		command -v "${cmd}" > /dev/null 2>&1 || MISSING_CMDS+=("${cmd}")
	done
	[[ ${#MISSING_CMDS[@]} -ne 0 ]] && err "Misisng commands: ${MISSING_CMDS[*]}"
	info "All required commands are present(${REQUIRED_CMDS[*]})"
	info "Checking Interet Connection."
	if ! ping -c 4 8.8.8.8 > /dev/null 2>&1;then
		err "Please check your internet, and try again..."
	fi

}
# --- Install Java ---
install_java() {
	info "Starting Download and installtion of java${JAVA_VERSION}"
	ORIG_DIR=$(pwd)
	TMP_DIR=$(mktemp -d) || err "Failed to create temp dir."
	cd "${TMP_DIR}" || err "Failed to enter temp dir."
	info "Downloaing Java ${JAVA_VERSION} LTS..."
	curl -L -o "java${JAVA_VERSION}.tar.gz" "https://api.adoptium.net/v3/binary/latest/${JAVA_VERSION}/ga/${OS}/${ARCH}/${IMAGE_TYPE}/hotspot/normal/eclipse"
	DEST_DIR="/opt"
	cp "java${JAVA_VERSION}.tar.gz" "${DEST_DIR}" || err "Failed to copy archieve file."
	cd "${DEST_DIR}" || err "Failed to enter opt dir."
	tar -xzvf "java${JAVA_VERSION}.tar.gz" > /dev/null || err "Failed to extract archieve file." 
	rm -rf "java${JAVA_VERSION}.tar.gz" || err "Unable to remove, file not found."
	ln -s "${DEST_DIR}"/jdk* "${DEST_DIR}"/java || err "Unable to create symbolic link."
	alternatives --install /usr/bin/java java /opt/java/bin/java 1
	alternatives --auto java
	info "Java ${JAVA_VERSION} lts has been successfully install"
	info "$(java --version)"

}

# --- Uninstall Java ---
uninstall_java() {
	info "Removing java..."
	alternatives --remove java /opt/java/bin/java
	rm -rf /opt/java 
	rm -rf /opt/jdk*
	info "Java has been removed successfully from the system"
}

# --- Upgrade Java ---
upgrade_java() {

	uninstall_java
	install_java
}

# --- Main Logic ---
main() {
	run_preflight_checks

	echo "Please choose an option:"
	echo "1. Install Java"
	echo "2. Uninstall Java"
	echo "3. Upgrade Java"
	read -p "Enter your choice [1-3]: " choice

	case "${choice}" in
		1)
			install_java
			;;
		2)
			uninstall_java
			;;
		3)
			upgrade_java
			;;
		*)
			err "Invalid choice. pLease run the script again and select a number between 1 and 3."
			;;
	esac
}

main "$@"

```
