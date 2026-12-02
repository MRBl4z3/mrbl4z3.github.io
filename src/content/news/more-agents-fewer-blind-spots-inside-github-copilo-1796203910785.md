---
title: "More agents, fewer blind spots: Inside GitHub Copilot code review"
description: "How Copilot code review combines independent AI reviewers to find more bugs with less noise. The post More agents, fewer blind spots: Inside GitHub Copilot code review appeared first on The GitHub Blo..."
pubDate: "2026-11-30T17:30:00.000Z"
authors: ["e-learning"]
organisations: ["github"]
category: "web-development"
tags: ["github", "web-development"]
thumbnail: "https://images.unsplash.com/photo-1573804633927-bfcbcd909acd?auto=format&fit=crop&w=800&h=450&q=80"
heroImage: "https://images.unsplash.com/photo-1573804633927-bfcbcd909acd?auto=format&fit=crop&w=800&h=450&q=80"
keywords: ["github", "tech news", "developer"]
canonicalUrl: "https://blog.github.com/ai-and-ml/github-copilot/more-agents-fewer-blind-spots-inside-github-copilot-code-review/"
---

<p>Agents are writing more of our code every day, and every pull request still needs a review before it merges. Human reviewers can’t read every line of that growing volume, so teams are using AI to help.</p>
<p>An AI reviewer has to clear a hard bar, though. If it misses real bugs, nobody trusts its silence. If it buries those bugs in false alarms, nobody reads its comments.</p>
<p>Getting both right means finding actionable bugs, keeping false positives low, and holding latency and cost in check. At a fixed price, we’ve found that several smaller, independent reviewers using complementary models often outperform a single reviewer powered by a stronger model. We used that idea to rebuild Copilot code review’s Lite and Balanced tiers and to launch a new Max tier for your highest-stakes pull requests. This post explains why that works, how we turn many reviewers’ findings into one review, and how we used the idea to rebuild Copilot code review’s tiers.</p>
<h2 id="why-does-this-work-a-simple-example" tabindex="-1"><span id="h-why-does-this-work-a-simple-example"></span><a class="heading-link" href="https://blog.github.com/ai-and-ml/github-copilot/more-agents-fewer-blind-spots-inside-github-copilot-code-review/#why-does-this-work-a-simple-example">Why does this work? A simple example<span class="heading-link-symbol" aria-hidden="true"></span></a></h2>
<p>Consider a review agent with a fixed prompt, model, and set of tools. Suppose it has a 60% chance of flagging a particular bug in a pull request. It might catch that bug on one pass and miss it on the next.</p>
<p>If we run that reviewer twice, independently and in parallel, the probability that at least one run finds the bug rises to 84%, while the cost doubles. With three independent runs, the probability rises to 94%, while the cost triples.</p>
<p>More generally, if each reviewer has probability <em>p</em> of finding a particular bug, the probability that at least one of <em>n</em> independent reviewers finds it is 1 − (1 − <em>p</em>)^<em>n</em>. In our example, <em>p</em> = 0.6. The key is that only one reviewer needs to find the bug.</p>
<p>Running several reviewers also has a cost in time. Review time can increase modestly because we have to wait for the slowest reviewer to finish.</p>
<h2 id="same-model-and-mixed-model-reviews" tabindex="-1"><span id="h-same-model-and-mixed-model-reviews"></span><a class="heading-link" href="https://blog.github.com/ai-and-ml/github-copilot/more-agents-fewer-blind-spots-inside-github-copilot-code-review/#same-model-and-mixed-model-reviews">Same-model and mixed-model reviews<span class="heading-link-symbol" aria-hidden="true"></span></a></h2>
<p>Repeatedly running the same reviewer only takes us so far. We start to see diminishing returns after the third run.</p>
<p>Each model also has biases shaped by its training. Some bugs remain difficult for a given model to flag, no matter how many times it reviews a pull request. Models have particular strengths when reviewing code, and they also have specific blind spots.</p>
<p>To illustrate this, we used <a href="https://review-bench.ai/">ReviewBench</a> to measure the percentage of critical bugs found using GPT-6.1 Sol (high reasoning), Claude Opus 5.5 (high reasoning), and combinations of the two. You can read more about ReviewBench in our <a href="https://github.blog/ai-and-ml/github-copilot/reviewbench-an-open-benchmark-for-ai-code-review/">earlier blog post</a>.</p>
<p>In the chart below, the dashed line shows the highest percentage of critical bugs found at each price point by repeatedly running either GPT-6.1 Sol or Claude Opus 5.5. The solid line shows the highest percentage found by combining the two models.</p>
<p><img src="https://blog.github.com/wp-content/uploads/2026/11/mixing-benefit-critical-budget.png" alt="Step chart titled “Critical recall vs. budget.” The x-axis shows average-cost budget per PR from $0 to $3; the y-axis shows critical grounded recall from 45% to 70%. Dashed blue “Same model” and solid green “Mixing allowed” lines rise from about 51% recall at low budgets. At $3 per PR, recall is about 61% for the same model and 66% when mixing is allowed, an estimated gain of 4.70 percentage points."></p>
<p>The solid line is always at or above the dashed line, because a mix can include the single-model option. What matters is the gap between them, which shows the improvement available from mixing models. At $3 per pull request, combining these two models raises the share of critical bugs caught on ReviewBench by 4.9 percentage points, from 61.3% to 66.2%.</p>
<p>Copilot code review can draw on models from different providers, so it isn’t limited to one model family’s strengths and blind spots. That flexibility lets us pick complementary reviewers that perform best at a given price point.</p>
<h2 id="cohesive-reviews" tabindex="-1"><span id="h-cohesive-reviews"></span><a class="heading-link" href="https://blog.github.com/ai-and-ml/github-copilot/more-agents-fewer-blind-spots-inside-github-copilot-code-review/#cohesive-reviews">Cohesive reviews<span class="heading-link-symbol" aria-hidden="true"></span></a></h2>
<p>When two independent reviewers examine the same code, they may find some of the same bugs, and each may find issues the other misses. To reduce noise and avoid reporting the same issue several times, we combine their findings into one cohesive review. That means deduplicating findings and removing false positives.</p>
<p>Copilot code review uses two strategies to do this: voting and agentic aggregation.</p>
<ul>
<li><strong>Voting</strong> deduplicates the findings from all reviewers and counts how many reviewers flagged each one. Findings with fewer votes than a set threshold are suppressed, on the assumption that fewer votes signals lower confidence. Voting is fast and cost-effective, because deduplication takes only one-shot LLM calls.</li>
<li><strong>Agentic aggregation</strong> uses an agent to reconcile the findings from all reviewers into one review. The agent can curate and refine findings, resolve disagreements, and double-check that each finding is accurate. In exchange, the review takes longer and costs more.</li>
</ul>
<p>Let’s look at an example of a pull request that changes <code>src/catalog/service.py</code>, a Python file:</p>
<pre><code>from catalog import cache, repository as repo

