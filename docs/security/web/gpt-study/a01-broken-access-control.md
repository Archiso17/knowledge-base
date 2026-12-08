# A01 Broken Access Control

---

## 📚 1. **Official OWASP Resources**

### 🔗 OWASP Top 10 - A01:2021

- **Main Page:**  
    [https://owasp.org/Top10/A01_2021-Broken_Access_Control/](https://owasp.org/Top10/A01_2021-Broken_Access_Control/)
    

### 🧾 OWASP Testing Guide – Access Control

- [https://owasp.org/www-project-web-security-testing-guide/stable/4-Web_Application_Security_Testing/07-Input_Validation_Testing/06-Testing_for_Access_Control/](https://owasp.org/www-project-web-security-testing-guide/stable/4-Web_Application_Security_Testing/07-Input_Validation_Testing/06-Testing_for_Access_Control/)
    

---

## 🧪 2. **Vulnerable Labs to Practice**

### 🧁 [OWASP Juice Shop (Very Beginner Friendly)]

- [https://owasp.org/www-project-juice-shop/](https://owasp.org/www-project-juice-shop/)
    
- Install with:
    
    ```bash
    docker run -d -p 3000:3000 bkimminich/juice-shop
    ```
    

### 🧪 [PortSwigger Web Security Academy]

- FREE labs hosted online:  
    [https://portswigger.net/web-security/access-control](https://portswigger.net/web-security/access-control)
    
- You’ll find practical labs like:
    
    - Unprotected admin functionality
        
    - IDOR (horizontal access)
        
    - Privilege escalation via user ID tampering
        

### 🔐 [DVWA – Damn Vulnerable Web Application]

- [https://github.com/digininja/DVWA](https://github.com/digininja/DVWA)
    
- Good for practicing login bypass, IDOR, and access control
    

### 💥 [bWAPP – Buggy Web App]

- [https://sourceforge.net/projects/bwapp/](https://sourceforge.net/projects/bwapp/)
    
- Great coverage of access control bugs and IDORs
    

---

## 📺 3. **YouTube Tutorials & Walkthroughs**

- 🔍 **Live PortSwigger Lab Walkthroughs:**  
    [HackerOne: Web Academy Walkthroughs (YT)](https://www.youtube.com/results?search_query=access+control+portswigger)
    
- 🔐 **Access Control & IDOR Explained Simply:**  
    [John Hammond | Live Hacking: IDOR & BAC](https://www.youtube.com/results?search_query=john+hammond+idor)
    

---

## 🛠️ 4. **Tools for Testing Access Control**

|Tool|Purpose|
|---|---|
|🔧 **Burp Suite Community/Pro**|Intercept, modify, replay requests, test RBAC/IDORs|
|🔍 **FFUF / Dirbuster / Gobuster**|Discover hidden endpoints|
|🔄 **Postman / curl**|Replay and fuzz requests manually|
|🧬 **Autorize (Burp Extension)**|Detect privilege escalation by replaying requests as different users|
|🔍 **ZAP by OWASP**|Free alternative to Burp for access control testing|

---

## 📘 5. **Cheat Sheets & Mindmaps**

- 🧠 **OWASP Access Control Cheat Sheet:**  
    [https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html)
    
- 🔍 **Access Control Mindmap by PentesterLab:**  
    [https://github.com/Orange-Cyberdefense/access-control-mindmap](https://github.com/Orange-Cyberdefense/access-control-mindmap)
    

---

## 🐞 6. **Common Broken Access Control Vulnerabilities**

Here’s a short list of real bugs found in the wild:

|CVE/Example|Type|
|---|---|
|🔓 Facebook IDOR in “friend delete” endpoint|Horizontal access control|
|⚠️ Shopify Bounty: Admin endpoint exposed|Vertical access control|
|🐛 CVE-2020-14882 (Oracle WebLogic)|Admin console access without auth|
|📂 GitLab IDOR (CVE-2021-22205)|User could access other user's images|

Check bug bounty writeups here:

- [https://hackerone.com/hacktivity](https://hackerone.com/hacktivity)
    
- [https://bughunters.google.com/](https://bughunters.google.com/)
    

---

---

## ✅ Manual Access Control Testing Checklist

### 🧭 1. **Recon and Enumeration**

-  Identify all user roles (e.g., guest, user, admin, super admin).
    
-  Enumerate all URLs and endpoints (use spidering or fuzzing tools).
    
-  Map out actions each role should and **should not** be able to perform.
    
-  Find hidden routes via tools like **FFUF**, **Burp**, or **gobuster**.
    

---

### 🔐 2. **Vertical Access Control (Privilege Escalation)**

-  Log in as a **low-privilege user**, capture admin-only requests (via Burp Repeater).
    
-  Try accessing **admin functions** (e.g., `/admin`, `/deleteUser`, `/changeRole`).
    
-  Modify cookies, tokens, or headers (e.g., `role=admin`, `X-User-Role`) to gain access.
    
-  Try to perform admin actions using direct HTTP methods (`POST`, `DELETE`, `PUT`).
    
-  Check for unprotected admin panels or dashboards.
    

---

### 🔁 3. **Horizontal Access Control (User-to-User Data Access)**

-  Try changing numeric or UUID IDs in URLs or request bodies (e.g., `/user/5/profile`, `/invoice?id=2`).
    
-  Replay API calls while logged in as another user to access/modify their data.
    
-  Try to:
    
    - View another user's profile
        
    - Access/download someone else's files
        
    - Modify others' posts/comments
        
-  Use Burp’s **"Comparer"** or **Autorize plugin** for testing cross-user access.
    

---

### 📤 4. **Parameter & Payload Tampering**

-  Modify hidden form fields like:
    
    ```json
    { "role": "user" } → { "role": "admin" }
    ```
    
-  Look for endpoints that accept `isAdmin`, `userType`, or `accessLevel` as parameters.
    
-  Check for GraphQL or REST APIs that expose raw object access.
    

---

### ⚙️ 5. **HTTP Method Abuse**

-  Try sending `PUT`, `DELETE`, or `OPTIONS` where only `GET/POST` is expected.
    
-  Use curl or Burp to test:
    
    ```bash
    curl -X DELETE https://yourapp.local/api/user/5
    ```
    

---

### 🔒 6. **Session & Token Testing**

-  Use another user's session cookie or token to replay requests.
    
-  Check for **JWT token tampering** (e.g., decode, modify `role`, re-encode).
    
-  Try using **expired** or **revoked tokens**.
    
-  Log in as one user, then manually change session ID to another valid one.
    

---

### 🧾 7. **Testing Logout and Access after Session Expiry**

-  Log out, then try to replay previous requests.
    
-  Check if **cached content** (via browser or proxy) is still accessible.
    
-  Try refreshing authenticated pages after session expiry.
    

---

### 🔎 8. **Testing URL Path & File Access**

-  Access deep file paths like `/uploads/user5/invoice.pdf`.
    
-  Try **directory traversal**:  
    `../../../admin/config`
    
-  Check if private files (e.g., CVs, payment receipts) are directly accessible without auth.
    

---

### 🛑 9. **Error Message Leakage**

-  Check if changing `userId` in request leads to error messages like:
    
    ```
    Access Denied for user X
    Resource belongs to user Y
    ```
    
-  Such messages leak internal logic—use them to map roles or users.
    

---

### 🧪 10. **Automation Support (Optional)**

- Use Burp Extension **Autorize** to:
    
    - Automatically repeat all requests with low-privilege tokens.
        
    - Detect privilege escalation vulnerabilities in bulk.
        

---

## 🛡️ Pro Tips

- 🔐 Never rely on frontend-based controls (buttons, disabled fields, JS checks).
    
- 🧼 Always sanitize and validate **who is performing the action on what resource** on the **server side**.
    
- 🧾 Keep logs for access control violations during testing.
    

---

Would you like a **PDF/Markdown/CSV export** of this checklist to use in your next test report?

Or want a **script-based checklist** (like in Bash or Python) to assist semi-automated checking in your UAT?
