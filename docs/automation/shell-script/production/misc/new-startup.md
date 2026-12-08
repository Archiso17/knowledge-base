# Bash Script Documentation: Assigning IP Address Based on Environment and Hostname

## Author Information

- **Author**: your-username
- **Email**: user@example.com
- **Contact**: 9864834444
- **Created Date**: 09/15/2022

## Purpose

The purpose of this bash script is to **automate the assignment of IP addresses** based on the environment and hostname available. This script is designed to be run on **Linux systems** and interacts with the **NetworkManager service** to configure network settings, hostname, and user accounts.

## Variables

- `Interface_Name`: Holds the name of the network interface.
- **Color Codes**:
    - `GREEN`: Green color code for output formatting.
    - `RED`: Red color code for output formatting.
    - `RED_BLINK`: Red blinking color code for output formatting.
    - `GREEN_BLINK`: Green blinking color code for output formatting.
    - `GREEN_WORD`: Green color code for specific text formatting.
    - `RESET`: Reset color code for resetting output formatting.
- `SUBNET`: Subnet size for the IP addresses.
- `DNS`: DNS server addresses.
- `CSVFILE`: Path to the CSV file containing VM information.
- `password`: Default password for application users.

## Functions

- `array_add()`: Retrieves information from the CSV file and populates arrays for hostname and IP address.
- `host_name_verify()`: Verifies the entered VM name against the list of allowed hostnames.
- `network()`: Configures network settings based on the selected environment.
- `core()`: Iterates through the hostname array, validates IP availability, and triggers network configuration.
- `environment()`: Prompts the user to select an environment, validates the input, and triggers the IP assignment process.

## Usage

- The script is designed to be executed in a **terminal on a Linux system**.
- It prompts the user to select an environment and then enter the VM name.
- The script validates the VM name, checks IP availability, and configures the network accordingly.
- After IP assignment, the script **restarts the NetworkManager service** and **reboots the system**.

## Note

- This script interacts with system services and performs network configuration. It should be **reviewed, tested, and used with caution** in a controlled environment.
- **User passwords are generated randomly** and recorded in a log file. Ensure proper security measures are in place to protect these passwords.