CACHE_TTL_SECONDS = 60


def get_product(product_id):
    cached = cache.get(product_id)
    if cached is not None:
        return cached

    product = repo.find(product_id)
    if product is not None:
        cache.put(
            product_id,
            product,
            ttl_ms=CACHE_TTL_SECONDS,
        )

    return product


def rename_product(product_id, name):
    repo.rename(product_id, name)
</code></pre>
<p>Three independent reviewers examine the changes and produce these findings:</p>





























<table aria-labelledby="cohesive-reviews"><thead><tr><th scope="col">Candidate finding</th><th scope="col">Reviewer A</th><th scope="col">Reviewer B</th><th scope="col">Reviewer C</th></tr></thead><tbody><tr><td>Cache expiration uses the wrong units</td><td>X</td><td>X</td><td>X</td></tr><tr><td>Renaming a product leaves stale cached data</td><td>X</td><td></td><td>X</td></tr><tr><td>Missing products crash the endpoint</td><td></td><td></td><td>X</td></tr></tbody></table>
<p>The first two findings are true positives. The cache expects expiration times in milliseconds, and renaming a product updates the database but leaves its cached snapshot unchanged. A closer look at <code>src/api/products.py</code>, a file this pull request didn’t change, tells a different story about the third finding:</p>
<pre><code>from catalog.service import get_product


def product_endpoint(product_id):
    product = get_product(product_id)

    if product is None:
        return 404, {"error": "Not found"}

    return 200, {"name": product["name"]}
