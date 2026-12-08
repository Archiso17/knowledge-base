# You might want to store the session cookie here

This section outlines ethical hacking scenarios designed to demonstrate the weaknesses and potential vulnerabilities present in the JWE Authentication Demo application. These scenarios will provide practical insights into how an attacker might exploit common flaws related to authentication, session management, and JWE implementation.

**Disclaimer**: These scenarios are for educational purposes only and should only be performed on systems you have explicit permission to test. Unauthorized access or attacks on any system are illegal and unethical.

## Scenario 1: Brute-Forcing Login Credentials

**Vulnerability Demonstrated**: API2:2023 - Broken Authentication (Weak Credential Management, No Rate Limiting)

**Description**: The application uses hardcoded user credentials and lacks any rate-limiting mechanism on the login endpoint. This makes it susceptible to brute-force attacks, where an attacker systematically tries various username/password combinations until a valid one is found.

**Tools Required**:
*   Web browser (for initial observation)
*   `curl` or a similar command-line HTTP client
*   A simple scripting language (e.g., Python, Bash) for automation

**Steps**:

1.  **Identify the Login Endpoint**: Observe the network requests made during a legitimate login attempt. The login endpoint is `http://17.0.0.5:8080/api/auth/login` (or `http://localhost:8080/api/auth/login` if using localhost).

2.  **Prepare a Wordlist**: Create a list of common usernames and passwords. For this demo, you know the valid credentials are `admin:admin123`, `user:user123`, `demo:demo123`. Your wordlist might include common passwords like `password`, `123456`, `test`, and then the actual demo passwords.

3.  **Automate Login Attempts**: Write a script to send automated POST requests to the login endpoint. For each request, include a different username and password from your wordlists in the JSON request body.

    *Example Python Script Snippet (conceptual)*:
    ```python
    import requests
    import json

    url = "http://17.0.0.5:8080/api/auth/login"
    headers = {"Content-Type": "application/json"}

    usernames = ["admin", "user", "testuser"]
    passwords = ["password", "123456", "admin123", "user123"]

    for user in usernames:
        for pwd in passwords:
            payload = {"username": user, "password": pwd}
            response = requests.post(url, headers=headers, data=json.dumps(payload))
            print(f"Attempting with {user}:{pwd} -> Status: {response.status_code}, Response: {response.json()}")
            if response.status_code == 200 and response.json().get("success"):
                print(f"[SUCCESS] Found valid credentials: {user}:{pwd}")
                # You might want to store the session cookie here
                exit()
    ```

4.  **Observe Responses**: Monitor the HTTP responses. A successful login will return a `200 OK` status with `"success": true` and a `Set-Cookie` header containing the `session_token`. Failed attempts will return `401 Unauthorized` with `"success": false`.

**Expected Outcome**:
*   The script will successfully identify the valid username/password combinations (`admin:admin123`, `user:user123`, `demo:demo123`).
*   There will be no delays or blocks imposed by the server, allowing an attacker to make an unlimited number of login attempts in a short period.
*   This demonstrates the critical need for robust password policies, account lockout mechanisms, and rate limiting on authentication endpoints to prevent credential stuffing and brute-force attacks.

## Scenario 2: JWE Token Replay Attack

**Vulnerability Demonstrated**: Limited Token Revocation (JWE Statelessness)

**Description**: While the application implements a logout mechanism that clears the cookie from the browser, the JWE token itself is stateless and valid until its expiration time (1 hour). If an attacker intercepts a valid JWE token, they can replay it to gain unauthorized access, even if the legitimate user has logged out.

**Tools Required**:
*   Web browser with developer tools (e.g., Chrome DevTools, Firefox Developer Tools)
*   `curl` or a similar command-line HTTP client

**Steps**:

1.  **Legitimate Login**: Log in to the application as `admin` (`admin123`) using the frontend. Ensure you are successfully logged in and on the dashboard.

2.  **Intercept the JWE Token**: Open your browser's developer tools (usually F12). Go to the 

Application tab -> Cookies. Locate the `session_token` cookie for `http://17.0.0.5:8080` (or `http://localhost:8080`). Copy the entire value of this cookie. This is your intercepted JWE token.

3.  **Legitimate Logout**: In your browser, click the "Logout" button in the application. This will clear the `session_token` cookie from your browser.

4.  **Attempt Replay Attack**: Now, try to access a protected endpoint using the intercepted JWE token. You can use `curl` for this.

    *Example `curl` command*:
    ```bash
    curl -v -b "session_token=<YOUR_INTERCEPTED_JWE_TOKEN>" http://17.0.0.5:8080/api/protected/dashboard
    ```
    Replace `<YOUR_INTERCEPTED_JWE_TOKEN>` with the actual JWE token you copied.

5.  **Observe Outcome**: Even though you logged out from the browser, the `curl` command (using the intercepted token) should successfully retrieve the dashboard data. This demonstrates that the server still considers the token valid until its expiration time, regardless of the user having logged out.

