# WFv27Upragde&Masking

## Author Information

- **Author**: your-username
- **Email**: user@example.com
- **Date**: 1/6/2022
- **Last Revised**: 05/9/2023

## Purpose

This bash script automates the installation and configuration of **WildFly 27.0.1** along with **Java 17.0.7**. It registers the SQL Server JDBC driver as a JBoss module, utilizes Elytron for security, and configures relevant changes to the `standalone.xml` configuration file. The script is intended to be executed as the root user.

## Steps

### Variable Declaration Section:

- Defines various variables for script execution, including paths, IP addresses, user credentials, database information, and more.

### Backup Section:

- Removes existing WildFly symbolic links and directories.

### Complete Installation Function:

- Defines a function to perform the complete installation of WildFly.
- Unpacks the WildFly tarball and sets up symbolic links.
- Sets directory ownership and permissions.
- Starts and enables the WildFly service.

### PicketBox Function:

- Defines a function to configure PicketBox security.
- Encrypts the database password and sets up a data source.
- Adds security domains and assigns them to the data source.
- Sets data source attributes for connection validation.

### Elytron Function:

- Defines a function to configure Elytron security.
- Sets up a data source and creates a credential store.
- Adds a secret value to the credential store.
- Associates the credential store with the data source.
- Sets data source attributes for connection validation.

### Keys Function:

- Imports keys from a certificate and verifies the import.

### Main Script Execution:

- Checks if the WildFly tarball is present.
- Calls the complete installation function.
- Prompts the user to choose an encryption method (PicketBox or Elytron).
- Calls the corresponding security configuration function.
- Calls the keys function to import keys from a certificate.

### Changing Existing Password (Optional):

- Includes commented instructions for removing and changing an existing password.

## Note

- The script assumes familiarity with WildFly, Java, and the specific environment.
- It's crucial to handle sensitive information securely.
- This script contains interactions with system components and sensitive data. Handle with care and test in a controlled environment before production use.
- The script is tailored for specific purposes and might require adaptation for different environments or use cases.