</code></pre>
<p>An existing guard already returns a 404 for a missing product, so the third finding is a false positive. Now consider what happens as we vary the voting threshold, which is the number of reviewers that must flag an issue before we show it:</p>

































<table><thead><tr><th scope="col">Threshold</th><th scope="col"># of True Positives</th><th scope="col"># of False Positives</th><th scope="col">Precision</th><th scope="col">Recall</th></tr></thead><tbody><tr><td>1</td><td>2</td><td>1</td><td>67%</td><td>100%</td></tr><tr><td>2</td><td>2</td><td>0</td><td>100%</td><td>100%</td></tr><tr><td>3</td><td>1</td><td>0</td><td>100%</td><td>50%</td></tr></tbody></table>
<p>With a threshold of one vote, we flag two real bugs and one false positive. Raising the threshold to two removes the false positive and leaves only real bugs, which raises precision. Raising it to three drops one of the real bugs, which lowers recall.</p>
<p>Voting gives us a cheap, fast, and simple way to curate findings. The challenge is choosing the right threshold, which can vary between pull requests. Agentic aggregation lets a more capable model check each finding, remove false positives, and filter out low-severity nits. In this example, an aggregator that checked <code>src/api/products.py</code> could drop the false positive and keep both real bugs, at the cost of a longer, more expensive review.</p>
<p>Voting rewards agreement and controls noise, which makes it useful when cost and latency are tight. Agentic aggregation costs more and, in our experiments, produced higher-quality findings.</p>
<h2 id="new-review-tiers" tabindex="-1"><span id="h-new-review-tiers"></span><a class="heading-link" href="https://blog.github.com/ai-and-ml/github-copilot/more-agents-fewer-blind-spots-inside-github-copilot-code-review/#new-review-tiers">New review tiers<span class="heading-link-symbol" aria-hidden="true"></span></a></h2>
<p>We used independent, complementary reviewers and aggregation to rebuild our existing Lite and Balanced tiers and to launch a new Max tier. At a high level, each tier reviews your pull request with these agents:</p>
<ul>
<li><strong>Lite:</strong> 4× GPT-5.6 Luna reviewers, combined with voting.</li>
<li><strong>Balanced:</strong> 3× GPT-6.1 Sol reviewers, combined with agentic aggregation by GPT-6 Astra.</li>
<li><strong>Max:</strong> 4× GPT-6.1 Sol, 2× Claude Opus 5.5, and 2× GPT-6 Astra reviewers, combined with agentic aggregation by GPT-6.1 Sol.</li>
</ul>
<p>To develop and iterate on the initial configurations for all three tiers, we used <a href="https://review-bench.ai/">ReviewBench</a>, a benchmark for code review agents built on representative GitHub pull requests and production-aligned metrics. We then ran several rounds of online experiments on internal and external traffic.</p>
<h3 id="how-we-measure" tabindex="-1"><span id="h-how-we-measure"></span><a class="heading-link" href="https://blog.github.com/ai-and-ml/github-copilot/more-agents-fewer-blind-spots-inside-github-copilot-code-review/#how-we-measure">How we measure<span class="heading-link-symbol" aria-hidden="true"></span></a></h3>
<ul>
<li><strong>Online experiments:</strong> In total, 1.4 million pull requests, including external ones, were involved in the online experiments to design the lite and balanced tiers between September 16 and October 7. We used 30K internal reviews within GitHub and Microsoft between October 2 and 7 to design and test the Max tier.</li>
<li><strong>Severity:</strong> Each finding is labeled critical, moderate, or low by a separate agent using a rubric. A critical comment is a concrete problem that should be fixed before merging; a moderate one is an issue that affects behavior but is unlikely to cause serious harm, while a low severity comment is one that describes a minor improvement that can safely be deferred.</li>
<li><strong>Precision:</strong> The share of findings that are real issues.</li>
<li><strong>Recall:</strong> The share of real issues that Copilot code review found. We estimate this at review time by looking at the comments and issues identified by other agents or humans and comparing them to those flagged by Copilot code review.</li>
<li><strong>Addressed/Ignored/False positive:</strong> Just as we have a separate agent label severity, we also have an agent check whether a comment was addressed or ignored. An addressed comment is one which is fixed when the pull request merges, while an ignored one is one on which a user does not act upon. A false positive is a comment that a user has explicitly indicated is incorrect or invalid.</li>
</ul>
<p>Here’s how the final tier configurations performed online:</p>
<p><img src="https://blog.github.com/wp-content/uploads/2026/11/712923590-35b634d4-ca9c-4792-9226-855673f88bb6.png" alt="Comparison table for Lite, Balanced, and Max. Online precision is 69%, 75%, and 73%; recall is 57%, 61%, and 67%; F1 is 62, 67, and 69. Findings per review are 1.24, 1.14, and 2.01, with 0.58, 0.41, and 0.75 high-severity findings. Median cost per review is $0.19, $1.18, and $7.90; median time is 4, 4, and 12 minutes."></p>
<p><em>Note: The F1 score is the harmonic mean of precision and recall and is used in ReviewBench (in an offline setting) to rank review agents.</em></p>
<h3 id="what-is-the-difference-in-coverage-and-quality" tabindex="-1"><span id="h-what-is-the-difference-in-coverage-and-quality"></span><a class="heading-link" href="https://blog.github.com/ai-and-ml/github-copilot/more-agents-fewer-blind-spots-inside-github-copilot-code-review/#what-is-the-difference-in-coverage-and-quality">What is the difference in coverage and quality?<span class="heading-link-symbol" aria-hidden="true"></span></a></h3>
<p>First, let’s compare the average number of findings per review for each tier, broken down by severity:</p>
<p><img src="https://blog.github.com/wp-content/uploads/2026/11/711862915-c91a9635-7609-4e1f-b806-d56874ec519d.png" alt="Stacked bars show average high-, medium-, and low-severity findings per review. Lite: 0.58 high, 0.47 medium, 0.18 low, total 1.24. Balanced: 0.41 high, 0.65 medium, 0.08 low, total 1.14. Max: 0.75 high, 1.09 medium, 0.17 low, total 2.01."></p>
<p>Max provides the greatest coverage, especially of critical issues, which was our goal. Lite and Balanced produce a similar total number of findings per review, and Lite produces more critical and low-severity findings. Balanced finds fewer issues than Lite, but more of them are worth fixing.</p>
<p>The chart below shows the percentage of critical and moderate findings that developers addressed, ignored, or that were classified as false positives, for each tier:</p>
<p><img src="https://blog.github.com/wp-content/uploads/2026/11/711862909-4358055c-34f2-4af2-9d46-f1940fafa4b7.png" alt="Stacked bars compare addressed, ignored, and false-positive findings for Lite, Balanced, and Max reviews. For critical findings, addressed rates are 59.9%, 70.0%, and 76.3%; for moderate findings, 63.3%, 67.7%, and 74.4%."></p>
<p>Together, these form three distinct tiers. Developers act on more findings as you move from Lite to Balanced to Max. That makes Lite better for frequent review while you’re iterating, and moving to Balanced and Max as you get closer to final.</p>
<h3 id="how-much-do-the-tiers-cost" tabindex="-1"><span id="h-how-much-do-the-tiers-cost"></span><a class="heading-link" href="https://blog.github.com/ai-and-ml/github-copilot/more-agents-fewer-blind-spots-inside-github-copilot-code-review/#how-much-do-the-tiers-cost">How much do the tiers cost?<span class="heading-link-symbol" aria-hidden="true"></span></a></h3>
<p>Each <a href="https://docs.github.com/en/copilot/concepts/agent-capabilities/agent-powered-workflows-and-operations/code-review#estimated-consumption">tier</a> targets a specific price and quality range, with target costs rising roughly 6× from one tier to the next. Lite is designed for frequent reviews as you iterate. Max is designed for a thorough pass before you merge.</p>
<p><img src="https://blog.github.com/wp-content/uploads/2026/11/711862905-1d231c24-62b9-4df2-8dcb-256d789ef704.png" alt="Three overlapping cost distributions on a logarithmic USD axis compare Lite, Balanced, and Max plans. Median costs are $0.19, $1.18, and $7.90; dashed lines mark average costs of $0.27, $1.50, and $9.27."></p>
<p>Balanced sits between them, offering a middle ground between fast iteration and a final review.</p>
<p>Max also asks more of you. It leaves about two findings per review, compared with about 1.1 to 1.2 for Lite and Balanced, so there’s more to read. It’s worth using it where a missed bug would typically cost more than the review.</p>
<h3 id="how-long-does-each-tier-take" tabindex="-1"><span id="h-how-long-does-each-tier-take"></span><a class="heading-link" href="https://blog.github.com/ai-and-ml/github-copilot/more-agents-fewer-blind-spots-inside-github-copilot-code-review/#how-long-does-each-tier-take">How long does each tier take?<span class="heading-link-symbol" aria-hidden="true"></span></a></h3>
<p>Review time matters too. Sometimes you need fast feedback while you build. Other times, correctness and thoroughness matter more than speed.</p>
<p><img src="https://blog.github.com/wp-content/uploads/2026/11/711862928-94a08254-b6f8-4683-84b9-111273f692b6.png" alt="Overlaid duration distributions compare Lite, Balanced, and Max. Median times are 3.8, 3.9, and 12.4 minutes; the 90th-percentile times are 7.3, 7.8, and 20.0 minutes."></p>
<p>Lite and Balanced typically finish in about four minutes. Max takes about 12 minutes at the median and can take 20 minutes at the 90th percentile, so it fits best as a final pass.</p>
<h3 id="just-a-starting-point" tabindex="-1"><span id="h-just-a-starting-point"></span><a class="heading-link" href="https://blog.github.com/ai-and-ml/github-copilot/more-agents-fewer-blind-spots-inside-github-copilot-code-review/#just-a-starting-point">Just a starting point<span class="heading-link-symbol" aria-hidden="true"></span></a></h3>
<p>This is a snapshot of where the tiers stand today. As new models become available and our approach improves, we’ll update each tier to deliver the best performance we can within its price range.</p>
<h2 id="next-review-effort-that-fits-the-change" tabindex="-1"><span id="h-next-review-effort-that-fits-the-change"></span><a class="heading-link" href="https://blog.github.com/ai-and-ml/github-copilot/more-agents-fewer-blind-spots-inside-github-copilot-code-review/#next-review-effort-that-fits-the-change">Next: Review effort that fits the change<span class="heading-link-symbol" aria-hidden="true"></span></a></h2>
<p>Every tier uses the same tools and review prompt. The tier sets how hard Copilot code review looks. Your repository’s context sets what it knows to look for, including your team’s conventions, the exceptions you allow, and the mistakes your reviewers keep catching.</p>
<p>Different parts of a pull request may also need different levels of attention. Some may require a frontier model, while a smaller model may be sufficient for others. We’re working toward dynamic code review, dispatching reviewers from a roster of review personas to specific parts of a pull request and tailoring the review to its needs.</p>
<p>The goal remains one useful review: more chances to catch important issues, without handing the work of sorting through findings back to you.</p>
<div class="ghd-cta" data-container="cta">
<p>Try the <a href="https://github.blog/changelog/2026-10-28-copilot-code-review-merge-with-confidence-with-max-and-approvals">Max tier</a> on your next high-stakes pull request.</p>
</div>
<h3 id="acknowledgments" tabindex="-1"><span id="h-acknowledgments"></span><a class="heading-link" href="https://blog.github.com/ai-and-ml/github-copilot/more-agents-fewer-blind-spots-inside-github-copilot-code-review/#acknowledgments">Acknowledgments<span class="heading-link-symbol" aria-hidden="true"></span></a></h3>
<p>Thank you to the science, engineering, and product teams across GitHub and Microsoft who helped make these new tiers a reality!</p>
<p>The post <a href="https://blog.github.com/ai-and-ml/github-copilot/more-agents-fewer-blind-spots-inside-github-copilot-code-review/">More agents, fewer blind spots: Inside GitHub Copilot code review</a> appeared first on <a href="https://blog.github.com">The GitHub Blog</a>.</p>

---
*Artikel ini otomatis diambil dari [GitHub Blog](https://blog.github.com/ai-and-ml/github-copilot/more-agents-fewer-blind-spots-inside-github-copilot-code-review/). Baca artikel selengkapnya di sumber asli.*
