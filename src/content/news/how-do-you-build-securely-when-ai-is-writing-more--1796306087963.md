---
title: "How do you build securely when AI is writing more of the code?"
description: "AI writes more code, faster, but security still needs your judgment. See how GitHub combines static and AI-powered security analysis, right where you work. The post How do you build securely when AI i..."
pubDate: "2026-12-02T18:30:34.000Z"
authors: ["e-learning"]
organisations: ["github"]
category: "web-development"
tags: ["github", "web-development"]
thumbnail: "https://images.unsplash.com/photo-1573804633927-bfcbcd909acd?auto=format&fit=crop&w=800&h=450&q=80"
heroImage: "https://images.unsplash.com/photo-1573804633927-bfcbcd909acd?auto=format&fit=crop&w=800&h=450&q=80"
keywords: ["github", "tech news", "developer"]
canonicalUrl: "https://blog.github.com/security/application-security/how-do-you-build-securely-when-ai-is-writing-more-of-the-code/"
---

<p>Your agent has finished making a change. The tests pass, and the code looks plausible, but you don't have the time to closely review every line. How do you know what you're shipping is secure?</p>
<p>AI agents are accelerating software development, but they can also unintentionally introduce vulnerable code, expose secrets, or suggest nonexistent dependencies. As AI-generated code scales across repositories and languages, security becomes increasingly critical. From January to October 2026, GitHub detected over 200 million vulnerabilities, based on internal data. This represents a 100% increase year over year, underscoring the growing need to secure code at scale.</p>
<p>Keeping your application secure means checking code as you build, reviewing changes before they merge, and looking for risks across the wider project. That's why GitHub combines <a href="https://github.blog/changelog/2025-10-28-copilot-coding-agent-now-automatically-validates-code-security-and-quality/?utm_source=agentic-security-blog-security-check-changelog&#x26;utm_medium=blog&#x26;utm_campaign=post-universe-2026">built-in security checks</a> with different kinds of analysis and gives you ways to investigate findings and apply fixes where you're already coding.</p>
<p>Let's follow a change from the agent session to the pull request and the wider codebase. Along the way, you'll see how to build security into your own development workflow on GitHub. These aren't one-time checks or growing backlogs of findings. Instead, it's an ongoing process of finding vulnerabilities followed by evaluating and applying suggested fixes, without switching between disconnected tools.</p>
<h2 id="the-agent-says-its-done-what-did-it-miss" tabindex="-1"><span id="h-the-agent-says-it-s-done-what-did-it-miss"></span><a class="heading-link" href="https://blog.github.com/security/application-security/how-do-you-build-securely-when-ai-is-writing-more-of-the-code/#the-agent-says-its-done-what-did-it-miss">The agent says it's done. What did it miss?<span class="heading-link-symbol" aria-hidden="true"></span></a></h2>
<p>Just because an agent says it's finished the work doesn't mean it's safe. Your change can pass every test and still carry a security risk.</p>
<p>Consider an example where your agent updates a PHP search endpoint and builds the database query by inserting the search text directly into the SQL. Ordinary searches still work, so you'd only catch the problem by reading the code closely and asking why the agent built the query that way. But that search text could change the SQL itself and give attackers a way to access your data.</p>
<p>Reading every line to find a problem like this is slow, and these kinds of errors are easy to miss. A <a href="https://github.blog/changelog/2026-07-14-security-reviews-now-available-in-the-github-copilot-app/?utm_source=agentic-security-blog-local-security-review-changelog&#x26;utm_medium=blog&#x26;utm_campaign=post-universe-2026">local security review</a> can do that first pass for you. Before you open a pull request, run <code>/security-review</code> in the Copilot app, Copilot CLI, or Copilot Chat in VS Code on your active changes.</p>
<p>The review returns prioritized findings and remediation suggestions. It's focused on your local changes, not a full repository audit, and the review itself doesn't edit your code. You can ask Copilot to explain a finding or try a fix in your working copy.</p>
<p>For your PHP endpoint, the review could flag SQL injection. As a fix, it might suggest a parameterized query, which keeps the SQL instructions separate from the user's search value. You can then apply the fix and test that ordinary searches still work and crafted input can no longer alter the query.</p>
<h2 id="your-pull-request-is-open-what-could-still-slip-through" tabindex="-1"><span id="h-your-pull-request-is-open-what-could-still-slip-through"></span><a class="heading-link" href="https://blog.github.com/security/application-security/how-do-you-build-securely-when-ai-is-writing-more-of-the-code/#your-pull-request-is-open-what-could-still-slip-through">Your pull request is open. What could still slip through?<span class="heading-link-symbol" aria-hidden="true"></span></a></h2>
<p>While a local review is valuable, the pull request is the next checkpoint, and it has its own weak spot: reviewers can suggest and commit changes of their own, and any one of them could introduce a new risk. Your team still needs a check that runs on every pull request before code gets merged.</p>
<p>CodeQL is the foundation of GitHub Code Security's pull request checks. Complementary AI-powered scanning builds on that base, extending coverage to additional languages and vulnerability patterns.</p>
<p>These two kinds of analysis work in different ways:</p>
<ul>
<li>CodeQL builds a database representing the code, then runs queries over that representation to identify potential problems. Its default query suite is designed for high precision and few false positives.</li>
<li><a href="https://docs.github.com/en/enterprise-cloud@latest/code-security/concepts/code-scanning/ai-powered-security-detections?utm_source=agentic-security-blog-ai-scan-docs&#x26;utm_medium=blog&#x26;utm_campaign=post-universe-2026">AI Scanning</a> uses agents to explore the repository and reason about how the code works. Rather than relying only on predefined queries, it can investigate unfamiliar attack patterns and vulnerabilities in business logic, including in additional languages outside CodeQL's coverage.</li>
</ul>
<p>In our example, PHP is one of those additional languages outside of CodeQL's coverage. AI Scanning checks the endpoint on the pull request and any findings come with suggested fixes for you or your reviewers to evaluate.</p>
<h2 id="what-about-the-code-you-didnt-touch" tabindex="-1"><span id="h-what-about-the-code-you-didn-t-touch"></span><a class="heading-link" href="https://blog.github.com/security/application-security/how-do-you-build-securely-when-ai-is-writing-more-of-the-code/#what-about-the-code-you-didnt-touch">What about the code you didn't touch?<span class="heading-link-symbol" aria-hidden="true"></span></a></h2>
<p>Pull request checks examine code that's new or changing, but they don't scan what's already there. Older code can go unchecked for months or years, and even code that appeared to be safe when it shipped may not hold up as attackers find new techniques.</p>
<p>In our example, an older part of the application builds database queries too, and nobody has changed it in months. It may carry the same kind of risk as the endpoint you just fixed, and no pull request will ever bring it up for review.</p>
<p>To look at code like that, if you have write access to a repository, you can run <a href="https://docs.github.com/en/enterprise-cloud@latest/code-security/concepts/code-scanning/ai-scan-for-repositories?utm_source=agentic-security-blog-standard-ai-scan-docs&#x26;utm_medium=blog&#x26;utm_campaign=post-universe-2026">Standard AI Scan</a> on its default branch.</p>
<p>The scan uses a proprietary harness with multiple models when available. Rather than reading every file in full, its agent searches the project and selects files and functions to examine within a time budget. It can examine languages CodeQL supports as well as those outside its coverage.</p>
<p>When the scan finishes, findings from the repository AI Scan appear alongside CodeQL alerts in the code scanning backlog. When CodeQL alerts already cover the same issue, AI Scan suppresses the duplicate findings.</p>
<p>From there, you can assign these alerts, link issues, include them in <a href="https://docs.github.com/en/code-security/concepts/security-at-scale/about-security-campaigns?utm_source=agentic-security-blog-security-campaign-docs&#x26;utm_medium=blog&#x26;utm_campaign=post-universe-2026">security campaigns</a>, and use supported autofix workflows.</p>
<p>If you're working in the Copilot app, the <a href="https://docs.github.com/en/copilot/how-tos/github-copilot-app/view-and-fix-security-alerts?utm_source=agentic-security-blog-gh-security-extension-docs&#x26;utm_medium=blog&#x26;utm_campaign=post-universe-2026">GitHub security extension</a> brings all code scanning alerts into a security canvas. You can find alerts, ask Copilot to explain them, and work on fixes without leaving the app. The same canvas supports the local security review we used earlier, so you can check new changes and act on existing alerts in one place.</p>
<p><img src="https://blog.github.com/media/blog/how-do-you-build-securely-when-ai-is-writing-more-of-the-code/image-1.png" alt="The security canvas in the GitHub Copilot app showing local security review and code scanning findings"></p>
<h2 id="your-critical-project-warrants-another-look" tabindex="-1"><span id="h-your-critical-project-warrants-another-look"></span><a class="heading-link" href="https://blog.github.com/security/application-security/how-do-you-build-securely-when-ai-is-writing-more-of-the-code/#your-critical-project-warrants-another-look">Your critical project warrants another look<span class="heading-link-symbol" aria-hidden="true"></span></a></h2>
<p>For most work, the checks you've seen so far are enough. But regular scanning is built to work within practical limits, such as time and scope. In some situations, such as a major release or an audit, you can't afford to leave any stone unturned.</p>
<p>Suppose the example application is approaching a critical release. You've checked the endpoint and scanned the wider codebase, but the stakes of this release call for the most thorough investigation possible before shipping.</p>
<p>Deep Scan, which is powered by Microsoft's <a href="https://github.blog/open-source/maintainers/maintainers-dont-need-more-ai-bug-reports-they-need-fixes/?utm_source=agentic-security-blog-mdash-blog&#x26;utm_medium=blog&#x26;utm_campaign=post-universe-2026">Codename MDASH</a> and currently in private preview, is intended for higher-attention situations such as release testing and audits. Like Standard AI Scan, you run it on a repository with a click.</p>
<p>CodeQL, Standard AI Scan, and Deep Scan alerts all share the same backlog and come with fix suggestions. Agentic autofix works across all three, as well as partner tools, helping you turn findings into fixes within a shared workflow.</p>
<h2 id="build-with-security-in-the-loop" tabindex="-1"><span id="h-build-with-security-in-the-loop"></span><a class="heading-link" href="https://blog.github.com/security/application-security/how-do-you-build-securely-when-ai-is-writing-more-of-the-code/#build-with-security-in-the-loop">Build with security in the loop<span class="heading-link-symbol" aria-hidden="true"></span></a></h2>
<p>Whether you're writing code yourself or working with an agent, these security checks help you evaluate what you're building from your first local change through to the codebase you maintain. You can use focused, local reviews while you build, complementary CodeQL and AI-powered analysis on pull requests, and broader, hybrid scans to look beyond what's recently changed, all within the same GitHub workflow.</p>
<p>No single green check certifies the whole codebase, but together, these approaches give you more chances to find issues and provide a clearer path from a finding to a fix you have reviewed.</p>

