**Expected Outcome**:
*   The `curl` command with the intercepted JWE token will successfully access the protected dashboard endpoint, returning a `200 OK` status and the dashboard data.
*   This highlights the stateless nature of JWE tokens and the lack of a server-side immediate revocation mechanism. If a token is stolen, it remains valid until its expiration, even if the user changes their password or logs out.
*   **Mitigation**: For production systems, implementing a token blacklist/whitelist, short-lived access tokens with refresh tokens, or session management in a centralized store (e.g., Redis) is crucial to enable immediate token revocation.

## Scenario 3: Role Manipulation (Attempted)

**Vulnerability Demonstrated**: JWE Confidentiality (and its strength)

**Description**: This scenario attempts to demonstrate if an attacker can modify their role within the JWE token to gain unauthorized privileges (e.g., changing `USER` to `ADMIN`). Since JWE tokens are encrypted, this attack should ideally fail, proving the confidentiality aspect of JWE.

**Tools Required**:
*   Web browser with developer tools
*   A JWE/JWT manipulation tool (e.g., Burp Suite, online JWT/JWE debugger like `jwt.io` or `gchq.github.io/CyberChef`)

**Steps**:

1.  **Legitimate Login as User**: Log in to the application as `user` (`user123`).

2.  **Intercept the JWE Token**: Copy the `session_token` cookie value as done in Scenario 2.

3.  **Attempt to Decrypt/Modify the JWE Token**: Paste the JWE token into a JWE/JWT manipulation tool. Attempt to decrypt it. You will notice that without the correct secret key (which is randomly generated on the server and not exposed), the tool will be unable to decrypt the payload.

    *   **Note**: If you were to somehow obtain the secret key (e.g., from a compromised server or by reverse-engineering), you *could* decrypt, modify the role claim (e.g., change `"role":"USER"` to `"role":"ADMIN"`), re-encrypt the token, and then attempt to use it. However, in a properly secured system, this key should never be exposed.

4.  **Attempt to Access Admin Panel**: Even without successfully modifying the token, try to directly access the admin panel URL in your browser while logged in as a regular user:

    ```
    http://17.0.0.5:3000/admin
    ```

**Expected Outcome**:
*   When attempting to decrypt the JWE token without the secret key, the JWE/JWT manipulation tool will fail to decrypt the payload, confirming the confidentiality provided by JWE.
*   When accessing `http://17.0.0.5:3000/admin` as a `USER`, the frontend will likely redirect you or display an access denied message, and the backend will return a `403 Forbidden` error (as seen in the browser console/network tab) because the server-side validation correctly identifies your role as `USER` from the *encrypted* token.
*   This scenario demonstrates that JWE effectively protects the confidentiality of the claims, making direct client-side manipulation of roles (or other sensitive claims) impossible without compromising the server-side secret key. This is a key strength of JWE over JWT for sensitive data.

## Scenario 4: Insecure Direct Object Reference (IDOR) - Not Applicable (Due to JWE)

**Vulnerability Demonstrated**: Absence of BOLA due to JWE (and proper implementation)

**Description**: Broken Object Level Authorization (BOLA) is a common API vulnerability (API1:2023). It occurs when an API endpoint accepts an object identifier and fails to validate if the user is authorized to access that specific object. In a typical JWT scenario, if a user ID was in the JWT payload, an attacker might try to change it to another user's ID. However, in this JWE demo application, the user ID (subject) and other claims are *encrypted* within the JWE token. The backend extracts these claims after decryption and uses them for authorization.

**Why it's (mostly) not applicable here**:
*   The application does not expose object IDs directly in the URL or request body that are then used for data retrieval without proper authorization checks. All user-specific data retrieval (e.g., dashboard, profile) relies on the claims *within the encrypted JWE token*.
*   Since the JWE token is encrypted, an attacker cannot simply modify the `subject` or `email` claim within the token to impersonate another user without knowing the server's secret key.

**Ethical Hacking Steps (Conceptual, if it were vulnerable)**:
*   If the application had an endpoint like `/api/users/{userId}/profile` and the `userId` was taken directly from the URL path without checking if the authenticated user (from the JWE) was authorized to view *that specific* `userId`'s profile, then it would be vulnerable to IDOR. However, the current demo application fetches profile data based on the `subject` claim *from the decrypted JWE*, which is inherently tied to the authenticated user.

**Expected Outcome**:
*   Attempts to manipulate object IDs in URLs (if such endpoints existed) would likely fail or result in access denied, as the backend relies on the encrypted and validated claims from the JWE token for authorization, not directly on user-supplied IDs in the path.
*   This highlights that JWE, when properly implemented, can help mitigate certain types of IDOR by protecting the integrity and confidentiality of the user context.

## Scenario 5: Security Misconfiguration (Key Management) - Manual Observation

**Vulnerability Demonstrated**: Ephemeral JWE Secret Key

