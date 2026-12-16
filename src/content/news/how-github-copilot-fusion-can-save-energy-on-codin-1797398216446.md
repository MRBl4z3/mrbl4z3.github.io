---
title: "How GitHub Copilot Fusion can save energy on coding agent tasks"
description: "In a new analysis with Microsoft's AI for Good Lab, Copilot Fusion used an estimated 41% less energy per attempt than the runner-up on Terminal-Bench 4.1. The post How GitHub Copilot Fusion can save e..."
pubDate: "2026-12-15T16:00:00.000Z"
authors: ["e-learning"]
organisations: ["github"]
category: "web-development"
tags: ["github", "web-development"]
thumbnail: "https://images.unsplash.com/photo-1573804633927-bfcbcd909acd?auto=format&fit=crop&w=800&h=450&q=80"
heroImage: "https://images.unsplash.com/photo-1573804633927-bfcbcd909acd?auto=format&fit=crop&w=800&h=450&q=80"
keywords: ["github", "tech news", "developer"]
canonicalUrl: "https://blog.github.com/ai-and-ml/github-copilot/how-github-copilot-fusion-can-save-energy-on-coding-agent-tasks/"
---

<p>In a new analysis with Microsoft's AI for Good Lab, Copilot Fusion used an estimated 41% less energy per attempt than the runner-up on Terminal-Bench 4.1. Here's what we found and how we measured it.</p>
<p>GitHub Copilot Fusion delivers frontier-level coding performance at a lower cost, as demonstrated by recently published benchmarks<u> </u>on <a href="https://blog.github.com/ai-and-ml/copilot-fusion-1-among-coding-agents-at-one-third-the-cost/"><u>Artificial Analysis and Terminal-Bench 4.1</u></a>.<a href="https://blog.github.com/ai-and-ml/github-copilot/how-github-copilot-fusion-can-save-energy-on-coding-agent-tasks/#ref1"><sup>[1]</sup></a><a href="https://blog.github.com/ai-and-ml/github-copilot/how-github-copilot-fusion-can-save-energy-on-coding-agent-tasks/#ref5"><sup>[5]</sup></a> New analysis suggests that the same efficiency can also reduce the energy needed to get work done while maintaining excellent coding performance.</p>
<p>This analysis estimated the energy used to complete the tasks in the Terminal 4.1 benchmark and builds on Microsoft’s AI for Good Lab’s earlier peer-reviewed work on the energy demand of large language models.<a href="https://blog.github.com/ai-and-ml/github-copilot/how-github-copilot-fusion-can-save-energy-on-coding-agent-tasks/#ref3"><sup>[3]</sup></a> We found that Copilot Fusion Max <strong>cost 58% less</strong> and used an estimated <strong>41% less energy</strong> per attempt than the runner-up at the time of the study, Opus 5.5 Max with Claude Code.</p>
<h2 id="what-copilot-fusion-does" tabindex="-1"><span id="h-what-copilot-fusion-does"></span><a class="heading-link" href="https://blog.github.com/ai-and-ml/github-copilot/how-github-copilot-fusion-can-save-energy-on-coding-agent-tasks/#what-copilot-fusion-does">What Copilot Fusion does<span class="heading-link-symbol" aria-hidden="true"></span></a></h2>
<p>Instead of picking the same model for every task in a long coding session, <a href="https://docs.github.com/en/copilot/concepts/models/copilot-fusion"><u>Copilot Fusion</u></a> decides and orchestrates which models to call and when. Sometimes one model can handle the whole task. Other times, it helps to have a second model check the work.</p>
<p>For example, in a pattern called a cascade, an efficient model drafts a solution. A second model checks the draft and decides whether to accept it or ask a stronger model to try again.<a href="https://blog.github.com/ai-and-ml/github-copilot/how-github-copilot-fusion-can-save-energy-on-coding-agent-tasks/#ref4"><sup>[4]</sup></a> That review takes energy, too. To see how the choices added up, we counted the work of all models Copilot Fusion Max used on Terminal-Bench 4.1.</p>
<h2 id="the-results-lower-estimated-energy-and-the-best-performance" tabindex="-1"><span id="h-the-results-lower-estimated-energy-and-the-best-performance"></span><a class="heading-link" href="https://blog.github.com/ai-and-ml/github-copilot/how-github-copilot-fusion-can-save-energy-on-coding-agent-tasks/#the-results-lower-estimated-energy-and-the-best-performance">The results: Lower estimated energy and the best performance<span class="heading-link-symbol" aria-hidden="true"></span></a></h2>
<p>Terminal-Bench 4.1 uses automated, task-specific tests to determine whether an agent successfully completes a coding or other computational task. Each coding agent configuration was evaluated five times on each of the same 66 tasks, for a total of 330 attempts. The reported cost and estimated energy consumption are averaged across all attempts, including unsuccessful ones.<a href="https://blog.github.com/ai-and-ml/github-copilot/how-github-copilot-fusion-can-save-energy-on-coding-agent-tasks/#ref1"><sup>[1]</sup></a></p>
<p>As Figure 1 shows, Copilot Fusion Max succeeded on <strong>235 attempts (71.2%)</strong>, averaging $6.02 and an estimated 471 watt-hours (Wh) per attempt. The runner-up at the time of analysis, Claude Code with Opus 5.5 Max, succeeded on <strong>217 attempts (65.8%)</strong> at $14.30 and, based on estimation matching to open-source models of comparable performance, 800 Wh per attempt.</p>
<p>Developers care about that benefit. In our <a href="https://github.blog/news-insights/research/developers-want-more-efficient-software-heres-what-over-1000-github-users-told-us-they-need/"><u>survey with the Yale Program on Climate Change Communication</u></a>, 80% of more than 1,000 GitHub users expressed interest in tools that make their code more energy efficient.<a href="https://blog.github.com/ai-and-ml/github-copilot/how-github-copilot-fusion-can-save-energy-on-coding-agent-tasks/#ref2"><sup>[2]</sup></a> Also, as AI adoption grows across enterprises, optimizing the energy and resource use of coding agents is becoming an increasingly resonant topic.<a href="https://blog.github.com/ai-and-ml/github-copilot/how-github-copilot-fusion-can-save-energy-on-coding-agent-tasks/#ref10"><sup>[10]</sup></a></p>
<p><img src="https://blog.github.com/media/blog/how-github-copilot-fusion-can-save-energy-on-coding-agent-tasks/cost-and-energy-per-attempt.png" alt="Cost and estimated energy per attempt on Terminal-Bench 4.1: Copilot Fusion Max costs $6.02 and uses an estimated 471 Wh, versus $14.30 and 800 Wh for the runner-up. Resolution rates are 71.2% and 65.8%, respectively."></p>
<p><em><strong>Figure 1.</strong> Copilot Fusion Max had 18 more successful attempts. We estimate energy savings of 36% to 46% per attempt when we hold the runner-up at 800 Wh. Energy is estimated based on token usage and not measured directly from telemetry, with error bars corresponding to the interquartile range (Q1-Q3) across representative model deployments.</em></p>
<p>These energy results are modeled estimates for the benchmark tasks, not telemetry readings of an individual developer's energy use. Teams often choose open-weight models, whose trained weights are publicly available. The highest-scoring entry in that group was Claude Code with Kimi K3.1 Pro. It succeeded on 197 of 330 attempts (59.7%) at $3.29 and an estimated 258 Wh per attempt.</p>
<p>Copilot Fusion Max had <strong>38 more successful attempts</strong>, a gain of 11.5 percentage points. That gain came at a higher cost and higher estimated energy use per attempt. Figure 2 shows the trade-off.</p>
<p><img src="https://blog.github.com/media/blog/how-github-copilot-fusion-can-save-energy-on-coding-agent-tasks/resolution-rate-versus-cost-and-energy.png" alt="Resolution rate versus cost and estimated energy per attempt for Copilot Fusion Max, the runner-up, and the best open-weight model. Fusion Max has the highest resolution rate, 71.2%, with lower cost and estimated energy than the runner-up but higher cost and estimated energy than the open-weight model."></p>
<p><em><strong>Figure 2.</strong> Higher points mean a greater share of successful attempts. Points farther left cost less in panel A or used less estimated electricity in panel B. The score gap rounds to 12 percentage points. Energy is estimated based on token usage and not measured directly from telemetry, with horizontal error bars corresponding to the interquartile range (Q1-Q3) across representative model deployments. Vertical bars are 95% confidence intervals for resolution rate.</em></p>
<h2 id="where-the-energy-savings-came-from" tabindex="-1"><span id="h-where-the-energy-savings-came-from"></span><a class="heading-link" href="https://blog.github.com/ai-and-ml/github-copilot/how-github-copilot-fusion-can-save-energy-on-coding-agent-tasks/#where-the-energy-savings-came-from">Where the energy savings came from<span class="heading-link-symbol" aria-hidden="true"></span></a></h2>
<p>A lower bill doesn't tell us how much electricity was used. Neither does a token count on its own. Across all its calls, Copilot Fusion Max used <strong>56% fewer tokens</strong> per attempt than the runner-up (Opus 5.5 Max with Claude Code). Yet it wrote almost as much, generating just <strong>3% fewer output tokens</strong>.</p>
<p>Most of the gap was in text the agents read, both for fresh and cached input tokens. Think of a file an agent keeps in context while it works through a bug. The first time the model reads it, the server processes that input from scratch. On later calls, the server can reuse saved work. Those cached tokens still count, but they generally take much less energy to process.</p>



































