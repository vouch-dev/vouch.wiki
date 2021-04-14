## Mitigating Fake Review Flood Attacks

> What's there to stop a malicious actor from drowning out real feedback w/ fake ones?

First, note that users share reviews via git repositories. These could be blocked at any level: repo, user account (Github, GitLab, ...), or domain. These are usually expensive things for a spammer to acquire.

Secondly, users choose which reviewers to follow. This means that the mere existence of malicious reviews doesn't hinder the system. Vouch central servers could provide recommendations for which users to follow as well as recommendations for which users to block.

Thirdly, note that review comments are classified into one of three categories: "pass", "warn", or "fail". And comments cover sections of code (lines, files, or directories). Vouch will need functionality for highlighting comments which disagree. Conflicting reviews are a bit like three-way forks in the road. If we could resolve those conflicts we could use them to evaluate reviewers. Users who provide correct comments which disagree with many users are obviously very valuable. We could weigh recommendations or reviews according to that evaluation.

Further, we could rank conflicts for resolution based on the popularity of reviewers, the number of reviews involved in the conflict, and the popularity of the dependency. This means that Vouch as an organization could resolve conflicts using official reviewers.

These are all just ideas for now. I'm happy to hear of other solutions, criticisms, or vulnerabilities.