**Description**: The `JweService` in the backend generates a new random AES 128-bit secret key every time the Spring Boot application starts. This means that any previously issued JWE tokens become invalid upon a backend restart because the decryption key has changed.

**Tools Required**:
*   Web browser
*   Access to the backend server console/logs

**Steps**:

1.  **Legitimate Login**: Log in to the application as any user (e.g., `admin`). Verify you are on the dashboard.

2.  **Observe JWE Secret Key**: In the backend server console (where you ran `mvn spring-boot:run`), you will see a line similar to:
    ```
    Generated JWE secret key: <BASE64_ENCODED_KEY>==
    ```
    Note this key.

3.  **Restart Backend Server**: Stop the backend server (e.g., by pressing `Ctrl+C` in the terminal where it's running, or using `./stop-servers.sh`). Then restart it (`./start-servers.sh` or `mvn spring-boot:run` in the backend directory).

4.  **Observe New JWE Secret Key**: After restarting, you will see a *new* `Generated JWE secret key` in the console. This key will be different from the previous one.

5.  **Attempt to Access Protected Resource from Browser**: Without logging in again, try to refresh the dashboard page in your browser or navigate to `/admin` (if you were admin). You will be redirected to the login page or see an 

access denied message. This is because the `session_token` cookie in your browser was encrypted with the *old* secret key, and the new backend instance cannot decrypt it.

**Expected Outcome**:
*   The backend server will generate a new, different JWE secret key upon restart.
*   The existing `session_token` cookie in the browser will become invalid, leading to the user being logged out or denied access to protected resources.
*   This demonstrates a critical operational security weakness: the lack of a persistent and securely managed JWE secret key. In a production environment, the key must be consistent across restarts and potentially across multiple instances of the application. This highlights the importance of proper key management (e.g., using a Key Management System - KMS, or environment variables for a consistent key) and a robust key rotation strategy.

## Scenario 6: Information Disclosure (Error Handling) - Manual Observation

**Vulnerability Demonstrated**: API8:2023 - Security Misconfiguration (Improper Error Handling)

**Description**: While the demo application attempts to provide generic error messages, in a real-world scenario, improper error handling can lead to sensitive information disclosure (e.g., stack traces, database errors, internal system details) that can aid an attacker in understanding the system and planning further attacks.

**Tools Required**:
*   Web browser with developer tools (Console and Network tabs)

**Steps**:

1.  **Trigger an Error**: Attempt to trigger an unexpected error in the backend. This might involve:
    *   Sending malformed requests to endpoints.
    *   Accessing non-existent API endpoints.
    *   Providing invalid data types in request bodies.
    *   Forcing an internal server error (e.g., if you were to temporarily modify the backend code to throw an exception).

2.  **Observe Error Responses**: Check the HTTP response body and the browser console for any detailed error messages, stack traces, or internal server information.

**Expected Outcome**:
*   Ideally, the application should return generic error messages (e.g., "Internal Server Error") without revealing sensitive details. However, if the application is misconfigured, you might observe:
    *   Full Java stack traces in the response body or logs.
    *   Specific database error messages.
    *   Internal file paths or configuration details.
*   This scenario emphasizes the importance of robust and generic error handling to prevent information leakage that could be used for reconnaissance by attackers.

## Scenario 7: Lack of HTTPS Enforcement - Manual Observation

**Vulnerability Demonstrated**: Data in Transit Exposure

**Description**: The application currently runs over HTTP. This means all communication between the frontend and backend, including the JWE token (even though encrypted), is transmitted in plaintext over the network. This makes it vulnerable to eavesdropping and Man-in-the-Middle (MitM) attacks.

**Tools Required**:
*   Network packet analyzer (e.g., Wireshark)
*   Web browser

**Steps**:

1.  **Start Packet Analyzer**: Start Wireshark (or a similar tool) on your local machine, capturing traffic on the network interface used for communication with `17.0.0.5` (or `localhost`).

2.  **Perform Login**: Log in to the JWE Authentication Demo application via `http://17.0.0.5:3000`.

3.  **Observe Traffic**: In Wireshark, filter for HTTP traffic to `17.0.0.5:8080`. Look for the login request and the subsequent responses.

4.  **Inspect JWE Token**: You will be able to see the `Set-Cookie` header containing the `session_token` (the JWE token) in clear text within the HTTP response. You can also see the token being sent in subsequent requests.

**Expected Outcome**:
*   The JWE token, despite being encrypted, will be visible in plaintext within the network traffic. An attacker performing a passive eavesdropping attack could intercept this token.
*   While the *contents* of the JWE token remain encrypted (and thus unreadable without the secret key), the token itself is exposed. This exposure increases the risk of replay attacks if the token is intercepted.
*   This scenario critically demonstrates the absolute necessity of using HTTPS in production environments to encrypt all traffic in transit, protecting sensitive information like session tokens from network eavesdropping. The `Secure` flag on cookies, which ensures they are only sent over HTTPS, is also crucial here.