<div class="table-scroll" data-scroll-labelledby="where-the-energy-savings-came-from"><table aria-labelledby="where-the-energy-savings-came-from"><thead><tr><th scope="col"><strong>Average per attempt</strong></th><th scope="col"><strong>Copilot Fusion Max</strong></th><th scope="col"><strong>Runner-up model</strong></th><th scope="col"><strong>Best open-weight model</strong></th></tr></thead><tbody><tr><td>Fresh input tokens</td><td>557,075</td><td>744,202</td><td>323,587</td></tr><tr><td>Cached input tokens</td><td>9,852,386</td><td>23,332,368</td><td>9,180,807</td></tr><tr><td>Output tokens</td><td>261,396</td><td>269,135</td><td>80,956</td></tr><tr><td>Total tokens</td><td>10,670,857</td><td>24,345,704</td><td>9,585,350</td></tr></tbody></table></div>
<p>Counts include all calls in an attempt.</p>
<p>The best open-weight model wrote about 81,000 tokens per attempt, less than a third as many as Copilot Fusion Max. Generating tokens takes more energy than reading them, so the shorter output helps explain that model’s lower energy use at the expense of substantially reduced performance.</p>
<p>For the comparison with the runner-up, the bigger difference was <strong>which models did the work</strong>. Across 37,447 requests, lower-cost models wrote nearly two-thirds of Copilot Fusion Max’s output, substantially reducing the energy footprint.</p>
<p>We asked how much electricity Copilot Fusion Max would have used if every token had carried the runner-up’s energy cost. In that comparison, about <strong>two-thirds of the estimated savings</strong> came from Copilot Fusion’s mix of models. The rest came from differences in how many tokens the agents read, reused, and wrote. We walk through the calculation in the methodology.</p>
<p>Similarly, on a separate Artificial Analysis Coding Agent Index, Copilot Fusion Max also used about half as many tokens as Claude Code with Opus 5.5 Max and took about 40% less time per task.<a href="https://blog.github.com/ai-and-ml/github-copilot/how-github-copilot-fusion-can-save-energy-on-coding-agent-tasks/#ref5"><sup>[5]</sup></a></p>
<h2 id="try-copilot-fusion-in-your-own-tasks" tabindex="-1"><span id="h-try-copilot-fusion-in-your-own-tasks"></span><a class="heading-link" href="https://blog.github.com/ai-and-ml/github-copilot/how-github-copilot-fusion-can-save-energy-on-coding-agent-tasks/#try-copilot-fusion-in-your-own-tasks">Try Copilot Fusion in your own tasks<span class="heading-link-symbol" aria-hidden="true"></span></a></h2>
<p>Try it on tasks your team repeats. Track how often the changes pass your tests, how much review they need, and what each attempt costs. Using less electricity can also reduce emissions. The carbon benefit depends on where and when the work runs and how the electricity is generated.</p>
<div class="ghd-cta" data-container="cta">
<p>Choose <a href="https://docs.github.com/en/copilot/concepts/models/copilot-fusion"><u>Copilot Fusion</u></a> in the model picker. Try Fusion <em>Standard</em> for everyday coding, Fusion <em>High</em> for harder changes, or Fusion <em>Max</em> for tasks that need deeper reasoning.  Administrators can manage access and defaults.<a href="https://blog.github.com/ai-and-ml/github-copilot/how-github-copilot-fusion-can-save-energy-on-coding-agent-tasks/#ref4"><sup>[4]</sup></a></p>
</div>
<h2 id="methodology" tabindex="-1"><span id="h-methodology"></span><a class="heading-link" href="https://blog.github.com/ai-and-ml/github-copilot/how-github-copilot-fusion-can-save-energy-on-coding-agent-tasks/#methodology">Methodology<span class="heading-link-symbol" aria-hidden="true"></span></a></h2>
<p>The same request to a large language model can take very different amounts of electricity to serve. At higher concurrency, more requests share the energy cost of running a server. To deliver faster responses, an operator may serve fewer requests at once. The chips, software, conversation length, and cooling needs also affect the result. The ML.ENERGY Benchmark documents how serving choices affect inference energy across models and tasks.<a href="https://blog.github.com/ai-and-ml/github-copilot/how-github-copilot-fusion-can-save-energy-on-coding-agent-tasks/#ref9"><sup>[9]</sup></a></p>
<p>We adapted the LLM energy estimation method from our previously published <em>Joule</em> study to agents that can call several models on one task.<a href="https://blog.github.com/ai-and-ml/github-copilot/how-github-copilot-fusion-can-save-energy-on-coding-agent-tasks/#ref3"><sup>[3]</sup></a> We estimate the electricity used to run the <del> </del>models under common serving conditions. Actual deployments can differ, but our estimation captures a wide and reasonable range of variation in production deployments.</p>
<h3 id="count-the-work-in-each-attempt" tabindex="-1"><span id="h-count-the-work-in-each-attempt"></span><a class="heading-link" href="https://blog.github.com/ai-and-ml/github-copilot/how-github-copilot-fusion-can-save-energy-on-coding-agent-tasks/#count-the-work-in-each-attempt">Count the work in each attempt<span class="heading-link-symbol" aria-hidden="true"></span></a></h3>
<p>For Copilot Fusion Max, we used the per-model usage logs, including calls that summarize context. For the other entries, we used Terminal-Bench 4.1’s published token totals. Coverage of summary calls can differ across logs.<a href="https://blog.github.com/ai-and-ml/github-copilot/how-github-copilot-fusion-can-save-energy-on-coding-agent-tasks/#ref1"><sup>[1]</sup></a></p>
<p>For each model m, we counted output tokens (O), fresh input tokens (F), and cached input tokens (C) for an average attempt, and computed energy according to the following equation:</p>
<p><img src="https://blog.github.com/media/blog/how-github-copilot-fusion-can-save-energy-on-coding-agent-tasks/energy-equation.png" alt="E_attempt = PUE times the sum over models m of k_m times (O_m + rF_m + r times sC_m)."></p>
<p>An output token has weight 1. A fresh input token has weight <em>r</em>. A cache input token uses a fraction <em>s</em> of the energy of a fresh input token, so its weight is <em>r × s</em>. The rate <em>k<sub>m</sub></em> is the estimated Wh per output-equivalent token for that model before facility overhead. We sum across models and apply power usage effectiveness (PUE) to account for data<u> </u>center and cooling overhead.</p>
<h3 id="calibrate-against-open-weight-models" tabindex="-1"><span id="h-calibrate-against-open-weight-models"></span><a class="heading-link" href="https://blog.github.com/ai-and-ml/github-copilot/how-github-copilot-fusion-can-save-energy-on-coding-agent-tasks/#calibrate-against-open-weight-models">Calibrate against open-weight models<span class="heading-link-symbol" aria-hidden="true"></span></a></h3>
<p>We used SemiAnalysis InferenceX coding-agent traces<a href="https://blog.github.com/ai-and-ml/github-copilot/how-github-copilot-fusion-can-save-energy-on-coding-agent-tasks/#ref6"><sup>[6]</sup></a> on NVIDIA Blackwell B300 GPUs, which measures throughput and energy per token for various model and hardware combinations under realistic agentic workloads. We selected runs near 60 P90 decode tokens per second per user, interpolating between neighboring runs where needed. This meant that at the target, about 90% of requests stream at least 60 tokens per second for each user.<a href="https://blog.github.com/ai-and-ml/github-copilot/how-github-copilot-fusion-can-save-energy-on-coding-agent-tasks/#ref6"><sup>[6]</sup></a> This is a relatively low concurrency, high-speed serving, often used for agentic and reasoning workflows.</p>

























