# Bash Script Documentation: Upgrading Nginx to Version 1.22.0 with Backup

## Author Information

- **Author**: your-username
- **Email**: user@example.com
- **Contact Number**: 9864834444
- **Created Date**: 09/21/2022

## Purpose

This bash script automates the process of **upgrading an existing Nginx installation to version 1.22.0**. It takes a backup of the current Nginx configuration, stops the existing Nginx service, performs the upgrade, and then applies the previous configuration.

## Steps

### Backup and Stop Nginx:

- Stops the Nginx service.
- Creates a compressed backup of the existing Nginx configuration.
- Moves the original Nginx configuration to a temporary directory.
- Removes the systemd service file for Nginx.

### Upgrade Nginx Version:

- Creates a directory for the Nginx installation.
- Downloads and extracts Nginx source code and the `headers-more-nginx-module`.
- Downloads and extracts dependencies: PCRE, zlib, and OpenSSL.
- Removes downloaded `.tar.gz` files.
- Navigates to the Nginx source directory.
- Copies the NGINX manual page and compresses it.
- Configures, compiles, and installs Nginx with specified options and modules.
- Creates a symbolic link for the modules directory.

### Final Setup and System Integration:

- Creates the `'nginx'` system user and group.
- Checks syntax and potential errors in the Nginx configuration.
- Creates a systemd service file for Nginx.
- Reloads the systemd daemon.
- Starts and enables the Nginx service.
- Checks Nginx syntax and version.

### Copy Previous Configuration:

- If a backup of the previous Nginx configuration exists, it is restored.
- Copies the saved configuration back to its original location.

## Note

- This script assumes an **existing Nginx installation** and **CentOS-based environment**.
- Review the paths, versions, and module names to ensure compatibility.
- Test the script in a controlled environment before using it in production.
- The script performs **system-level operations** and should be used with caution.
