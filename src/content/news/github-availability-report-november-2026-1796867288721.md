---
title: "GitHub availability report: November 2026"
description: "In November, we experienced five incidents that resulted in degraded performance across GitHub services. The post GitHub availability report: November 2026 appeared first on The GitHub Blog...."
pubDate: "2026-12-10T01:36:41.000Z"
authors: ["e-learning"]
organisations: ["github"]
category: "web-development"
tags: ["github", "web-development"]
thumbnail: "https://images.unsplash.com/photo-1573804633927-bfcbcd909acd?auto=format&fit=crop&w=800&h=450&q=80"
heroImage: "https://images.unsplash.com/photo-1573804633927-bfcbcd909acd?auto=format&fit=crop&w=800&h=450&q=80"
keywords: ["github", "tech news", "developer"]
canonicalUrl: "https://blog.github.com/news-insights/company-news/github-availability-report-november-2026/"
---

<p>We continue to share monthly updates on the work behind GitHub's availability and reliability.</p>
<p><strong>The short version of November</strong>: Now, github.com runs mostly on independently scalable Azure capacity and has started serving traffic from a second Azure region. Incidents in mid-November and early December showed that we still have to find and remove the new limits that come with new infrastructure.</p>
<p>The biggest milestone came on Saturday, December 5. We moved six tightly coupled core databases to Azure Central US together, including the ones behind repositories, issues, pull requests, and sign-in. We chose a low-traffic weekend window and moved the related background work at the same time. The next weekday peak was uneventful. With that move, 46 of 51 production MySQL primaries now run in Azure, up from 32 at the start of November. Of the remaining five, four will move this month. The last one supports Git storage, and we expect it to move in January.</p>
<p>Most customer requests now run on that footprint. Before the December 5 move, Central US served a peak of 78.6% of requests to GitHub's core application, and the latest reading after the move puts it at roughly 90%. Since March, traffic to migrated services has more than doubled. To stay ahead of that growth, we expanded each of the nine Central US Kubernetes clusters from 880 to 1,030 nodes and nearly doubled load-balancer capacity.</p>
<p>On December 1, East US 3 served its first production traffic. It is still small, at about 1% of github.com traffic and read requests only. We are working to grow it to roughly 30% of read traffic by year end.</p>
<p>We also added ways to contain failures. Priority-based load shedding is now deployed at every compute site. In a planned production test limited to staff repositories, it rejected lower-priority requests while Git clones and pages serving issues and pull requests stayed available. We also ran one database move as a disaster-recovery exercise. It recovered in 4 minutes and 40 seconds with no data loss, against a one-hour target.</p>
<p>This period was not smooth, though. The incidents outlined below highlight that there is still work to do. While moving fully to Azure unlocks the capacity we need, we will continue to invest in architectural improvements centered on isolation, efficiency and scale.</p>
<p>The principle remains the same: <strong>availability, then capacity, then features</strong>.</p>
<h2 id="november-09-1812-utc-lasting-47-minutes" tabindex="-1"><span id="h-november-09-18-12-utc-lasting-47-minutes"></span><a class="heading-link" href="https://blog.github.com/news-insights/company-news/github-availability-report-november-2026/#november-09-1812-utc-lasting-47-minutes">November 09 18:12 UTC (lasting 47 minutes)<span class="heading-link-symbol" aria-hidden="true"></span></a></h2>
<p><img src="https://blog.github.com/media/blog/github-availability-report-november-2026/0-nov9-actions-workflow-runs-failing.png" alt="Line chart of failing workflow runs from 17:50 to 19:14. Failures rise from 0% around 18:07 to a peak of about 63% at 18:15, fluctuate around 40–50% until 18:29, then fall to near 0% by 18:35 and remain there. A shaded region labeled “impact” spans roughly 18:07–18:59."></p>
<h3 id="impact-summary" tabindex="-1"><span id="h-impact-summary"></span><a class="heading-link" href="https://blog.github.com/news-insights/company-news/github-availability-report-november-2026/#impact-summary">Impact summary<span class="heading-link-symbol" aria-hidden="true"></span></a></h3>
<p><strong>Duration</strong>: Approximately 52 minutes.</p>
<p>Customers may have seen GitHub Actions workflow runs that failed to start, stopped updating partway through, or showed the wrong status. At the worst point, 65% of workflow runs were affected. Services that depend on actions were also degraded, including webhooks, GitHub Pages deployments, Copilot code review, and GitHub Enterprise Importer migrations.</p>
<p>After actions recovered, some workflow runs and jobs affected by the incident were still holding their concurrency group. For customers using concurrency groups, this blocked new runs or jobs in the same group until the affected runs were released.</p>
<h3 id="what-went-wrong-and-why" tabindex="-1"><span id="h-what-went-wrong-and-why"></span><a class="heading-link" href="https://blog.github.com/news-insights/company-news/github-availability-report-november-2026/#what-went-wrong-and-why">What went wrong and why?<span class="heading-link-symbol" aria-hidden="true"></span></a></h3>
<p>During a planned migration of a core actions database to a new cloud region, we shifted actions service traffic to the new region in stages while actively monitoring each one. As more traffic shifted, requests exceeded GitHub’s configured internal rate limits and capacity in the new region, causing a large share of them to be rejected. These limits were set too low prior to the migration because of a change in the scope of the rate limit counters in the new region compared to the original datacenters.</p>
<p>Our services retried those requests, but they did not treat rate-limit responses as failures, causing them to keep retrying rather than backing off. The retries sent even more traffic to a region that was already over its limits, and more requests were rejected. As a result, GitHub Actions could not reliably create or update workflow runs, and many runs failed, along with the services that depend on actions.</p>
<h3 id="how-did-we-respond" tabindex="-1"><span id="h-how-did-we-respond"></span><a class="heading-link" href="https://blog.github.com/news-insights/company-news/github-availability-report-november-2026/#how-did-we-respond">How did we respond?<span class="heading-link-symbol" aria-hidden="true"></span></a></h3>
<ol>
<li>As traffic moved to the new region, engineers saw that the service handling these requests had reached its maximum server count, and they raised the maximum to add more servers.</li>
<li>When workflow runs started failing, we posted a public status update for actions, and later marked webhooks and pages as degraded.</li>
<li>We confirmed that requests were exceeding the new region's rate limits. The quickest way to get back under those limits was to shift part of the traffic back to the original region. Requests then came back under the rate limits, and failures dropped.</li>
<li>Once actions, webhooks, and pages recovered, we marked the incident mitigated and then resolved it.</li>
<li>After the incident, we raised the rate limits and capacity in the new region and gradually shifted the traffic back. We also released the runs that were still holding their concurrency groups, so new runs in those groups could proceed.</li>
</ol>
<h3 id="how-are-we-making-incidents-like-this-less-likely-or-less-impactful" tabindex="-1"><span id="h-how-are-we-making-incidents-like-this-less-likely-or-less-impactful"></span><a class="heading-link" href="https://blog.github.com/news-insights/company-news/github-availability-report-november-2026/#how-are-we-making-incidents-like-this-less-likely-or-less-impactful">How are we making incidents like this less likely or less impactful?<span class="heading-link-symbol" aria-hidden="true"></span></a></h3>
<ul>
<li>We’ve added more checks to our migration process to confirm the new region's capacity and rate limits can handle actions and other relevant traffic before migration.  We have completed multiple migrations since, with no similar issues.</li>
<li>We are updating actions services to back off retries on this class of rate-limit errors, so retries don't add to the load.</li>
<li>We are improving our control plane for rate limits to more quickly and safely make changes.</li>
</ul>
<h2 id="november-10-1610-utc-lasting-1-hour-and-45-minutes" tabindex="-1"><span id="h-november-10-16-10-utc-lasting-1-hour-and-45-minutes"></span><a class="heading-link" href="https://blog.github.com/news-insights/company-news/github-availability-report-november-2026/#november-10-1610-utc-lasting-1-hour-and-45-minutes">November 10 16:10 UTC (lasting 1 hour and 45 minutes)<span class="heading-link-symbol" aria-hidden="true"></span></a></h2>
<h3 id="impact-summary-1" tabindex="-1"><a class="heading-link" href="https://blog.github.com/news-insights/company-news/github-availability-report-november-2026/#impact-summary-1">Impact summary<span class="heading-link-symbol" aria-hidden="true"></span></a></h3>
<p><strong>Duration</strong>: Approximately 3 hours.</p>
<p>Customers may have seen slow or failed page loads for pull requests and repositories, delays when updating or merging pull requests, and slower Git fetches. Some GitHub Actions workflows triggered by pull requests started late, typically by 1.5 to 3.5 minutes and by up to 10 minutes. At the worst point, about 7% of workflow events were delayed. A small share of pull request events did not start their workflows and needed to be re-triggered.</p>
<h3 id="what-went-wrong-and-why-1" tabindex="-1"><a class="heading-link" href="https://blog.github.com/news-insights/company-news/github-availability-report-november-2026/#what-went-wrong-and-why-1">What went wrong and why?<span class="heading-link-symbol" aria-hidden="true"></span></a></h3>
<p>The servers that store repository data became overloaded during peak traffic. A change was introduced that caused a background job to run much more frequently than necessary, causing increased load on those servers.</p>
<h3 id="how-did-we-respond-1" tabindex="-1"><a class="heading-link" href="https://blog.github.com/news-insights/company-news/github-availability-report-november-2026/#how-did-we-respond-1">How did we respond?<span class="heading-link-symbol" aria-hidden="true"></span></a></h3>
<ol>
<li>Alerts flagged slow pull request pages and slow responses from our repository servers. We traced the slowdowns to overload on those servers, declared an incident, and posted a public status update.</li>
<li>We fixed the background job change, which had caused the job to repeat work it had already done, and temporarily paused other non-urgent background jobs. Together, these steps substantially reduced the load on our repository servers.</li>
<li>Actions recovered, followed by pull requests and repository pages, and we resolved the incident.</li>
</ol>
<h3 id="how-are-we-making-incidents-like-this-less-likely-or-less-impactful-1" tabindex="-1"><a class="heading-link" href="https://blog.github.com/news-insights/company-news/github-availability-report-november-2026/#how-are-we-making-incidents-like-this-less-likely-or-less-impactful-1">How are we making incidents like this less likely or less impactful?<span class="heading-link-symbol" aria-hidden="true"></span></a></h3>
<ul>
<li>We built a control that lets us quickly turn off the affected background job if it adds too much load.</li>
<li>Additional storage capacity was provisioned to provide head room.</li>
<li>We are adding job concurrency controls to ensure a limit the impact of a single job overloading backend system resources.</li>
</ul>
<h2 id="november-11-2048-utc-lasting-33-minutes" tabindex="-1"><span id="h-november-11-20-48-utc-lasting-33-minutes"></span><a class="heading-link" href="https://blog.github.com/news-insights/company-news/github-availability-report-november-2026/#november-11-2048-utc-lasting-33-minutes">November 11 20:48 UTC (lasting 33 minutes)<span class="heading-link-symbol" aria-hidden="true"></span></a></h2>
<h3 id="impact-summary-2" tabindex="-1"><a class="heading-link" href="https://blog.github.com/news-insights/company-news/github-availability-report-november-2026/#impact-summary-2">Impact summary<span class="heading-link-symbol" aria-hidden="true"></span></a></h3>
<p><strong>Duration</strong>: Approximately 57 minutes.</p>
<p>Customers may have seen GitHub Actions workflow runs that were delayed or failed to start, with nearly all newly triggered runs affected for most of the incident. Approximately 3.4 million runs that failed to start remained pending and could not be canceled, which in some cases blocked pull request merges. GitHub Pages, Copilot, webhooks, and the GitHub Apps API were also disrupted, with delays, errors, or slower responses.</p>
<p>For GitHub Enterprise Cloud customers with data residency in the affected region, some webhook events were delivered but not recorded for future reference via UI or API.</p>
<h3 id="what-went-wrong-and-why-2" tabindex="-1"><a class="heading-link" href="https://blog.github.com/news-insights/company-news/github-availability-report-november-2026/#what-went-wrong-and-why-2">What went wrong and why?<span class="heading-link-symbol" aria-hidden="true"></span></a></h3>
<p>The incident began with a regional outage in Azure Cosmos DB. A configuration change to the service's gateways in one region exposed a latent race condition under a specific high-load traffic pattern, causing the gateways to crash. Requests to databases in that region timed out or failed until the change was rolled back.</p>
<p>The outage affected several GitHub services that use Cosmos DB, including actions and webhooks. Actions could not complete the database writes needed to create new workflow runs, so runs stalled partway through creation, and our services recovered as the rollback completed.</p>
<h3 id="how-did-we-respond-2" tabindex="-1"><a class="heading-link" href="https://blog.github.com/news-insights/company-news/github-availability-report-november-2026/#how-did-we-respond-2">How did we respond?<span class="heading-link-symbol" aria-hidden="true"></span></a></h3>
<ol>
<li>Our alerts flagged rising database latency and errors for webhooks within minutes, followed by delayed workflow run starts in actions.</li>
<li>We traced the errors to connection timeouts against databases in one region, escalated to Cosmos DB and confirmed that it had an active regional outage.</li>
<li>While Cosmos DB worked on  a mitigation, we started preparing to fail the affected actions databases over to a secondary region. However, our services began recovering as Cosmos DB rolled back its change, so the failover was not needed.</li>
<li>Once run creation recovered, actions began starting the workflow runs and Pages builds that were delayed during the outage, and we resolved the incident after actions caught up.</li>
<li>After the incident, we canceled the partially created runs that were left behind, so they no longer appear pending or block pull request merges.</li>
</ol>
<h3 id="how-are-we-making-incidents-like-this-less-likely-or-less-impactful-2" tabindex="-1"><a class="heading-link" href="https://blog.github.com/news-insights/company-news/github-availability-report-november-2026/#how-are-we-making-incidents-like-this-less-likely-or-less-impactful-2">How are we making incidents like this less likely or less impactful?<span class="heading-link-symbol" aria-hidden="true"></span></a></h3>
<ul>
<li>We updated actions so that if a workflow run fails to start, it now shows a failed status instead of remaining pending and requiring manual cleanup.</li>
<li>We are strengthening our ability to quickly fail over actions and webhooks to another region, so our services remain available during a regional outage.</li>
<li>We are improving our recovery tools, so runs and checks affected by similar incidents can be cleared quickly once service is restored.</li>
</ul>
<h2 id="november-25-0008-utc-lasting-1-hour-and-7-minutes" tabindex="-1"><span id="h-november-25-00-08-utc-lasting-1-hour-and-7-minutes"></span><a class="heading-link" href="https://blog.github.com/news-insights/company-news/github-availability-report-november-2026/#november-25-0008-utc-lasting-1-hour-and-7-minutes">November 25 00:08 UTC (lasting 1 hour and 7 minutes)<span class="heading-link-symbol" aria-hidden="true"></span></a></h2>
<h3 id="impact-summary-3" tabindex="-1"><a class="heading-link" href="https://blog.github.com/news-insights/company-news/github-availability-report-november-2026/#impact-summary-3">Impact summary<span class="heading-link-symbol" aria-hidden="true"></span></a></h3>
<p><strong>Duration</strong>: Approximately 2 hours.</p>
<p>Customers in every region using GitHub Copilot in their editors may have found that some inline code completions and Next Edit Suggestions did not appear as they typed, because the requests behind them failed. On average, 34.2% of those requests failed, peaking at 51.6%.</p>
<h3 id="what-went-wrong-and-why-3" tabindex="-1"><a class="heading-link" href="https://blog.github.com/news-insights/company-news/github-availability-report-november-2026/#what-went-wrong-and-why-3">What went wrong and why?<span class="heading-link-symbol" aria-hidden="true"></span></a></h3>
<p>This incident was caused by an account-wide setting change with a model provider that unintentionally enabled a new feature on the custom models behind code completions and Next Edit Suggestions. We asked the provider to make the change, expecting, as they did, that the setting would apply only to models that supported the feature. Instead, the setting included our custom models, which were not prepared to run with the feature on. As a result, the affected servers crashed on startup in every region at once and entered a crash loop, causing failures in code completion and Next Edit Suggestions requests.</p>
<h3 id="how-did-we-respond-3" tabindex="-1"><a class="heading-link" href="https://blog.github.com/news-insights/company-news/github-availability-report-november-2026/#how-did-we-respond-3">How did we respond?<span class="heading-link-symbol" aria-hidden="true"></span></a></h3>
<ol>
<li>Our alerts detected rising failures for code completions and Next Edit Suggestions, and we declared an incident. As a precaution, we rolled back a recent update to our service. However, failures continued, which ruled the update out as the cause.</li>
<li>Direct tests against our custom models also failed, which confirmed the failure was with our model provider rather than in our service, and we escalated to them.</li>
<li>We worked with our provider to trace the failures to the new feature, and they turned off the setting.</li>
<li>Failures began to fall within about 10 minutes and continued to drop as the change propagated to every region.</li>
<li>Once most requests were succeeding again, we posted a public update that a mitigation was in place. We continued to monitor until service returned to normal in every region and then resolved the incident.</li>
</ol>
<h3 id="how-are-we-making-incidents-like-this-less-likely-or-less-impactful-3" tabindex="-1"><a class="heading-link" href="https://blog.github.com/news-insights/company-news/github-availability-report-november-2026/#how-are-we-making-incidents-like-this-less-likely-or-less-impactful-3">How are we making incidents like this less likely or less impactful?<span class="heading-link-symbol" aria-hidden="true"></span></a></h3>
<ul>
<li>We will update how changes to our account with our model provider are rolled out, so that each change is applied in stages and verified at each stage before it moves to the next.</li>
</ul>
<h2 id="november-25-1555-utc-lasting-57-minutes" tabindex="-1"><span id="h-november-25-15-55-utc-lasting-57-minutes"></span><a class="heading-link" href="https://blog.github.com/news-insights/company-news/github-availability-report-november-2026/#november-25-1555-utc-lasting-57-minutes">November 25 15:55 UTC (lasting 57 minutes)<span class="heading-link-symbol" aria-hidden="true"></span></a></h2>
<h3 id="impact-summary-4" tabindex="-1"><a class="heading-link" href="https://blog.github.com/news-insights/company-news/github-availability-report-november-2026/#impact-summary-4">Impact summary<span class="heading-link-symbol" aria-hidden="true"></span></a></h3>
<p><strong>Duration</strong>: Approximately 53 minutes.</p>
<p>Customers may have seen errors and slow responses across GitHub.com and the API, most often when saving changes. Pull requests, issues, and pushes over SSH were hit hardest. On average, 3.92% of requests to GitHub.com and 2.09% of API requests failed, peaking at 17.3% and 4.4%, respectively. Actions, webhooks, GitHub Pages, and GitHub Packages also saw errors or delays, and GitHub Enterprise Importer migrations were paused.</p>
<h3 id="what-went-wrong-and-why-4" tabindex="-1"><a class="heading-link" href="https://blog.github.com/news-insights/company-news/github-availability-report-november-2026/#what-went-wrong-and-why-4">What went wrong and why?<span class="heading-link-symbol" aria-hidden="true"></span></a></h3>
<p>This incident was caused by an overload in the proxy that manages connections to one of our databases. The overload began after a brief pause in writes on that database, and the proxy could not recover on its own. The pause occurred when the database started a new change log file, a routine step that is normally almost instant but this time blocked writes for far longer than usual.</p>
<p>The proxy maintains a shared pool of database connections. During the pause, in-flight writes could not commit, so their connections stayed in use and the proxy exhausted its connection pool. Instead of failing new requests fast, the proxy held each one to wait for a connection, so the number of held requests grew rapidly. Tracking that many held requests saturated the proxy's CPU, which slowed how quickly the proxy completed requests and released connections. As a result, the proxy stayed overloaded even after database writes resumed.</p>
<h3 id="how-did-we-respond-4" tabindex="-1"><a class="heading-link" href="https://blog.github.com/news-insights/company-news/github-availability-report-november-2026/#how-did-we-respond-4">How did we respond?<span class="heading-link-symbol" aria-hidden="true"></span></a></h3>
<ol>
<li>After our alerts detected rising errors, we declared an incident and began investigating. We traced the errors to the database proxy, which had exhausted its connection pool when the errors began and had not recovered.</li>
<li>To reduce load on the database, we paused some background jobs and GitHub Enterprise Importer migrations. Load dropped, but the proxy remained overloaded and errors continued.</li>
<li>To clear the overloaded state, we failed the database over, which reset the proxy's connections. The proxy recovered, and errors stopped.</li>
<li>Pull requests, issues, actions, pages, and the other affected services then recovered, and we updated the status page as each one returned to normal. After monitoring to confirm stability, we resolved the incident.</li>
</ol>
<h3 id="how-are-we-making-incidents-like-this-less-likely-or-less-impactful-4" tabindex="-1"><a class="heading-link" href="https://blog.github.com/news-insights/company-news/github-availability-report-november-2026/#how-are-we-making-incidents-like-this-less-likely-or-less-impactful-4">How are we making incidents like this less likely or less impactful?<span class="heading-link-symbol" aria-hidden="true"></span></a></h3>
<ul>
<li>We shortened how long our database proxies hold new requests when no connection is available, so they can recover on their own after a brief pause in database writes.</li>
<li>We added more processing capacity to our database proxies, so they can handle a sudden increase in held requests and keep releasing connections quickly.</li>
<li>We made the affected database's change log files larger, so it starts new ones less often and is less likely to pause writes.</li>
</ul>
<hr>
<p>Follow our <a href="https://www.githubstatus.com/">status page</a> for real-time updates on status changes and post-incident recaps. To learn more about what we’re working on, check out the engineering section on the <a href="https://github.blog/category/engineering/">GitHub Blog</a>.</p>
<p>The post <a href="https://blog.github.com/news-insights/company-news/github-availability-report-november-2026/">GitHub availability report: November 2026</a> appeared first on <a href="https://blog.github.com">The GitHub Blog</a>.</p>

---
*Artikel ini otomatis diambil dari [GitHub Blog](https://blog.github.com/news-insights/company-news/github-availability-report-november-2026/). Baca artikel selengkapnya di sumber asli.*
