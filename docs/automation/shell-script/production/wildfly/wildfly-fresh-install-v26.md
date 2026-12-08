# Bash Script Documentation: WildFly-20.0.1 Installation

## Author Information

- **Author**: your-username
- **Email**: user@example.com
- **Date**: 1/6/2022
- **Revised**: 10/20/2022

## Purpose

This bash script automates the installation of **WildFly 20.0.1**. The script is designed to be run as the root user and is intended to simplify the process of setting up WildFly on a system.

## Steps

### Variable Declaration Section:

- Defines various variables used throughout the script, such as the WildFly version, installation directory, and more.

### Complete Installation Function:

- Defines a function to perform the complete installation of WildFly.
- Moves the unpacked contents of the WildFly directory to the installation directory.
- Creates a systemd configuration for WildFly.
- Sets permissions and ownership for WildFly directories and files.
- Starts and enables the WildFly service.
- Sets up firewall rules for WildFly ports (8080 and 9990).

### Tar Not Present Function:

- Defines a function to handle scenarios when the WildFly tarball is not present locally.
- Calculates MD5 hashes of the online tarball and the downloaded file to ensure download integrity.
- Downloads the WildFly tarball and verifies its integrity before proceeding with the installation.

### Main Script Execution:

- Creates a symbolic link to the Java executable.
- Creates the `'wildfly'` group and adds a `'wildfly'` user to it.
- Checks if the WildFly tarball is present locally.
    - If present, the script proceeds with the installation using the local tarball.
    - If not present, the script downloads the tarball using the `'tar_not_present'` function.
- Removes temporary files.

## Note

- The script assumes that **Oracle Java 17** has been installed and configured beforehand.
- The script handles the download and installation of WildFly 20.0.1.
- As the script modifies system configurations and requires root privileges, use it with caution and in a controlled environment.
- It's important to verify the integrity of downloaded files using checksums, especially when handling software downloads.
- The script contains interactions with system components and the filesystem. Make sure to test it thoroughly in a safe environment before using it in production.
- The script is tailored for specific purposes and might require adaptation for different environments or use cases.
