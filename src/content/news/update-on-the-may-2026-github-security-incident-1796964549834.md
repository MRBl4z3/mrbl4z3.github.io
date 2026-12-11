---
title: "Update on the May 2026 GitHub security incident"
description: "We have completed our review of this incident. In this post, we’re sharing the root cause, impact, and what we’re changing. The post Update on the May 2026 GitHub security incident appeared first on T..."
pubDate: "2026-12-10T22:01:44.000Z"
authors: ["e-learning"]
organisations: ["github"]
category: "web-development"
tags: ["github", "web-development"]
thumbnail: "https://images.unsplash.com/photo-1573804633927-bfcbcd909acd?auto=format&fit=crop&w=800&h=450&q=80"
heroImage: "https://images.unsplash.com/photo-1573804633927-bfcbcd909acd?auto=format&fit=crop&w=800&h=450&q=80"
keywords: ["github", "tech news", "developer"]
canonicalUrl: "https://blog.github.com/security/update-on-the-may-2026-github-security-incident/"
---

<p>GitHub is publishing this update of a <a href="https://github.blog/security/investigating-unauthorized-access-to-githubs-internal-repositories/">previously reported May 2026 data exfiltration incident</a> to provide customers and the broader community with a clear account of what happened, what we learned, and the actions we have taken to protect our systems from similar threats.</p>
<p>We are publishing this update now because we have completed the extensive review of the data copied during the incident and notified affected customers. Given the size of the data set, we engaged a third-party firm to review it comprehensively, which took time but was essential to understanding what information was exposed and identifying all affected customers.</p>
<p>Our goal is to be factual and transparent about the incident while avoiding speculation beyond the evidence available to us.  Based on our review, we do not expect to identify additional impact.  If that changes, we will notify affected customers directly and update this post. Here’s what we know:</p>
<h2 id="summary" tabindex="-1"><span id="h-summary"></span><a class="heading-link" href="https://blog.github.com/security/update-on-the-may-2026-github-security-incident/#summary">Summary<span class="heading-link-symbol" aria-hidden="true"></span></a></h2>
<ul>
<li>On May 18, 2026, an attacker stole a GitHub CLI OAuth token from a GitHub employee's laptop through a malicious release of a widely used third-party Visual Studio Code extension, Nx Console (nrwl.angular-console v18.95.0).</li>
<li>Using that token, and credentials obtained with it, the attacker copied approximately 4,300 GitHub-internal repositories (updated from the approximately 3,800 we reported in May, following further forensic analysis) and ran unauthorized GitHub Actions workflows in 11 internal repositories to extract the secrets available to those workflows.</li>
<li>The activity was assessed as limited to the exfiltration of GitHub-internal repositories and querying our internal GitHub API and Slack workspace for secrets. No data hosted within customer enterprises, organizations, or repositories was impacted. Further, the investigation found no evidence that the attacker accessed customer enterprises, organizations, or repositories, or the data stored in them.</li>
<li>In May, we revoked and rotated all potentially exposed credentials, including the GitHub Enterprise Server update-package signing key. Guidance was published on May 26, 2026, requesting <a href="https://github.blog/security/investigating-unauthorized-access-to-githubs-internal-repositories/">GHES administrators rotate GPG public keys</a>.</li>
<li>We consider the incident contained as of May 23, 2026.</li>
<li>A third party has now completed its review of the affected repository content.  Some of GitHub’s own internal repositories contained a limited amount of customer-provided information, primarily operational and administrative information, which in some cases included personal information such as names and business contact details.</li>
<li>Following that review, on  December 10, 2026, the GitHub Security team notified affected enterprise customers directly. If your organization’s designated security contact has not been contacted by the GitHub Security Team, the review has not identified customer-provided information associated with your organization's account.</li>
</ul>
<h2 id="what-you-should-do" tabindex="-1"><span id="h-what-you-should-do"></span><a class="heading-link" href="https://blog.github.com/security/update-on-the-may-2026-github-security-incident/#what-you-should-do">What you should do<span class="heading-link-symbol" aria-hidden="true"></span></a></h2>
<ul>
<li>Most customers do not need to take any action.</li>
<li>If you received a notification from GitHub about this incident, please follow the guidance in that notice.</li>
<li>GitHub Enterprise Server administrators: Follow the <a href="https://github.blog/security/investigating-unauthorized-access-to-githubs-internal-repositories/">guidance previously published on May 26, 2026</a>, which includes instructions for rotating GPG public keys in your instance.</li>
<li>If you or your developers use Nx Console, confirm that v18.95.0 was never installed. If it was, follow the <a href="https://github.com/nrwl/nx-console/security/advisories/GHSA-c9j4-9m59-847w">Nx advisory</a>  and rotate any credentials that were available on that machine.</li>
</ul>
<h2 id="what-happened" tabindex="-1"><span id="h-what-happened"></span><a class="heading-link" href="https://blog.github.com/security/update-on-the-may-2026-github-security-incident/#what-happened">What happened<span class="heading-link-symbol" aria-hidden="true"></span></a></h2>
<p>Nx Console is a popular open-source VS Code extension. On May 18, a malicious version (v18.95.0) was published to the Visual Studio Marketplace as part of a <a href="https://nx.dev/blog/nx-console-v18-95-0-postmortem">broader supply-chain attack against the Nx ecosystem</a>. The malicious version was designed to harvest credentials from developer environments.</p>
<p>A GitHub employee had Nx Console installed, and the extension updated automatically to the malicious version. At approximately 15:21 UTC, it collected the employee's GitHub CLI OAuth token and sent it to attacker-controlled infrastructure.</p>
<p>Within minutes, the attacker used the token to push GitHub Actions workflows to internal GitHub repositories. These workflows printed the repository and organization secrets available to them, and the attacker then deleted the workflow runs to remove the logs. Over the following hours, the attacker repeated this technique using the original token and bot-account credentials obtained from the first workflows, affecting 11 internal repositories in total. Audit-log records of the secrets passed to each workflow run allowed us to identify exactly which secrets were exposed, despite the deleted logs.</p>
<p>Between 16:48 and 17:47 UTC, the attacker first used the stolen token to download 3,566 private internal repositories as archives and cloned several more. Additional cloning with compromised bot credentials brought the total to approximately 4,300 private internal repositories.</p>
<p>On May 19 and 20, the attacker used a small number of exposed credentials, including an internal automation account token and several Slack bot tokens, to query our internal GitHub API and Slack workspace for additional secrets. Canary tokens—digital decoys deployed by GitHub and designed to trigger an alert when accessed or used—alerted us to this activity. We then revoked the credentials and removed the affected Slack apps.</p>
<h2 id="detection" tabindex="-1"><span id="h-detection"></span><a class="heading-link" href="https://blog.github.com/security/update-on-the-may-2026-github-security-incident/#detection">Detection<span class="heading-link-symbol" aria-hidden="true"></span></a></h2>
<p>Our automated detections flagged the combination of workflow-run deletions and bulk repository archive downloads at 16:45 UTC, about 85 minutes after the initial compromise and just as the bulk download began. Our incident response team took over at 17:58 UTC. Initial analysis showed GitHub Actions jobs that dumped repo secrets via the compromised credential. Follow-on detections identified the attacker's use of compromised bot credentials, the internal automation token, and the Slack canary tokens, which helped us scope the incident as it developed.</p>
<h2 id="timeline" tabindex="-1"><span id="h-timeline"></span><a class="heading-link" href="https://blog.github.com/security/update-on-the-may-2026-github-security-incident/#timeline">Timeline<span class="heading-link-symbol" aria-hidden="true"></span></a></h2>













































































