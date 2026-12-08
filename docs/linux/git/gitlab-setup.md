
Okay, here is a comprehensive Markdown file detailing the GitLab setup process as shown and described in the video. It includes explanations, commands, configuration changes, and context provided by Jay and PJ.

```markdown
# Setting Up a Self-Hosted GitLab Server on Linode (Ubuntu 22.04)

This guide provides step-by-step instructions for installing and configuring GitLab Community Edition (CE) on a Linode instance running Ubuntu 22.04 LTS, based on the tutorial presented by Jay LaCroix on Learn Linux TV, with contributions from PJ (GitLab Education Evangelist).

**Video Context:**

*   **Goal:** Learn Linux by setting up a practical, useful project: a self-hosted GitLab server.
*   **GitLab Overview:** GitLab is a comprehensive DevOps platform, built around Git version control. It's more than just a Git front-end, offering features for collaboration, CI/CD, software delivery, and more. It's open core and used by projects like GNOME.
*   **Collaboration:** This tutorial resulted from a collaboration between Jay LaCroix (Learn Linux TV) and PJ (GitLab Education Evangelist) after meeting at the SCALE conference.
*   **Sponsor:** This tutorial is sponsored by Linode (Akamai Cloud Computing), a cloud provider with a strong focus on Linux.

---

## Prerequisites

Before you begin the GitLab installation, ensure you have the following:

1.  **A Linux Server Instance:**
    *   The video uses **Ubuntu 22.04 LTS**. It's recommended to use the same for consistency.
    *   The video demonstrates setup on **Linode**, but the GitLab installation commands themselves are distribution-specific (Ubuntu/Debian in this case), not cloud-provider-specific. You can use another cloud provider or even physical hardware.
    *   **Hardware Requirements (Minimum Recommended by GitLab):**
        *   **CPU:** 4 cores (supports up to 500 users)
        *   **RAM:** 4 GB RAM (supports up to 500 users)
        *   *(Jay's instance in the video: 4 CPU Cores, 8 GB RAM, 160 GB Storage)*
    *   **Physical Hardware Note:** If using physical hardware, you will need to configure port forwarding on your router/firewall to make GitLab accessible externally (ports 80 for HTTP, 443 for HTTPS). This is outside the scope of this guide.

2.  **Basic Server Setup:**
    *   Ensure your server is up-to-date: `sudo apt update && sudo apt upgrade -y`
    *   Create a non-root user with `sudo` privileges.
    *   Harden SSH access (e.g., disable root login, use SSH keys).
    *   *(Jay references a separate video covering these initial server setup steps. You should perform these basic security measures before proceeding.)*

3.  **Domain Name:**
    *   A registered domain name (e.g., `yourdomain.com`) or subdomain (e.g., `gitlab.yourdomain.com`) that you control.
    *   Configure the DNS 'A' record for your chosen domain/subdomain to point to the **public IP address** of your Linux server instance.
    *   **Important:** Do this *beforehand* to allow time for DNS propagation (can take minutes to hours).
    *   *(Jay uses Hover as his registrar, but any registrar works.)*

4.  **SSH Access:** You need to be able to connect to your server via SSH using a terminal.

---

## GitLab Installation and Configuration

### Step 1: Connect to Your Server

Use SSH to log into your prepared server instance with your non-root sudo user. Replace `your_username` and `your_server_domain_or_ip` accordingly.

```bash
ssh your_username@your_server_domain_or_ip
```

If connecting for the first time, accept the host key fingerprint when prompted.

### Step 2: Add the Official GitLab Repository

GitLab provides a script to easily add their official package repository to your system. This ensures you get trusted packages directly from GitLab.

```bash
curl -s https://packages.gitlab.com/install/repositories/gitlab/gitlab-ce/script.deb.sh | sudo bash
```

This command downloads the script using `curl` and pipes it directly into `sudo bash` to execute it with root privileges. The script detects your OS (Ubuntu/Jammy), adds the necessary GPG key, and configures the APT repository source file.

### Step 3: Install GitLab Community Edition (CE)

Now that the repository is configured, install the GitLab CE package using `apt`.

```bash
sudo apt update # Recommended to refresh package list after adding a repo
sudo apt install gitlab-ce
```

This command downloads and installs the `gitlab-ce` package and its dependencies. This step can take some time as the package is quite large (over 1 GB).

### Step 4: Configure the External URL (Initial HTTP Setup)

GitLab needs to know the URL at which it will be accessed.

1.  Open the main GitLab configuration file using a text editor (like `nano` or `vim`) with `sudo`:
    ```bash
    sudo nano /etc/gitlab/gitlab.rb
    ```
2.  Find the `external_url` line. It will likely look like this (commented out or with a placeholder):
    ```ruby
    # external_url 'http://gitlab.example.com'
    ```
3.  **Uncomment** the line (remove the leading `#` if present) and change the placeholder URL to your actual domain name. **Use `http` for now.**
    ```ruby
    external_url 'http://gitlab.yourdomain.com'
    ```
    *(Replace `gitlab.yourdomain.com` with the domain or subdomain you configured in the prerequisites.)*
4.  Save the file and exit the editor (In `nano`: `Ctrl+O`, `Enter`, `Ctrl+X`).

### Step 5: Run Initial GitLab Reconfiguration

Apply the configuration changes you just made. This command reads the `/etc/gitlab/gitlab.rb` file and configures all the underlying services (Nginx, PostgreSQL, Redis, etc.).

```bash
sudo gitlab-ctl reconfigure
```

**This command takes several minutes to complete.** It will output a lot of information as it sets up various components. Wait for it to finish without interruption.

