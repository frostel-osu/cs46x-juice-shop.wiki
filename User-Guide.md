## User Guide

This page provides examples of the security risks described on the How It Works page. They're based on official [OWASP Juice Shop](https://owasp.org/www-project-juice-shop/) challenges.

Note: The following instructions assume you have the app open in your web browser. For instructions on how to set it up, see the Developer Setup and Project Conventions page.

### 1. Admin Section

This section corresponds to the Broken Access Control section of the How It Works page.

#### 1.1. Attack

...

#### 1.2. Solution

![git diff master hardened frontend/src/app/app.routing.ts](https://raw.githubusercontent.com/frostel-osu/cs46x-juice-shop/refs/heads/hardened/wiki/images/code-fix-admin-section.png)

Figure 1.2-1. Fix implemented for Admin Section challenge

...

### 2. Login Admin

This section corresponds to the Injection section of the How It Works page.

#### 2.1. Attack

...

#### 2.2. Solution

![git diff master hardened routes/login.ts](https://raw.githubusercontent.com/frostel-osu/cs46x-juice-shop/refs/heads/hardened/wiki/images/code-fix-login-admin.png)

Figure 2.2-1. Fix implemented for Login Admin challenge

...

### 3. Password Strength

This section corresponds to the Authentication Failures section of the How It Works page.

#### 3.1. Attack

...

#### 3.2. Solution

![git diff master hardened data/static/users.yml](https://raw.githubusercontent.com/frostel-osu/cs46x-juice-shop/refs/heads/hardened/wiki/images/code-fix-password-strength.png)

Figure 3.2-1. Fix implemented for Password Strength challenge

...
