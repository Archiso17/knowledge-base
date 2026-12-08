# Bash Script Documentation: Installing Nginx Version 22 with Modules

## Author Information

- **Author**: your-username
- **Email**: user@example.com
- **Contact Number**: 9864834444
- **Created Date**: 09/20/2022
- **Revised**: 10/21/2022

## Purpose

This bash script automates the process of **installing Nginx version 22 with specified modules** on a CentOS-based system. The script takes care of package installation, directory setup, configuration, and service integration.

## Steps

### Create NGINX User and Group:

- Creates the `'nginx'` group.
- Creates a system user named `'nginx'` with the `'nologin'` shell.

### Download and Prepare Nginx and Modules:

- Extracts the Nginx source code tarball to a specified directory.
- Sets the `DOWNLOAD_DIR` variable to the directory where the files are extracted.

### Install RPM Packages and Dependencies:

- Installs RPM packages using a loop and ignores dependencies.

### Configure and Compile Nginx:

- Copies NGINX manual page to `/usr/share/man/man8` and compresses it.
- Creates a symbolic link for OpenSSL dependencies.
- Moves modules and required files to appropriate directories.
- Configures and compiles Nginx with specified options and modules.

### Final Setup and System Integration:

- Creates a symbolic link for the modules directory.
- Creates a systemd service file for Nginx.
- Allows HTTP and HTTPS services through the firewall.
- Reloads systemd daemon.
- Starts and enables the Nginx service.

### Clean Up:

- Removes downloaded Nginx package files.
- Creates a directory for serving HTML content.

## Note

- This script assumes a **CentOS-based environment**.
- Carefully review the paths, versions, and module names to ensure compatibility.
- Consider **testing the script in a controlled environment** before using it in production.
- The script performs **system-level operations** and should be used with caution.