<table aria-labelledby="build-with-security-in-the-loop"><thead><tr><th scope="col">Feature</th><th scope="col">When to use it</th></tr></thead><tbody><tr><td>Local security review (<code>/security-review</code>)</td><td>Review your active changes for vulnerabilities before opening a pull request.</td></tr><tr><td>CodeQL and AI Scanning</td><td>Check pull requests for vulnerabilities in new or changed code before merging.</td></tr><tr><td>Standard AI Scan</td><td>Scan your repository's default branch for risks in code that hasn't changed recently.</td></tr><tr><td>Deep Scan</td><td>Run a more thorough scan for higher-attention situations, such as release testing or an audit.</td></tr></tbody></table>
<h2 id="put-security-into-your-next-change" tabindex="-1"><span id="h-put-security-into-your-next-change"></span><a class="heading-link" href="https://blog.github.com/security/application-security/how-do-you-build-securely-when-ai-is-writing-more-of-the-code/#put-security-into-your-next-change">Put security into your next change<span class="heading-link-symbol" aria-hidden="true"></span></a></h2>
<p>Next time you work with an agent, <a href="https://docs.github.com/en/copilot/how-tos/github-copilot-app/agent-sessions?utm_source=agentic-security-blog-security-review-app-docs&#x26;utm_medium=blog&#x26;utm_campaign=post-universe-2026#using-security-review-in-app-sessions">run <code>/security-review</code></a> in the Copilot app, Copilot CLI, or Copilot Chat in VS Code to check your changes for vulnerabilities before opening a pull request.</p>
<p>The post <a href="https://blog.github.com/security/application-security/how-do-you-build-securely-when-ai-is-writing-more-of-the-code/">How do you build securely when AI is writing more of the code?</a> appeared first on <a href="https://blog.github.com">The GitHub Blog</a>.</p>

---
*Artikel ini otomatis diambil dari [GitHub Blog](https://blog.github.com/security/application-security/how-do-you-build-securely-when-ai-is-writing-more-of-the-code/). Baca artikel selengkapnya di sumber asli.*