<table aria-labelledby="timeline"><thead><tr><th scope="col">Time (UTC)</th><th scope="col">Event</th></tr></thead><tbody><tr><td>May 18, 15:21</td><td>Malicious extension harvests the employee's GitHub CLI token. First unauthorized workflows run.</td></tr><tr><td>May 18, 16:45</td><td>Automated detection fires on workflow-run deletions and archive downloads.</td></tr><tr><td>May 18, 16:48–17:47</td><td>Bulk download of internal repositories.</td></tr><tr><td>May 18, 17:58</td><td>Incident response engaged; incident opened at 18:03.</td></tr><tr><td>May 18, 19:57–22:55</td><td>Attacker runs additional secret-extraction workflows using compromised bot credentials.</td></tr><tr><td>May 18, 19:58</td><td>CSIRT revokes compromised OAuth token.</td></tr><tr><td>May 19, 01:25</td><td>Attacker publicly claims responsibility.</td></tr><tr><td>May 19</td><td><a href="https://x.com/github/status/2056884788179726685?lang=en">Initial GitHub public statement</a> issued.</td></tr><tr><td>May 20</td><td><a href="https://blog.github.com/security/investigating-unauthorized-access-to-githubs-internal-repositories/">Initial GitHub public blog post</a> published.</td></tr><tr><td>May 19–20</td><td>Attacker uses exposed tokens to query internal API and Slack; canary tokens alert us. Affected Slack apps removed.</td></tr><tr><td>May 20, 18:57</td><td>Production deployments paused while high-risk credentials are rotated.</td></tr><tr><td>May 20, 20:27</td><td>Primary compromised credentials confirmed revoked.</td></tr><tr><td>May 21, 03:13</td><td>Deployment pause lifted (about 8 hours).</td></tr><tr><td>May 21</td><td>Affected laptop reimaged.</td></tr><tr><td>May 23</td><td>GHES update-package signing key rotation begins.</td></tr><tr><td>May 23</td><td>Incident confirmed contained.</td></tr><tr><td>May 26</td><td><a href="https://blog.github.com/security/investigating-unauthorized-access-to-githubs-internal-repositories/">Updated GitHub public blog post</a> published.</td></tr></tbody></table>
<h2 id="how-we-responded" tabindex="-1"><span id="h-how-we-responded"></span><a class="heading-link" href="https://blog.github.com/security/update-on-the-may-2026-github-security-incident/#how-we-responded">How we responded<span class="heading-link-symbol" aria-hidden="true"></span></a></h2>
<p>To stop the attack and prevent further unauthorized access, we revoked the compromised credentials, isolated the affected laptop, and removed the affected Slack apps.</p>
<p>Once we confirmed data had been exfiltrated, we immediately began assessing potential impact, focusing on identifying customer exposure, vulnerabilities in exfiltrated code, and stolen secrets. This initial review included credential scanning, and framework risk review to assess the risks created by a threat actor’s access to infrastructure and internal repository information. Due to the size of the data set, we then engaged a third-party firm to review the content comprehensively, including to identify customer-provided and personal information.</p>
<p>Our response included work across the following areas:</p>
<ul>
<li><strong>Credentials</strong>: We treated every secret that was exposed to an affected workflow or present in a copied repository as compromised, without waiting to confirm whether each had been used. We revoked the stolen token and bot credentials first, then rotated remaining secrets in order of privilege. To avoid disrupting production while high-risk credentials were changing, we paused deployments for about eight hours on May 20–21.</li>
<li><strong>Endpoint</strong>: We isolated the affected laptop, preserved evidence, and reimaged it. We searched our fleet for the malicious extension version and addressed one additional affected device found through that search.</li>
<li><strong>GitHub Enterprise Server signing key</strong>: One copied repository contained the <a href="https://github.blog/security/investigating-unauthorized-access-to-githubs-internal-repositories">private key used to sign GitHub Enterprise Server update packages</a>. We rotated this key out of band, ahead of the normal patch cycle.</li>
<li><strong>Internal source code</strong>: We treated copied source code as exposed and scanned the affected repositories with AI-assisted code scanning. We found a limited number of vulnerabilities and addressed them through our standard vulnerability management process.   We also scanned our full auditable open source dependency set. None of the findings were determined to be reachable or externally exposed, and none provide an unauthenticated attacker a direct path into a GitHub production service.</li>
<li><strong>Edge hardening</strong>: Because the copied repositories included load balancer and cache configuration, we proactively strengthened our defenses against denial-of-service attempts, including stricter authorization-format validation at the load balancer, cache hardening, full token authentication at the edge, and tuned detection thresholds.</li>
</ul>
<h2 id="impact-to-customers" tabindex="-1"><span id="h-impact-to-customers"></span><a class="heading-link" href="https://blog.github.com/security/update-on-the-may-2026-github-security-incident/#impact-to-customers">Impact to customers<span class="heading-link-symbol" aria-hidden="true"></span></a></h2>
<p>We found no evidence that the attacker accessed data in customer enterprises, organizations, or repositories. The activity we observed was limited to GitHub's internal repositories, internal credentials, and internal Slack workspace.</p>
<p>Our review found a limited amount of customer-provided information in GitHub-owned internal repositories. It was primarily operational and administrative, such as account setup, support, platform administration, and configuration details. We have contacted affected customers directly.</p>
<h2 id="what-were-changing" tabindex="-1"><span id="h-what-we-re-changing"></span><a class="heading-link" href="https://blog.github.com/security/update-on-the-may-2026-github-security-incident/#what-were-changing">What we're changing<span class="heading-link-symbol" aria-hidden="true"></span></a></h2>
<ul>
<li><strong>Developer extensions</strong>: We are enforcing an allowlist and auto-update controls for VS Code extensions on employee devices.</li>
<li><strong>Faster token revocation</strong>: We are building automatic revocation of tokens that show anomalous behavior, such as bulk cloning from a new location.</li>
<li><strong>Tamper-resistant workflow logs</strong>: We are making it impossible to erase the forensic record of a GitHub Actions workflow run by deleting it.</li>
<li><strong>Supply-chain hardening</strong>: We have pinned third-party Actions to full commit SHAs across about 1,950 internal repositories, enforced by policy since June 10.</li>
<li><strong>Chat integrations</strong>: We are restricting GitHub-owned Slack apps to trusted networks so that stolen bot tokens cannot be used elsewhere.</li>
<li><strong>Partner containment requests</strong>: We have defined a process for account actions requested by partners that includes notifying account holders and revoking credentials before any account is restored.</li>
<li><strong>Internal data handling</strong>: We are expanding classification and review of the information stored in internal repositories.</li>
</ul>
<h2 id="learnings-to-share" tabindex="-1"><span id="h-learnings-to-share"></span><a class="heading-link" href="https://blog.github.com/security/update-on-the-may-2026-github-security-incident/#learnings-to-share">Learnings to share<span class="heading-link-symbol" aria-hidden="true"></span></a></h2>
<p>Two things we learned may help other teams. First, developer tools and editor extensions run with the same access as the developer, so treat them as supply-chain dependencies with the same scrutiny as code dependencies. Second, deactivating a Slack app or using “reinstall” in its settings does not change its OAuth token. To rotate the token, uninstall the app from the workspace completely and install it again.</p>
<p>We recognize that security incidents can affect customer trust even when customer systems and data are not directly compromised. We’ll continue to strengthen our defenses to protect our customers and our systems as threats evolve.</p>
<p>When a security incident occurs, we’ll investigate it thoroughly and give our customers and community a clear account of what we know and what we’re still working to understand. By sharing our findings publicly, we hope to help others apply those lessons to their own security practices and make the software ecosystem safer for everyone.</p>
<p>The post <a href="https://blog.github.com/security/update-on-the-may-2026-github-security-incident/">Update on the May 2026 GitHub security incident</a> appeared first on <a href="https://blog.github.com">The GitHub Blog</a>.</p>

---
*Artikel ini otomatis diambil dari [GitHub Blog](https://blog.github.com/security/update-on-the-may-2026-github-security-incident/). Baca artikel selengkapnya di sumber asli.*
