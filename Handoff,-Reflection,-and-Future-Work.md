## Handoff, Reflection, and Future Work

### Limitations

The OWASP Juice Shop has three main limitations in the context of this project:

1. Port 3000 is hardcoded in ~100 files. This means running the vulnerable and hardened versions side by side requires containerization (e.g., Docker), which is difficult to set up.
2. While some challenges do have additional "coding" challenges, these only cover identifying the offending code and the best fixes; the app isn't intended to support actually implementing the fixes. This is evident in the case of the Password Strength challenge.
3. The vulnerable version is functionally equivalent to the [public instance](https://demo.owasp-juice.shop/) of the OWASP Juice Shop; however, the hardened version still has over 100 vulnerabilities, so it's not hosted on the public internet.

### Reflection

I began working on this project in week 5 of the 2nd 10-week term in a 3-term sequence, without teammates or the preparation from the previous term. The scope was adjusted to account for this; however, it was still a confusing, stressful experience (compounded by my mental health struggles at the time). I appreciate the flexibility I was afforded, but I regret that I wasn't able to do better work.

If I could have started over, I would have been more deliberate in my choice of vulnerable web app. I did consider it, but given how stressful starting over once was, I couldn't justify starting over again with even less time.

I withdrew from my previous team because I had unresolved questions about my teammate's use of GenAI, and the instructor and I agreed the breakdown in trust and communication was too great for us to continue working together. My previous project was [Glimmr](https://github.com/frostel-osu/cs46x-glimmr), a concept I had worked on across 3 teams, 4 terms, and 2 years. I plan to continue working on it in my free time.

### Next Steps

This project required that I cover 3-5 of the top 10 security risks. By the end of the 2nd term, I had covered 3. By the end of the 3rd term, I had covered 5. If I had had more time, I would have worked on the stretch goal: evaluate how difficult different hashing algorithms are to break.