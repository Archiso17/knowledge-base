# SSRF

A server-side application (often called the "backend") is the part of a website or
  web service that runs on the web server, not in your browser. Its job is to do the
  "behind-the-scenes" work.

 **Client-Side Applica... │ **Server-Side Application**                   │
  ├──────────────────────────┼───────────────────────────────────────────────┤
  │ Runs in the user's we... │ Runs on a remote computer (the server).       │
  │ Handles what the user... │ Handles the logic, data, and infrastructure.  │
  │ **Examples:** HTML, C... │ **Examples:** Python (Django, Flask), Node... │
  │ **Responsibilities:**... │ **Responsibilities:** Authenticating users...

  So, when we talk about Server-Side Request Forgery (SSRF), the vulnerability is in
  the "kitchen." You're tricking the server-side application (the kitchen) into making
   a request (placing an order) to a place it shouldn't, like another kitchen's secret
   ingredient supplier (an internal, private server).

### impact of SSRF

✦ The impact of an SSRF attack can be severe and wide-ranging, as it effectively
  turns a trusted, public-facing server into a malicious actor on the internal
  network.

  Here are the primary impacts, ranging from information gathering to full system
  compromise:

  1. Reconnaissance of Internal Networks
  An attacker can use the vulnerable server as a proxy to scan the internal network,
  which is normally hidden behind a firewall.
   * Port Scanning: By making requests to internal IP addresses (e.g., 10.0.0.1,
     192.168.1.100) on different ports, they can discover which services (like
     databases, admin panels, internal APIs) are running.
   * Identifying Live Hosts: They can determine which internal servers are online by
     seeing if they get a response.

  2. Accessing Internal and Cloud Services (High Impact)
  This is one of the most critical impacts. Attackers can make the server send
  requests to services that are only accessible from within the network and often
  have weak or no authentication.
   * Cloud Provider Metadata: This is a classic target. Attackers can request
     http://169.254.169.254/, the metadata service address used by AWS, Google
     Cloud, and Azure. This can expose sensitive information like IAM roles,
     temporary access credentials, and API keys, potentially giving the attacker
     complete control over the cloud account.
   * Internal Admin Panels: They can access and interact with internal
     administrative interfaces that were never meant to be public.
   * Databases and Caches: They can interact with internal databases like
     Elasticsearch or Redis that might be unauthenticated when accessed from an
     internal IP.

  3. Reading Local Files
  If the application supports the file:// URI scheme, an attacker can use SSRF to
  read arbitrary files from the server's filesystem.
   * Examples: Reading configuration files (/etc/passwd, C:\Windows\win.ini),
     application source code, or private SSH keys.

  4. Bypassing Firewalls and Access Controls
  The core of the attack is that the request originates from a trusted server.
  This inherently bypasses firewall rules that are designed to block external
  attackers from directly accessing the internal network.

  5. Remote Code Execution (RCE)
  In some scenarios, SSRF can be escalated to achieve full Remote Code Execution.
  This often happens when the SSRF is used to interact with a vulnerable internal
  service. For example, an attacker could use SSRF to send a malicious request to
  an internal API that has a command injection vulnerability, leading to RCE on
  that internal server.

  In short, SSRF allows an attacker to pivot from an external, untrusted position
  to an internal, trusted one, using your own server as the launchpad.
