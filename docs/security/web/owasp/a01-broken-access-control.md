# CWE-23: Relative Path Traversal

## A01 Broken Access Control

1. Violation of the principle of least privilege
2. Bypassing access control checks by modifying the URL (parameter tampering or force browsing), internal application state, or the HTML page, or by using an attack tool modifying API requests
3. Permitting viewing or editing someone else's account, by providing its unique identifier (insecure direct object references(IDOR))
4. Accessing API with missing access controls for POST, PUT and DELETE.
5. Elevation of privilege
6. Metadata manipulation, such as replaying or tampering with a JSON Web Token (JWT) access control token, or a cookie or hidden field manipulated to elevate privileges or abusing JWT invalidation
7. CORS misconfiguration allows API access from unauthorized/untrusted origins
8. Force browsing to authenticated pages as an unauthenticated user or to privileged pages as a standard user

### Prevention
- Except for public resources, deny by default.
    
- Implement access control mechanisms once and re-use them throughout the application, including minimizing Cross-Origin Resource Sharing (CORS) usage.
    
- Model access controls should enforce record ownership rather than accepting that the user can create, read, update, or delete any record.
    
- Unique application business limit requirements should be enforced by domain models.
    
- Disable web server directory listing and ensure file metadata (e.g., .git) and backup files are not present within web roots.
    
- Log access control failures, alert admins when appropriate (e.g., repeated failures).
    
- Rate limit API and controller access to minimize the harm from automated attack tooling.
    
- Stateful session identifiers should be invalidated on the server after logout. Stateless JWT tokens should rather be short-lived so that the window of opportunity for an attacker is minimized. For longer lived JWTs it's highly recommended to follow the OAuth standards to revoke access.

### List of Mapped CWEs

### Path Traversal (Directory traversal)

#### CWE-22: Improper Limitation of a Pathname to a Restricted Directory ('Path Traversal')

The product uses external input to construct a pathname that is intended to identify a file or directory that is located underneath a restricted parent directory, but the product does not properly neutralize special elements within the pathname that can cause the pathname to resolve to a location that is outside of the restricted directory

![Pasted image 20250713142245](../../../assets/pasted-image-20250713142245.png)
Many file operations are intended to take place within a restricted directory. By using special elements such as ".." and "/" separators, attackers can escape outside of the restricted location to access files or directories that are elsewhere on the system. One of the most common special elements is the "../" sequence, which in most modern operating systems is interpreted as the parent directory of the current location. This is referred to as relative path traversal. Path traversal also covers the use of absolute pathnames such as "/usr/local/bin" to access unexpected files. This is referred to as absolute path traversal.

### Common Consequences

- Execute unauthorized code or commands
- modify files or directories
- read files and directories
- Dos: crash, exit or restart

### Mitigation

- Main: Input Validation

### Reference
https://cwe.mitre.org/data/definitions/22.html

#  CWE-23: Relative Path Traversal

