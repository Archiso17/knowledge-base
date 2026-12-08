# OWASP Top 10   2021

Broken access control
cryptographic failures(was sensitive data exposure in 2017)
injection
insecure design
security misconfiguration
vulnerable and outdated components
identification and modification failures
software and data integrity failures
security logging and monitoring failures
severs-side request forgery SSRF

Broken access control:
what it means :
- the app does not applies any mechanisms of enforcing user based on their identity or roles
- there is no any validation for the user what they are accessing
- might be incomplete check only in the frontend but not in backend which can be bypass
Types:
- vertical access control : Bob access the admin user page like: /admin/deleteuser?id=5
- horizontal access control: bob access the alice data or profile /alice/profile?id=1

Tools:
Burp suite (with)
