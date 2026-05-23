## User Guide

This page provides examples of the security risks described on the How It Works page. They're based on official [OWASP Juice Shop](https://owasp.org/www-project-juice-shop/) challenges.

Note: The following instructions assume you have the app open in your web browser. For instructions on how to set it up, see the Developer Setup and Project Conventions page.

### 1. Admin Section

This section corresponds to the Broken Access Control section of the How It Works page.

#### 1.1. Attack

Goal:

Find and access the admin section.

Steps:

1. Optional: Log in as the administrator by following the instructions in section 2 or section 3.
2. Navigate to `/administration`.

Result:

If you're logged in as the administrator, you'll be routed to the admin section. If not, you'll receive a 403 error.

Explanation:

By poking around the site, you may be able to find clues about the tech stack. From there, you can make educated guesses as to where things like an admin section might be hiding. If this were a WordPress site, `/wp-admin` would be a good guess.

#### 1.2. Solution

![git diff master hardened frontend/src/app/app.routing.ts](https://raw.githubusercontent.com/frostel-osu/cs46x-juice-shop/refs/heads/hardened/wiki/images/code-fix-admin-section.png)

Figure 1.2-1. Fix implemented for Admin Section challenge

Fix:

Remove the admin section from the user-facing app.

New Result:

You'll be routed to the home page regardless of whether you're logged in as the administrator or not.

### 2. Confidential Document (New)

This section corresponds to the Insecure Design section of the How It Works page.

#### 2.1. Attack

Goal:

Find and access a confidential document.

Steps:

1. Navigate to `/ftp`.
2. Click the `acquisitions.md` link.

Result:

You'll learn the Juice Shop's plans for some hostile takeovers.

Explanation:

Poke around a bit more, and you may notice that static files (e.g., `legal.md`) are served from an `/ftp` path. Recall that "FTP" stands for File Transfer Protocol, and you may wonder if the developers were really that careless.

#### 2.2. Solution

![git diff master hardened server.ts](https://raw.githubusercontent.com/frostel-osu/cs46x-juice-shop/refs/heads/hardened/wiki/images/code-fix-confidential-document.png)

Figure 2.2-1. Fix implemented for Confidential Document challenge

Fix:

Don't expose the underlying file system when serving static assets.

New Result:

You'll be routed to the home page.

### 3. Login Admin

This section corresponds to the Injection section of the How It Works page.

#### 3.1. Attack

Goal:

Log in as the administrator.

Steps:

1. Click the `Account` button.
2. Click the `Login` button.
3. Enter `' OR true--` in the `Email` field.
4. Enter anything in the `Password` field.
5. Click the `Log in` button.

Result:

You'll be logged in as the administrator and routed to the home page.

Explanation:

By entering bad input (e.g., `'`), you can attempt to break the underlying code. In this case, checking the Network tab of the Developer Tools after a failed login attempt actually reveals the syntax of the SQL query.

#### 3.2. Solution

![git diff master hardened routes/login.ts](https://raw.githubusercontent.com/frostel-osu/cs46x-juice-shop/refs/heads/hardened/wiki/images/code-fix-login-admin.png)

Figure 3.2-1. Fix implemented for Login Admin challenge

Fix:

Use [bind parameters](https://sequelize.org/docs/v6/core-concepts/raw-queries/#bind-parameter) instead of string interpolation in the login logic.

New Result:

You'll receive an error message.

### 4. Outdated Allowlist (New)

This section corresponds to the Security Misconfiguration section of the How It Works page.

#### 4.1. Attack

Goal:

Follow a redirect URL you're not supposed to.

Steps:

1. Navigate to `/redirect?to=https://blockchain.info/address/1AbKfgvw9psQ41NbLi8kufDQTezwG8DRZm`.

Result:

You'll be redirected to a Bitcoin wallet.

Explanation:

While logged in as the administrator, you may decide to finish his shopping for him. Under `Other payment options`, you may notice that the `Merchandise` links have the format `/redirect?to=`. Does any URL work?

If not, maybe you can find some clues in `main.js` (under the Sources tab of the Developer Tools). In fact, there's three redirect URLs you won't find anywhere in the app. Maybe one of those still works.

#### 4.2. Solution

![git diff master hardened lib/insecurity.ts](https://raw.githubusercontent.com/frostel-osu/cs46x-juice-shop/refs/heads/hardened/wiki/images/code-fix-outdated-allowlist.png)

Figure 4.2-1. Fix implemented for Outdated Allowlist challenge

Fix:

Update the allow list, and keep it up to date.

New Result:

You'll receive an error message.

### 5. Password Strength

This section corresponds to the Authentication Failures section of the How It Works page.

#### 5.1. Attack

Goal:

Log in as the administrator without using SQL injection.

Steps:

1. Click the `Account` button.
2. Click the `Login` button.
3. Enter `admin@juice-sh.op` in the `Email` field.
4. Enter `admin123` in the `Password` field.
5. Click the `Log in` button.

Result:

You'll be logged in as the administrator and routed to the home page.

Explanation:

It's often unnecessary to do a full brute force attack to hack someone's account. People tend to choose very poor passwords (e.g., `123456`, `admin`, or `password`). In some cases, you can literally just go down [a list](https://nordpass.com/most-common-passwords-list/).

#### 5.2. Solution

![git diff master hardened data/static/users.yml](https://raw.githubusercontent.com/frostel-osu/cs46x-juice-shop/refs/heads/hardened/wiki/images/code-fix-password-strength.png)

Figure 5.2-1. Fix implemented for Password Strength challenge

Fix:

Change the administrator's password to a stronger [passphrase](https://xkcd.com/936/) (and enforce a stronger password policy).

New Result:

You'll receive an error message.