<div class="table-scroll" data-scroll-labelledby="calibrate-against-open-weight-models"><table aria-labelledby="calibrate-against-open-weight-models"><thead><tr><th scope="col"><strong>Model in the benchmark or routing logs</strong></th><th scope="col"><strong>Open-weight energy reference</strong></th></tr></thead><tbody><tr><td>Claude Sonnet 5 and 5.5</td><td>GLM-5.2</td></tr><tr><td>Claude Opus 4.8</td><td>DeepSeek V4 Pro</td></tr><tr><td>Claude Opus 5.5, GPT-6 Sol, and GPT-6.1 Sol</td><td>Kimi K3.1 Pro</td></tr><tr><td>GPT-6 Astra</td><td>Kimi K3.1 Pro, extrapolated for performance / size</td></tr></tbody></table></div>
<h3 id="relative-token-weights-and-facility-overhead" tabindex="-1"><span id="h-relative-token-weights-and-facility-overhead"></span><a class="heading-link" href="https://blog.github.com/ai-and-ml/github-copilot/how-github-copilot-fusion-can-save-energy-on-coding-agent-tasks/#relative-token-weights-and-facility-overhead">Relative token weights and facility overhead<span class="heading-link-symbol" aria-hidden="true"></span></a></h3>
<p>We used measurements from large-scale production deployments to estimate relative token weights. For example, our calibration allocates the energy of an additional output token at about 25 times that of a fresh input token in one deployment and 32 times in another. The lower end of our input range captures optimizations such as disaggregated prefill and other optimized processing of input tokens. Point estimates use mean token weights and median PUE (the total data center electricity divided by IT equipment electricity). The cached / fresh input ratio (<em>s</em>) was estimated based on reported latency reduction due to input token caching, and we consider it a conservative upper bound of energy use.</p>








































