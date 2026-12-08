# Bash Script Documentation: Log Rotation and Archiving

## Purpose

The purpose of this bash script is to facilitate log rotation and archiving on a syslog server. It is designed to be triggered by a cron job and performs log archiving for both Linux servers and network devices. The script aims to manage log files efficiently by compressing and organizing them based on specific conditions.

## Script Structure

The script is structured as follows:

### Variables

- `current_year`: Holds the current year in YYYY format.
- `current_month`: Holds the full name of the current month (e.g., "January").
- `current_day`: Holds the current day of the month.
- `current_month_devices`: Holds the current month as a two-digit number (e.g., "01" for January).
- `previous_month_devices`: Holds the previous month as a two-digit number.
- `previous_year`: Holds the previous year in YYYY format.
- `previous_month`: Holds the full name of the previous month.

### Paths

- `LinuxVMPath`: Points to the directory for storing Linux server log backups.
- `NetworkDevicePath`: Points to the directory for storing network device log backups.

## Log Archiving of Linux Servers

This section contains conditions to perform log archiving for Linux server logs.

- If the current day is the first day of the month:
    - It identifies directories with the name of the previous month within the `LinuxVMPath`.
    - For each directory found, it creates a compressed archive with a ".tar.gz" extension containing the log files from that directory.
    - The original directory is then removed.

- If the current year is greater than the previous year, and the current month is January, and the current day is the first day of the month:
    - It identifies directories with the name of the previous year within both `LinuxVMPath` and `NetworkDevicePath`.
    - For each directory found, it creates a compressed archive with a ".tar.gz" extension containing the log files from that directory.
    - The original directories are then removed.

## Log Archiving of Network Devices

This section contains conditions to perform log archiving for network device logs.

- If the current day is the first day of the month:
    - It identifies log files from the previous month for each network device directory within the `NetworkDevicePath`.
    - For each device directory, it creates a subdirectory structure: `current_year/previous_month`, where log files will be organized.
    - Log files are then moved into their respective subdirectories.
    - The log files within each device directory are compressed into a ".tar.gz" archive in the corresponding `current_year/previous_month` subdirectory.
    - The original subdirectory containing the logs is removed.

## Usage

The script is designed to be run as a cron job on a syslog server. It performs automated log rotation and archiving based on the specified conditions for both Linux server logs and network device logs.

## Note

- This script assumes a specific directory structure for log backups on the server.
- It is crucial to review and test the script in a controlled environment before deploying it in a production setting.
