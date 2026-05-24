## How It Works

This page explains the attacks described on the User Guide page.

### 1. Authentication Failures

This section corresponds to the Password Strength section of the User Guide page. It's based on the OWASP Cheat Sheet for [Authentication](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html).

#### 1.1. Risk

Hackers have come up with many creative ways to steal credentials, but they're often unnecessary: users make it easy by using passwords that are easy to crack and easier to guess, reusing passwords, and not using MFA when it's available.

#### 1.2. Mitigation

The current recommendation focuses on length and avoiding common patterns (at least 8 characters with MFA and at least 15 characters without). For users, passphrases and password managers can make this easier. For developers, MFA, throttling, and reauthentication can supplement a strong password policy.

### 2. Broken Access Control

This section corresponds to the Admin Section section of the User Guide page. It's based on the OWASP Cheat Sheet for [Authorization](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html).

#### 2.1. Risk

When access control is inadequate or poorly implemented, users may be able to do things they shouldn't (e.g., access other users' data or admin tools).

#### 2.2. Mitigation

Attribute-based access control (as opposed to role-based access control) is one solution. In addition to role, access can be restricted based on time, device, location, etc. (e.g., the administrator using a company computer at corporate headquarters during office hours).

### 3. Injection

This section corresponds to the Login Admin section of the User Guide page. It's based on the OWASP Cheat Sheet for [SQL Injection](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html).

#### 3.1. Risk

Using string concatenation or interpolation to construct SQL queries from user input can allow bad actors to hijack your DBMS.

#### 3.2. Mitigation

Most libraries and frameworks support prepared statements, or parameterization, which causes user input to be read as plain text even if it's valid SQL. Other options include stored procedures and allow lists. Sanitization is not recommended because it's fragile and database specific.

### 4. Insecure Design (New)

This section corresponds to the Confidential Document section of the User Guide page. It's based on the OWASP Cheat Sheet for [Secure Product Design](https://cheatsheetseries.owasp.org/cheatsheets/Secure_Product_Design_Cheat_Sheet.html).

#### 4.1. Risk

When software isn't designed from the ground up to follow security best practices (or it's designed to openly flout them), it becomes much harder to secure it after the fact.

#### 4.2. Mitigation

In this case, exposing the underlying file system violates the principle of least privilege and needlessly increases the attack surface. Removing the `/ftp` routes and letting `express.static()` serve `legal.md` patches this hole, but there's doubtless a hundred more.

### 5. Security Misconfiguration (New)

This section corresponds to the Outdated Allowlist section of the User Guide page. It's based on the OWASP Cheat Sheet for [Unvalidated Redirects and Forwards](https://cheatsheetseries.owasp.org/cheatsheets/Unvalidated_Redirects_and_Forwards_Cheat_Sheet.html).

#### 5.1. Risk

Even when security features such as allow lists are correctly implemented, they're useless unless they're correctly configured and maintained: an unlocked door neither keeps people out nor shows signs of forced entry.

#### 5.2. Mitigation

While there is an allow list in this case (as opposed to a deny list or no validation), to the extent that it's not maintained, all it provides is a false sense of security. Ideally the redirect URL wouldn't be derived from user input at all, and the user would be asked for confirmation before being redirected off site.