<div class="table-scroll" data-scroll-labelledby="relative-token-weights-and-facility-overhead"><table aria-labelledby="relative-token-weights-and-facility-overhead"><thead><tr><th scope="col"><strong>Parameter</strong></th><th scope="col"><strong>5th percentile</strong></th><th scope="col"><strong>Median</strong></th><th scope="col"><strong>95th percentile</strong></th><th scope="col"><strong>Point value</strong></th></tr></thead><tbody><tr><td>Fresh input / output (<em>r)</em></td><td>0.65%</td><td>3.63%</td><td>4.00%</td><td>3.10%</td></tr><tr><td>Cached / fresh input (<em>s</em>)</td><td>1.00%</td><td>6.47%</td><td>10.00%</td><td>6.09%</td></tr><tr><td>Cached input / output (<em>rs</em>)</td><td>0.016%</td><td>0.183%</td><td>0.380%</td><td>0.189%</td></tr><tr><td>PUE <u>(industry-wide range)</u><a href="https://blog.github.com/ai-and-ml/github-copilot/how-github-copilot-fusion-can-save-energy-on-coding-agent-tasks/#ref3"><sup><u>[3]</u></sup></a></td><td>1.05</td><td>1.30</td><td>1.60</td><td>1.30</td></tr></tbody></table></div>
<p>In 10,000 Monte Carlo simulations, we drew the parameter <em>r</em> and <em>s</em> independently from scaled beta distributions, multiplied them by the cache weight, and sampled PUE from a lognormal distribution. Each draw used the same values across models. The interquartile range for Copilot Fusion Max was 428–516 Wh per attempt. Holding the runner-up at 800 Wh per attempt gives an estimated savings range of 36% to 46%. This range reflects uncertainty in the  relative token energy contributions and data center overhead. Hardware and model specifications and serving concurrency could move results outside of these approximated ranges. This is an estimation of energy usage in production servings and not an exact measurement in any model provider or client.</p>
<p>InferenceX combines measured throughput with a provisioned power budget.  We use this measurement, along with the InferenceX reported served token counts for each model and power utilization, to define<em>k<sub>m</sub></em> for open-weight model. For closed models, we chose open-weight counterparts using benchmark performance, release dates, reference throughput, and size estimates and interpolate the closed-model energy footprint. CLEER describes a related matching approach. Artificial Analysis and LLM Stats provide public comparisons.<a href="https://blog.github.com/ai-and-ml/github-copilot/how-github-copilot-fusion-can-save-energy-on-coding-agent-tasks/#ref7"><sup>[7]</sup></a><a href="https://blog.github.com/ai-and-ml/github-copilot/how-github-copilot-fusion-can-save-energy-on-coding-agent-tasks/#ref8"><sup>[8]</sup></a> We used Kimi K3.1 Pro’s own benchmark for its rate. The other matches are modeling assumptions. The table above presents the referential model used for energy interpolation.</p>
<h2 id="references" tabindex="-1"><span id="h-references"></span><a class="heading-link" href="https://blog.github.com/ai-and-ml/github-copilot/how-github-copilot-fusion-can-save-energy-on-coding-agent-tasks/#references">References<span class="heading-link-symbol" aria-hidden="true"></span></a></h2>
<ol>
<li>
<p><span id="ref1"></span>Terminal-Bench 4.1. <a href="https://www.tbench.ai/"><u>Leaderboard</u></a>, November 19, 2026 snapshot. Harbor publishes the individual runs for <a href="https://hub.harborframework.com/datasets/terminal-bench/terminal-bench/5/leaderboards/4-1-0/rows/9ab09ca7-525a-4724-8d34-ba3510f13591?group=job,model"><u>Copilot Fusion Max</u></a>, <a href="https://hub.harborframework.com/datasets/terminal-bench/terminal-bench/5/leaderboards/4-1-0/rows/24f711aa-b0cc-4f09-8627-b5f70a27b73b?group=job,model"><u>Claude Code with Opus 5.5 Max</u></a>, and <a href="https://hub.harborframework.com/datasets/terminal-bench/terminal-bench/5/leaderboards/4-1-0/rows/15509703-7b48-4d53-be5d-4974ee61ad14?group=job,model"><u>Claude Code with Kimi K3.1 Pro</u></a>. The Copilot Fusion Max token breakdown comes from GitHub’s per-model logs.</p>
</li>
<li>
<p><span id="ref2"></span>GitHub and the Yale Program on Climate Change Communication. <a href="https://github.blog/news-insights/research/developers-want-more-efficient-software-heres-what-over-1000-github-users-told-us-they-need/"><u>Survey of 1,039 GitHub users on energy-efficient software</u></a>.</p>
</li>
<li>
<p><span id="ref3"></span>Oviedo et al. <a href="https://doi.org/10.1016/j.joule.2026.102430"><u>Energy use of AI inference, efficiency pathways, and test-time scaling</u></a>. Joule (2026).</p>
</li>
<li>
<p><span id="ref4"></span>GitHub Docs. <a href="https://docs.github.com/en/copilot/concepts/models/copilot-fusion"><u>About GitHub Copilot Fusion</u></a>.</p>
</li>
<li>
<p><span id="ref5"></span>Artificial Analysis. <a href="https://artificialanalysis.ai/articles/github-copilot-fusion-orchestrates-anthropic-and-openai-models-to-balance-performance-and-cost"><u>Copilot Fusion in the Coding Agent Index v2.0</u></a>. GitHub reports the timing comparison in its <a href="https://github.blog/changelog/2026-10-28-route-and-orchestrate-models-with-github-copilot-fusion/"><u>Copilot Fusion release announcement</u></a>.</p>
</li>
<li>
<p><span id="ref6"></span>SemiAnalysis. <a href="https://inferencex.semianalysis.com/about"><u>InferenceX</u><u> methodology</u></a> and <a href="https://inferencex.semianalysis.com/glossary/p90-interactivity"><u>P90 interactivity definition</u></a>. B300 data from December 1, 2026.</p>
</li>
<li>
<p><span id="ref7"></span>Sustainable AI Group. <a href="https://reports.sustainableaigroup.com/CLEER-Tech-Report/"><u>CLEER technical report</u></a>, sections 5–6.</p>
</li>
<li>
<p><span id="ref8"></span>Artificial Analysis. <a href="https://artificialanalysis.ai/leaderboards/models"><u>Model performance</u></a> and <a href="https://artificialanalysis.ai/leaderboards/providers"><u>provider throughput</u></a>. LLM Stats. <a href="https://llm-stats.com/models/compare"><u>Model comparison</u></a> and <a href="https://llm-stats.com/models/compare/glm-5.2-vs-kimi-k3.1-pro"><u>GLM-5.2 and Kimi K3.1 Pro</u></a>.</p>
</li>
<li>
<p><span id="ref9"></span>Jae-Won Chung et al. <a href="https://proceedings.neurips.cc/paper_files/paper/2025/hash/9dc510e3d7b0b3b2a58ffed7a3ad6b0f-Abstract-Datasets_and_Benchmarks_Track.html"><u>The </u><u>ML.ENERGY</u><u> Benchmark: Toward Automated Inference Energy Measurement and Optimization</u></a>. NeurIPS (2025). <a href="https://ml.energy/leaderboard/"><u>ML.ENERGY Leaderboard</u></a>.</p>
</li>
<li>
<p><span id="ref10"></span>Watershed. <a href="https://cdn.sanity.io/files/3ogo9b9g/production/2623a182a6099bf3ddb05cd17f4d23b653111a31.pdf"><u>Estimating GHG Emissions from AI Use: Framework for Corporate-Level Measurement</u></a>. October 2026 update.</p>
</li>
</ol>
<p>The post <a href="https://blog.github.com/ai-and-ml/github-copilot/how-github-copilot-fusion-can-save-energy-on-coding-agent-tasks/">How GitHub Copilot Fusion can save energy on coding agent tasks</a> appeared first on <a href="https://blog.github.com">The GitHub Blog</a>.</p>

---
*Artikel ini otomatis diambil dari [GitHub Blog](https://blog.github.com/ai-and-ml/github-copilot/how-github-copilot-fusion-can-save-energy-on-coding-agent-tasks/). Baca artikel selengkapnya di sumber asli.*