### Step 6: Retrieve the Initial Root Password

GitLab generates a temporary password for the initial `root` administrator account. You need this to log in for the first time.

Retrieve the password by displaying the contents of this file:

```bash
sudo cat /etc/gitlab/initial_root_password
```

The output will show the password. **Copy this password securely.**

> **Note:** This file (`/etc/gitlab/initial_root_password`) is automatically deleted after 24 hours or after the first `gitlab-ctl reconfigure` run *after* you have changed the root password via the web UI. Make sure you copy the password *now*.

### Step 7: Log in to GitLab Web Interface

1.  Open your web browser and navigate to the `external_url` you configured in Step 4 (using **HTTP** for now):
    `http://gitlab.yourdomain.com`
2.  You should see the GitLab login page.
3.  Enter the username: `root`
4.  Paste the temporary password you retrieved in Step 6 into the password field.
5.  Click "Sign in".

You should now be logged into your GitLab instance! You will likely be prompted to change the root password immediately. It's highly recommended to do so.

### Step 8: Configure Let's Encrypt for HTTPS

Running GitLab over HTTP is insecure. Let's configure automatic SSL/TLS certificate generation using Let's Encrypt.

1.  Open the GitLab configuration file again:
    ```bash
    sudo nano /etc/gitlab/gitlab.rb
    ```
2.  Find the `external_url` line again. Change `http` to `https`:
    ```ruby
    external_url 'https://gitlab.yourdomain.com'
    ```
    *(Ensure this matches your domain.)*
3.  Find the "Let's Encrypt integration" section (you can search in `nano` with `Ctrl+W` and typing `letsencrypt`).
4.  **Enable Let's Encrypt:** Find the `letsencrypt['enable']` line, uncomment it (remove `#`), and set its value to `true`:
    ```ruby
    letsencrypt['enable'] = true
    ```
5.  **Set Contact Email:** Find the `letsencrypt['contact_emails']` line. Uncomment it and add your email address inside single quotes within the square brackets. Let's Encrypt uses this to send notifications (e.g., about certificate expiration).
    ```ruby
    letsencrypt['contact_emails'] = ['user@example.com']
    ```
    *(Replace `user@example.com` with your actual email address.)*
6.  **Enable Auto-Renewal (Recommended):** Find the `letsencrypt['auto_renew']` line. Ensure it is uncommented and set to `true`. This allows GitLab to automatically renew the certificate before it expires.
    ```ruby
    letsencrypt['auto_renew'] = true
    ```
    *(Optional: You can configure `auto_renew_hour`, `auto_renew_minute`, and `auto_renew_day_of_month` if you need renewals to happen during specific maintenance windows.)*
7.  Save the file and exit the editor (`Ctrl+O`, `Enter`, `Ctrl+X`).

### Step 9: Reconfigure GitLab for HTTPS

Apply the HTTPS and Let's Encrypt configuration changes.

```bash
sudo gitlab-ctl reconfigure
```

Again, **this command will take several minutes.** During this run, GitLab will attempt to contact Let's Encrypt, validate your domain ownership, and obtain an SSL/TLS certificate. Ensure your DNS is correctly pointing to your server and that ports 80 and 443 are open externally if you have a firewall.

### Step 10: Verify HTTPS Access

1.  Once the `reconfigure` command finishes, go back to your web browser.
2.  Refresh the page, or navigate to your GitLab URL using **HTTPS**:
    `https://gitlab.yourdomain.com`
3.  You should now see a padlock icon in the address bar, indicating a secure connection verified by Let's Encrypt.

---

## Optional Post-Installation Steps

### Disable Public Sign-ups

By default, anyone can register for an account on your GitLab instance. If you want a private instance:

1.  While logged in as `root`, click the main menu (hamburger icon top-left).
2.  Go to **Admin**.
3.  In the left sidebar, go to **Settings** -> **General**.
4.  Expand the **Sign-up restrictions** section.
5.  **Uncheck** the box for "Sign-up enabled".
6.  Scroll down and click **Save changes**.

*(Alternatively, the video showed clicking the "Deactivate" button on the warning banner that appears after the initial login)*

### Other Settings

Explore the Admin Area (**Menu** -> **Admin**) -> **Settings** for many other configuration options, such as:

*   **Appearance:** Customize logos and branding.
*   **Integrations:** Connect with other services.
*   **CI/CD:** Configure runners and pipeline settings.
*   **Repository:** Set repository storage limits and features.
*   **Reporting:** Configure usage reporting.
*   **Metrics and profiling:** Set up monitoring.
*   **Network:** Configure timeouts, proxies, etc.
*   **Preferences:** Set localization and other UI preferences.
*   **Application Settings -> General -> Account and limit:** Configure user session duration, rate limits, etc.
*   **Application Settings -> General -> Sign-in restrictions:** Configure password complexity, two-factor authentication (2FA) requirements, etc.

---

## Getting Involved with GitLab

GitLab is an open core project with a large community.

*   **Contribute to GitLab:** Learn how you can contribute code, documentation, translations, and more:
    `https://about.gitlab.com/community/contribute`
*   **GitLab for Open Source:** Qualifying open source projects can get free access to GitLab Ultimate features:
    `https://about.gitlab.com/solutions/open-source`
*   **GitLab for Education:** Accredited educational institutions can get free access to GitLab Ultimate for teaching, learning, or research:
    `https://about.gitlab.com/solutions/education`

---

Congratulations! You have successfully installed and configured your own self-hosted GitLab server with HTTPS enabled via Let's Encrypt.
```
