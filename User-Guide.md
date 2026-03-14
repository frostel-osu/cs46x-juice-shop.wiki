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

#### 1.2. Solution

![git diff master hardened frontend/src/app/app.routing.ts](https://raw.githubusercontent.com/frostel-osu/cs46x-juice-shop/refs/heads/hardened/wiki/images/code-fix-admin-section.png)

Figure 1.2-1. Fix implemented for Admin Section challenge

Fix:

Remove the admin section from the user-facing app.

New Result:

You'll be routed to the home page regardless of whether you're logged in as the administrator or not.

### 2. Login Admin

This section corresponds to the Injection section of the How It Works page.

#### 2.1. Attack

Goal:

Log in as the administrator.

Steps:

1. Click the `Account` button.
2. Click the `Login` button.
3. Enter `' OR true--` in the `Email` field.
4. Enter anything in the `Password` field.
5. Click the `Log in` button.

Result:

You will be logged in as the administrator and routed to the home page.

#### 2.2. Solution

![git diff master hardened routes/login.ts](https://raw.githubusercontent.com/frostel-osu/cs46x-juice-shop/refs/heads/hardened/wiki/images/code-fix-login-admin.png)

Figure 2.2-1. Fix implemented for Login Admin challenge

Fix:

Use [bind parameters](https://sequelize.org/docs/v6/core-concepts/raw-queries/#bind-parameter) instead of string interpolation in the login logic.

New Result:

You will receive an error message.

### 3. Password Strength

This section corresponds to the Authentication Failures section of the How It Works page.

#### 3.1. Attack

Goal:

Log in as the administrator without using SQL injection.

Steps:

1. Click the `Account` button.
2. Click the `Login` button.
3. Enter `admin@juice-sh.op` in the `Email` field.
4. Enter `admin123` in the `Password` field.
5. Click the `Log in` button.

Result:

You will be logged in as the administrator and routed to the home page.

#### 3.2. Solution

![git diff master hardened data/static/users.yml](https://raw.githubusercontent.com/frostel-osu/cs46x-juice-shop/refs/heads/hardened/wiki/images/code-fix-password-strength.png)

Figure 3.2-1. Fix implemented for Password Strength challenge

Fix:

Change the administrator's password to a stronger [passphrase](https://xkcd.com/936/).

New Result:

You will receive an error message.
