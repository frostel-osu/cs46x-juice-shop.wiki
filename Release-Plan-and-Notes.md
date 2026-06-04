## Release Plan and Notes

### Q&A

Was your investigation, research, and/or analysis comprehensive? Was there something important that was not covered?

> My project was to set up a vulnerable web app and identify, test, fix, and document 3-5 vulnerabilities illustrative of the top 10 security risks endemic to web apps. For the vulnerable web app, I used the [OWASP Juice Shop](https://owasp.org/www-project-juice-shop/), and I based my work on the [OWASP Top 10 (2025)](https://owasp.org/Top10/2025/).
>
> Initially, I demonstrated three security risks: Broken Access Control (#1), Injection (#5), and Authentication Failures (#7). Later, I demonstrated two more: Security Misconfiguration (#2) and Insecure Design (#6). I did not demonstrate the other five.

List and discuss any important risks or areas of concern for your project.

> The vulnerable web app I chose, the OWASP Juice Shop, has over 100 vulnerabilities; I only fixed five, one of which I could only partially fix. (The OWASP Juice Shop, as it turns out, isn't really meant to be fixed.) The practical consequence of this is that it wouldn't be wise for me to host it on the public internet.

Have you stated all your assumptions? Have you justified relying on these assumptions?

> My project wasn't a "research project" in the traditional sense of the term: the goal was to learn about the aforementioned security risks, how to mitigate them, and how to communicate them to others.
>
> The "research" part was based on official OWASP Juice Shop challenges, the OWASP Top 10 (2025), and the corresponding [OWASP Cheat Sheets](https://cheatsheetseries.owasp.org/index.html). [OWASP](https://owasp.org/) is an international nonprofit dedicated to cybersecurity. The project instructions included multiple links to OWASP resources, so I believe this approach was justified.

Have you left out prior research that would contradict any of your conclusions? If so, why do you feel justified in doing so?

> It may bear mentioning that the OWASP Juice Shop is an older project (ca. 2014), so its challenges map to an older version of the OWASP Top 10. That said, because cybersecurity is constantly evolving, I believe I was justified in referring only to the most recent version.

If you wrote code or scripts for your project, what did you create and why?

> I made small, targeted fixes to the vulnerabilities I tested. Notably, I committed these changes exclusively to a `hardened` branch and left the `master` (vulnerable) branch in its original state.

If you could start over, how would you approach the project? Can some part of that be added to the project now?

> If I could start over, I would definitely be more deliberate in my choice of vulnerable web app. The OWASP Juice Shop isn't really meant to be fixed, which made it less than ideal for this project. That said, I already had to start over once. That was enough.
