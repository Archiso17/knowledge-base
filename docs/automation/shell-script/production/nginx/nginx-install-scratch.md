# Bash Script Documentation: Building and Installing Nginx with Modules

## Purpose

This bash script automates the process of **building and installing Nginx with various modules** on a CentOS-based system. The script first updates the system and installs necessary packages, then downloads, configures, and compiles Nginx along with specified modules.

## Steps

### Update System and Install Packages:

- Checks for updates and installs updates if available.
- Installs `'Development Tools'`, `'vim'`, and other required packages.

### Download and Prepare Nginx and Modules:

- Installs additional packages required for building Nginx.
- Downloads Nginx source code (**version 1.22.0**).
- Clones the `'headers-more-nginx-module'` from GitHub.
- Downloads and extracts PCRE, zlib, and OpenSSL sources.

### Configure and Compile Nginx:

- Configures Nginx with various options, including paths and modules.
- Compiles Nginx.

### Final Setup and System Integration:

- Creates a symbolic link to the Nginx modules directory.
- Creates a system user `'nginx'` for running Nginx.
- Creates a cache directory for Nginx.
- Checks if the Nginx service is enabled.
- Reloads systemd daemon.
- Starts the Nginx service.

## Note

- This script is designed to be executed on a **CentOS-based system**.
- It performs system-level operations and should be used with caution.
- Verify the paths, versions, and module names to ensure compatibility.
- **Testing in a controlled environment before production use is recommended**.
