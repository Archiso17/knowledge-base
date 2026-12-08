# UserExpirationMail

<div style="background-color: #f2f2f2; padding: 20px; border-radius: 10px;">

## <span style="color: #0056b3;">PowerShell Script Documentation: Password Expiry Email Notification</span>

### Purpose

This PowerShell script automates the process of sending email notifications to users whose domain passwords are about to expire. The script checks for users whose passwords will expire within a specified number of days and sends them a notification email.

### Steps

<details>
<summary><span style="color: #0056b3;">Variables and Configuration:</span></summary>

- Defines variables such as the SMTP host, sender email address, password expiration threshold, and directory path for logs and credential storage.

</details>

<details>
<summary><span style="color: #0056b3;">Check and Create Directory:</span></summary>

- Checks if the specified directory for logs and credential storage exists.
- If the directory doesn't exist, it attempts to create it.
- Logs any errors related to directory creation.

</details>

<details>
<summary><span style="color: #0056b3;">Credential Management:</span></summary>

- Checks if a credential object file exists.
- If not, it prompts the user to enter Office 365 credentials, exports the credential object, and saves it in the specified location.

</details>

<details>
<summary><span style="color: #0056b3;">Getting Users:</span></summary>

- Retrieves users from Active Directory who meet certain criteria:
    - Enabled
    - Password never expires
    - Password is not expired
    - Password was last set before the specified number of days ago

</details>

<details>
<summary><span style="color: #0056b3;">Email Notification:</span></summary>

- Iterates through each user and constructs an email notification with relevant details.
- Sends the email using the specified SMTP host, sender email address, and stored Office 365 credentials.
- Logs success or errors related to email sending.

</details>

### Note

- The script demonstrates how to automate sending password expiry email notifications to users.
- It utilizes Active Directory module cmdlets for user retrieval and sends emails using the .NET System.Net.Mail.SmtpClient class.
- Office 365 credentials are saved in a secure manner using the Export-CliXml cmdlet and later imported using Import-CliXml.
- Ensure you have the required permissions to access Active Directory and send emails.
- The script serves as a template and may need adjustments to fit your environment, security policies, and email server settings.
- Test the script in a controlled environment before using it in production.
- Errors are logged to a log file for reference.
- Always prioritize security and handle credentials and sensitive information with care.

</div>
