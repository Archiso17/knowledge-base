# Threat Model

---

### 🧱 1. **Define the Scope**

- 🔹 What application or system are you analyzing?
    
- 🔹 What environment? (Dev, UAT, Prod)
    
- 🔹 What assets are in scope? (Data, APIs, services)
    

---

### 🗺️ 2. **Create an Architecture Diagram**

- 🔹 Map out components:
    
    - Frontend (e.g., browser, mobile app)
        
    - Backend (e.g., APIs, databases)
        
    - Third-party services
        
- 🔹 Identify:
    
    - Data flows
        
    - Trust boundaries (e.g., user input to server, API to DB)
        
    - Authentication points
        

🛠 Tools:

- Draw.io
    
- Lucidchart
    
- Microsoft Threat Modeling Tool
    

---

### 🎯 3. **Identify Security Objectives**

- 🔹 What are you trying to protect?
    
- 🔹 What’s most valuable to attackers?
    
- 🔹 Examples:
    
    - Protect PII data
        
    - Prevent unauthorized access
        
    - Ensure availability of service
        

---

### 🧠 4. **Decompose the Application**

- 🔹 Break it down into:
    
    - Entry points (e.g., login, file upload, API endpoints)
        
    - Assets (e.g., credentials, session tokens)
        
    - Privilege levels (e.g., admin vs user)
        
- 🔹 Understand:
    
    - What technologies are used (frameworks, protocols)
        
    - Who are the users and what they can do
        

---

### 🚨 5. **Identify Threats**

Use one or more of these models:

#### 🔸 STRIDE (Microsoft model)

|Threat Type|Meaning|
|---|---|
|**S**poofing|Pretending to be someone else|
|**T**ampering|Modifying data|
|**R**epudiation|Denying actions|
|**I**nformation Disclosure|Leaking data|
|**D**enial of Service|Making app unusable|
|**E**levation of Privilege|Gaining admin rights|

#### 🔸 Attack Trees or Kill Chains

- Show how an attacker might compromise a system in steps
    

#### 🔸 DFD-based Threats

- Analyze based on Data Flow Diagrams and trust boundaries
    

---

### ⚖️ 6. **Assess Risk**

- 🔹 Rate threats by:
    
    - Likelihood (Low / Medium / High)
        
    - Impact (Low / Medium / High)
        
- 🔹 Use risk scoring models:
    
    - DREAD (older)
        
    - CVSS (for known vulnerabilities)
        
    - Custom: Likelihood × Impact matrix
        

---

### 🔧 7. **Define Mitigations**

- 🔹 Apply controls:
    
    - Authentication → Use MFA, rate-limiting
        
    - Data validation → Use input sanitization
        
    - Secrets → Use a secret manager, never hardcode
        
- 🔹 Implement logging and alerting for suspicious activity
    
- 🔹 Document decisions and assumptions
    

---

### 📄 8. **Document & Review**

- 🔹 Create a threat model report with:
    
    - Diagrams
        
    - List of threats & mitigations
        
    - Risk rating
        
- 🔹 Review with:
    
    - Security team
        
    - Developers
        
    - DevOps / infrastructure
        

---

### 🔁 9. **Revisit Periodically**

- 🔹 Update the threat model when:
    
    - New features are added
        
    - Architecture changes
        
    - Post-incident or pentest results
        

---

### ✅ Bonus Tips

- ✔ Include developers and product owners early
    
- ✔ Automate where possible (e.g., ThreatMapper, OWASP Threat Dragon)
    
- ✔ Use checklists or threat libraries (e.g., OWASP AppSec Threats)
    

---