"Zip slip" is an attack that uses file archives (e.g., ZIP, tar, rar, etc.) that contain filenames with path traversal sequences that cause the files to be written outside of the directory under which the archive is expected to be extracted [[REF-1282](https://cwe.mitre.org/data/definitions/23.html#REF-1282_23)]. It is most commonly used for relative path traversal ([CWE-23](https://cwe.mitre.org/data/definitions/23.html)) and link following ([CWE-59](https://cwe.mitre.org/data/definitions/59.html)).

![Pasted image 20250713153208](../../../assets/pasted-image-20250713153208.png)

# Path Traversal: '.../...//'

The product uses external input to construct a pathname that should be within a restricted directory, but it does not properly neutralize '.../...//' (doubled triple dot slash) sequences that can resolve to a location that is outside of that directory.

#  Improper Link Resolution Before File Access ('Link Following')

Windows simple shortcuts, sometimes referred to as soft links, can be exploited remotely since a ".LNK" file can be uploaded like a normal file. This can enable remote execution.

![Pasted image 20250713154920](../../../assets/pasted-image-20250713154920.png)

#  CWE-219: Storage of File with Sensitive Data Under Web Root

Besides public-facing web pages and code, products may store sensitive data, code that is not directly invoked, or other files under the web document root of the web server. If the server is not configured or otherwise used to prevent direct access to those files, then attackers may obtain this sensitive data.

# Permissions, Privileges, and Access Controls

Weaknesses in this category are related to the management of permissions, privileges, and other security features that are used to perform access control.

## Permission Issues

Weaknesses in this category are related to improper assignment or handling of permissions.

## CWE-276: Incorrect Default Permissions

During installation, installed file permissions are set to allow anyone to modify those files.

## CWE-284 Improper Access Control

## CWE-285 Improper Authorization

## CWE-352 Cross-Site Request Forgery (CSRF)

The web application does not, or cannot, sufficiently verify whether a request was intentionally provided by the user who sent the request, which could have originated from an unauthorized actor.
![Pasted image 20250713162443](../../../assets/pasted-image-20250713162443.png)

Alternate Terms
- session riding
- cross site reference forgery
-  XSRF
- CSRF

Detection :
https://portswigger.net/support/using-burp-to-test-for-cross-site-request-forgery

## CWE-359: Exposure of Private Personal Information to an Unauthorized Actor

The product does not properly prevent a person's private, personal information from being accessed by actors who either (1) are not explicitly authorized to access the information or (2) do not have the implicit consent of the person about whom the information is collected.
![CWE-359-Diagram](../../../assets/cwe-359-diagram.png)
Examples
The following code contains a logging statement that tracks the contents of records added to a database by storing them in a log file. Among other values that are stored, the getPassword() function returns the user-supplied plaintext password associated with the account.
```c++
pass = GetPassword();  
...  
dbmsLog.WriteLine(id + ":" + pass + ":" + type + ":" + tstamp);
```
The code in the example above logs a plaintext password to the filesystem. Although many developers trust the filesystem as a safe storage location for data, it should not be trusted implicitly, particularly when privacy is a concern.

## CWE-377: Insecure Temporary File
Creating and using insecure temporary files can leave application and system data vulnerable to attack

## CWE-402: Transmission of Private Resources into a New Sphere ('Resource Leak')

## CWE-425: Direct Request ('Forced Browsing')

The web application does not adequately enforce appropriate authorization on all restricted URLs, scripts, or files.

### Example 1
If forced browsing is possible, an attacker may be able to directly access a sensitive page by entering a URL similar to the following.
```
http://somesite.com/someapplication/admin.jsp
```

### CVE

|Reference|Description|
|---|---|
|[CVE-2022-29238](https://www.cve.org/CVERecord?id=CVE-2022-29238)|Access-control setting in web-based document collaboration tool is not properly implemented by the code, which prevents listing hidden directories but does not prevent direct requests to files in those directories.|
|[CVE-2022-23607](https://www.cve.org/CVERecord?id=CVE-2022-23607)|Python-based HTTP library did not scope cookies to a particular domain such that "supercookies" could be sent to any domain on redirect.|
|[CVE-2004-2144](https://www.cve.org/CVERecord?id=CVE-2004-2144)|Bypass authentication via direct request.|
|[CVE-2005-1892](https://www.cve.org/CVERecord?id=CVE-2005-1892)|Infinite loop or infoleak triggered by direct requests.|
|[CVE-2004-2257](https://www.cve.org/CVERecord?id=CVE-2004-2257)|Bypass auth/auth via direct request.|
|[CVE-2005-1688](https://www.cve.org/CVERecord?id=CVE-2005-1688)|Direct request leads to infoleak by error.|
|[CVE-2005-1697](https://www.cve.org/CVERecord?id=CVE-2005-1697)|Direct request leads to infoleak by error.|
|[CVE-2005-1698](https://www.cve.org/CVERecord?id=CVE-2005-1698)|Direct request leads to infoleak by error.|
|[CVE-2005-1685](https://www.cve.org/CVERecord?id=CVE-2005-1685)|Authentication bypass via direct request.|
|[CVE-2005-1827](https://www.cve.org/CVERecord?id=CVE-2005-1827)|Authentication bypass via direct request.|
|[CVE-2005-1654](https://www.cve.org/CVERecord?id=CVE-2005-1654)|Authorization bypass using direct request.|
|[CVE-2005-1668](https://www.cve.org/CVERecord?id=CVE-2005-1668)|Access privileged functionality using direct request.|
|[CVE-2002-1798](https://www.cve.org/CVERecord?id=CVE-2002-1798)|Upload arbitrary files via direct request.|

## CWE-441: Unintended Proxy or Intermediary ('Confused Deputy')

The product receives a request, message, or directive from an upstream component, but the product does not sufficiently preserve the original source of the request before forwarding the request to an external actor that is outside of the product's control sphere. This causes the product to appear to be the source of the request, leading it to act as a proxy or other intermediary between the upstream component and the external actor.

If an attacker cannot directly contact a target, but the product has access to the target, then the attacker can send a request to the product and have it be forwarded to the target. The request would appear to be coming from the product's system, not the attacker's system. As a result, the attacker can bypass access controls (such as firewalls) or hide the source of malicious requests, since the requests would not be coming directly from the attacker.

Since proxy functionality and message-forwarding often serve a legitimate purpose, this issue only becomes a vulnerability when:

- The product runs with different privileges or on a different system, or otherwise has different levels of access than the upstream component;
- The attacker is prevented from making the request directly to the target; and
- The attacker can create a request that the proxy does not explicitly intend to be forwarded on the behalf of the requester. Such a request might point to an unexpected hostname, port number, hardware IP, or service. Or, the request might be sent to an allowed service, but the request could contain disallowed directives, commands, or resources.

## CWE-497: Exposure of Sensitive System Information to an Unauthorized Control Sphere
Network-based products, such as web applications, often run on top of an operating system or similar environment. When the product communicates with outside parties, details about the underlying system are expected to remain hidden, such as path names for data files, other OS users, installed packages, the application environment, etc. This system information may be provided by the product itself, or buried within diagnostic or debugging messages. Debugging information helps an adversary learn about the system and form an attack plan.

An information exposure occurs when system data or debugging information leaves the program through an output stream or logging function that makes it accessible to unauthorized parties. Using other weaknesses, an attacker could cause errors to occur; the response to these errors can reveal detailed system information, along with other impacts. An attacker can use messages that reveal technologies, operating systems, and product versions to tune the attack against known vulnerabilities in these technologies. A product may use diagnostic methods that provide significant implementation details such as stack traces as part of its error handling mechanism.

### Examples

The following code constructs a database connection string, uses it to create a new connection to the database, and prints it to the console.
```C#
string cs="database=northwind; server=mySQLServer...";  
SqlConnection conn=new SqlConnection(cs);  
...  
Console.Writeline(cs);
```

Depending on the system configuration, this information can be dumped to a console, written to a log file, or exposed to a remote user. In some cases the error message tells the attacker precisely what sort of an attack the system is vulnerable to. For example, a database error message can reveal that the application is vulnerable to a SQL injection attack. Other error messages can reveal more oblique clues about the system. In the example above, the search path could imply information about the type of operating system, the applications installed on the system, and the amount of care that the administrators have put into configuring the program.

## CWE-538: Insertion of Sensitive Information into Externally-Accessible File or Directory

The product places sensitive information into files or directories that are accessible to actors who are allowed to have access to the files, but not to the sensitive information.

### Example 
In the following code snippet, a user's full name and credit card number are written to a log file.
```java
logger.info("Username: " + usernme + ", CCN: " + ccn);
```

## CWE-540: Inclusion of Sensitive Information in Source Code

Source code on a web server or repository often contains sensitive information and should generally not be accessible to users.

The following comment, embedded in a JSP, will be displayed in the resulting HTML output.
```html
<!-- FIXME: calling this with more than 30 args kills the JDBC server -->
```

## CWE-548: Exposure of Information Through Directory Listing

The product inappropriately exposes a directory listing with an index of all the resources located inside of the directory.
![CWE-548-Diagram](../../../assets/cwe-548-diagram.png)

## CWE-552: Files or Directories Accessible to External Parties

Web servers, FTP servers, and similar servers may store a set of files underneath a "root" directory that is accessible to the server's users. Applications may store sensitive files underneath this root without also using access control to limit which users may request those files, if any. Alternately, an application might package multiple files or directories into an archive file (e.g., ZIP or tar), but the application might not exclude sensitive files that are underneath those directories.

In cloud technologies and containers, this weakness might present itself in the form of misconfigured storage accounts that can be read or written by a public or anonymous user.

## CWE-566: Authorization Bypass Through User-Controlled SQL Primary Key

The product uses a database table that includes records that should not be accessible to an actor, but it executes a SQL statement with a primary key that can be controlled by that actor.

When a user can set a primary key to any value, then the user can modify the key to point to unauthorized records.

Database access control errors occur when:

- Data enters a program from an untrusted source.
- The data is used to specify the value of a primary key in a SQL query.
- The untrusted source does not have the permissions to be able to access all rows in the associated table.

### Examples
The following code uses a parameterized statement, which escapes metacharacters and prevents SQL injection vulnerabilities, to construct and execute a SQL query that searches for an invoice matching the specified identifier [1]. The identifier is selected from a list of all invoices associated with the current authenticated user.
```sql
conn = new SqlConnection(_ConnectionString);  
conn.Open();  
int16 id = System.Convert.ToInt16(invoiceID.Text);  
SqlCommand query = new SqlCommand( "SELECT * FROM invoices WHERE id = @id", conn);  
query.Parameters.AddWithValue("@id", id);  
SqlDataReader objReader = objCommand.ExecuteReader();
```

The problem is that the developer has not considered all of the possible values of id. Although the interface generates a list of invoice identifiers that belong to the current user, an attacker can bypass this interface to request any desired invoice. Because the code in this example does not check to ensure that the user has permission to access the requested invoice, it will display any invoice, even if it does not belong to the current user.

## CWE-601: URL Redirection to Untrusted Site ('Open Redirect')
The web application accepts a user-controlled input that specifies a link to an external site, and uses that link in a redirect.
![CWE-601-Diagram](../../../assets/cwe-601-diagram.png)
#### Alternative terms
Open Redirect
Cross-site Redirect
Cross-domain Redirect
Unvalidated Redirect

## CWE-639: Authorization Bypass Through User-Controlled Key

#### Alternative terms
Insecure Direct Object Reference / IDOR
Broken Object Level Authorization / BOLA
Horizontal Authorization

Retrieval of a user record occurs in the system based on some key value that is under user control. The key would typically identify a user-related record stored in the system and would be used to lookup that record for presentation to the user. It is likely that an attacker would have to be an authenticated user in the system. However, the authorization process would not properly check the data access operation to ensure that the authenticated user performing the operation has sufficient entitlements to perform the requested data access, hence bypassing any other authorization checks present in the system.

For example, attackers can look at places where user specific data is retrieved (e.g. search screens) and determine whether the key for the item being looked up is controllable externally. The key may be a hidden field in the HTML form field, might be passed as a URL parameter or as an unencrypted cookie variable, then in each of these cases it will be possible to tamper with the key value.

One manifestation of this weakness is when a system uses sequential or otherwise easily-guessable session IDs that would allow one user to easily switch to another user's session and read/modify their data.
