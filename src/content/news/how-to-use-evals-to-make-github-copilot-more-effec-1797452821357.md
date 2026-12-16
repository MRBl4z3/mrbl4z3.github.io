---
title: "How to use evals to make GitHub Copilot more effective"
description: "This step-by-step guide will help you make and improve the skills you use every day. The post How to use evals to make GitHub Copilot more effective appeared first on The GitHub Blog...."
pubDate: "2026-12-16T17:31:44.000Z"
authors: ["e-learning"]
organisations: ["github"]
category: "web-development"
tags: ["github", "web-development"]
thumbnail: "https://images.unsplash.com/photo-1573804633927-bfcbcd909acd?auto=format&fit=crop&w=800&h=450&q=80"
heroImage: "https://images.unsplash.com/photo-1573804633927-bfcbcd909acd?auto=format&fit=crop&w=800&h=450&q=80"
keywords: ["github", "tech news", "developer"]
canonicalUrl: "https://blog.github.com/ai-and-ml/github-copilot/how-to-use-evals-to-make-github-copilot-more-effective/"
---

<p>You use skills to get GitHub Copilot to handle your recurring tasks. But how do you know a skill actually gets every part of the job right, with different inputs and different models? An eval checks that. It runs your task and compares the results to what you expect.</p>
<p>In this walkthrough, you'll pick a task from your own work, or use our example, and decide what a good result looks like. You'll use <a href="https://aka.ms/evals/from-blog">GitHub Copilot Evals</a> to turn those expectations into an eval. Then you'll build the skill, run the eval to see what needs fixing, and use GitHub Copilot Evals to help fix it. You'll also compare how your skill performs with different models to see which one works best with it.</p>
<p>GitHub Copilot Evals lets you create, run, and review evals by chatting with Copilot. The GitHub Copilot Evals Canvas gives you another way to do the same things: draft and save evals, run them, and read the results.</p>
<aside class="ghd-aside" aria-labelledby="evaluate-a-skill-you-already-use">
<h3 id="evaluate-a-skill-you-already-use" tabindex="-1"><span id="h-evaluate-a-skill-you-already-use"></span><a class="heading-link" href="https://blog.github.com/ai-and-ml/github-copilot/how-to-use-evals-to-make-github-copilot-more-effective/#evaluate-a-skill-you-already-use">Evaluate a skill you already use<span class="heading-link-symbol" aria-hidden="true"></span></a></h3><p>Use this guide to evaluate an existing skill. Even if you use it every day, it's worth writing down the job the skill does (or at least the job you think it does), what a good result looks like, and your success criteria.
Those become an eval that shows whether the skill really does all of that, and does it consistently.</p>
</aside>
<h2 id="before-you-begin" tabindex="-1"><span id="h-before-you-begin"></span><a class="heading-link" href="https://blog.github.com/ai-and-ml/github-copilot/how-to-use-evals-to-make-github-copilot-more-effective/#before-you-begin">Before you begin<span class="heading-link-symbol" aria-hidden="true"></span></a></h2>
<ul>
<li><strong>Install the tools:</strong> Follow the <a href="https://aka.ms/evals/getting-started/from-blog">GitHub Copilot Evals getting started guide</a> for the VS Code extension, VS Code Agents, Visual Studio, the GitHub Copilot app, or Copilot CLI. Pick your tool on that page.</li>
<li><strong>Open your project:</strong> Open and trust a local project folder. You'll save the skill and eval there.
<ul>
<li>If you're evaluating an existing skill, open the project folder that has its files. If the skill is only installed in your Copilot settings, you can copy its folder into your project.</li>
<li>GitHub Copilot app only: start a session attached to that folder rather than a standalone chat. If the Canvas asks you to choose a project folder, choose the same one. If your chat is attached to a different folder, start a new session in the right one.</li>
</ul>
</li>
<li><strong>Know the costs:</strong> Running an eval uses your Copilot AI credits. So do graders that ask an AI model to judge the result, such as whether a summary is clear. By default, nothing runs without your approval, so you can review the tools, permissions, and costs first.</li>
</ul>
<h2 id="1-define-your-task" tabindex="-1"><span id="h-1-define-your-task"></span><a class="heading-link" href="https://blog.github.com/ai-and-ml/github-copilot/how-to-use-evals-to-make-github-copilot-more-effective/#1-define-your-task">1. Define your task<span class="heading-link-symbol" aria-hidden="true"></span></a></h2>
<h3 id="pick-a-recurring-task" tabindex="-1"><span id="h-pick-a-recurring-task"></span><a class="heading-link" href="https://blog.github.com/ai-and-ml/github-copilot/how-to-use-evals-to-make-github-copilot-more-effective/#pick-a-recurring-task">Pick a recurring task<span class="heading-link-symbol" aria-hidden="true"></span></a></h3>
<p>Think about a task you do regularly, especially one where you repeat instructions or make corrections, such as preparing your weekly update, summarizing meeting notes into action items, or reviewing a pull request description. Use one you already have in mind, ask Copilot to find one in your past sessions, or choose a task handled by a skill you already use.</p>
<p>If you want Copilot to find a task in your past sessions, ask:</p>
<pre data-scroll-label="Text code"><code class="hljs language-text">Look through my recent Copilot sessions. Which tasks do I ask for most
often, and what do I keep repeating or correcting each time? Suggest two or
three and show me the sessions each one is based on.
</code></pre>
<p>Pick one job whose result you can judge yourself. If Copilot doesn't find a task you want to use, pick one yourself or use the meeting-notes example below.</p>
<h3 id="write-down-the-job-and-success-criteria" tabindex="-1"><span id="h-write-down-the-job-and-success-criteria"></span><a class="heading-link" href="https://blog.github.com/ai-and-ml/github-copilot/how-to-use-evals-to-make-github-copilot-more-effective/#write-down-the-job-and-success-criteria">Write down the job and success criteria<span class="heading-link-symbol" aria-hidden="true"></span></a></h3>
<p>Before building anything, get clear on what the job is and what a good result looks like. Copilot can draft this for you.</p>
<p>Give Copilot real examples to work from. Paste the prompt you usually use, or name your skill, plus two or three real inputs, including one where you had to correct the result. If Copilot found your task in past sessions, it can use those instead.</p>
<p><strong>Ask Copilot</strong>, and type your task on the first line:</p>
<pre data-scroll-label="Text code"><code class="hljs language-text">&#x3C;fill in with your chosen task>

For this task, write a job description based on the examples I've shared or
how I've done it before. Include:

- Job to be done: when I need it, what Copilot should do, and why it
  helps me
- What I'll provide: the inputs, files, or context it needs
- What I want back: the result
- Success criteria: what the result must include, get right, and avoid, and
  what's only nice to have
- Missing or unclear information: what to do instead of guessing

Also pick two or three real inputs from those examples or my past sessions,
including one where I had to correct the result.
</code></pre>
<p>Read the job description Copilot writes and fix anything that's wrong. You know what a good result looks like. Make each criterion specific enough that you could look at a result and tell whether it passes. For example, "Fits in five bullets or fewer" gives you a clear way to check "Keep it short." For an existing skill, start with what you need from the result. If the criteria only repeat the skill's instructions, you might miss something the skill leaves out.</p>
<details>
<summary><strong>Example: A skill that turns meeting notes into action items</strong></summary>
<p>If you are using this example as your task, paste it into the chat instead of the prompt above, along with notes from a recent meeting or two. If you don't have any notes handy, you can ask Copilot to write two short sample meeting notes.</p>
<pre data-scroll-label="Text code"><code class="hljs language-text">The task I picked: Turn meeting notes into action items. Keep this job
description for the next steps. Don't do the task or build anything yet.

- Job to be done: After a meeting, turn my notes into a list of action items
  so nothing gets dropped.
- What I'll provide: My raw meeting notes.
- What I want back: A bulleted list of action items.
- Success criteria:
  - Lists every task someone agreed to do.
  - Gives each item an owner, and a due date when the notes mention one.
  - Leaves out discussion that isn't a task.
  - Nice to have: groups items by owner.
- Missing or unclear information: If a task has no owner, mark it "Owner
  needed" instead of guessing.

Also suggest two or three test inputs, including notes where one task
has no owner.
</code></pre>
<p>From this, Copilot might suggest using notes from a planning meeting and notes where one task has no owner. A grader could be "Every action item names an owner or says Owner needed."</p>
</details>
<h2 id="2-build-the-eval" tabindex="-1"><span id="h-2-build-the-eval"></span><a class="heading-link" href="https://blog.github.com/ai-and-ml/github-copilot/how-to-use-evals-to-make-github-copilot-more-effective/#2-build-the-eval">2. Build the eval<span class="heading-link-symbol" aria-hidden="true"></span></a></h2>
<h3 id="create-an-eval-with-copilot" tabindex="-1"><span id="h-create-an-eval-with-copilot"></span><a class="heading-link" href="https://blog.github.com/ai-and-ml/github-copilot/how-to-use-evals-to-make-github-copilot-more-effective/#create-an-eval-with-copilot">Create an eval with Copilot<span class="heading-link-symbol" aria-hidden="true"></span></a></h3>
<p>An eval in GitHub Copilot Evals tests a skill, so it needs a skill to point at. That's why you start with an empty skill: a <code>SKILL.md</code> with only a name and a short description. Then you write the eval, so you know what the skill has to get right before you write its instructions.</p>
<p>If you're starting a new skill, <strong>in the same chat, ask Copilot:</strong></p>
<pre data-scroll-label="Text code"><code class="hljs language-text">Create an empty skill with the right name for this task. Don't add any
instructions yet.
</code></pre>
<p>Then, <strong>in the same chat, ask Copilot:</strong></p>
<pre data-scroll-label="Text code"><code class="hljs language-text">Use GitHub Copilot Evals to create an eval for a skill that handles this
task, based on the job description we wrote.
</code></pre>
<p>If you picked a skill you already use, <strong>ask Copilot this instead:</strong></p>
<pre data-scroll-label="Text code"><code class="hljs language-text">Use GitHub Copilot Evals to create an eval for my skill, based on the job
description we wrote.
</code></pre>
<p>Copilot will usually suggest a few test cases and ask which ones the eval should cover. Pick the ones that match your real work. Copilot then creates the eval and saves it in your project. It has two main parts:</p>
<ul>
<li><strong>Stimuli:</strong> your test cases. Each stimulus is one of your sample inputs paired with a request.</li>
<li><strong>Graders:</strong> rules listed under each stimulus that decide whether a result meets your criteria.</li>
</ul>
<h3 id="review-the-eval-before-you-run-it" tabindex="-1"><span id="h-review-the-eval-before-you-run-it"></span><a class="heading-link" href="https://blog.github.com/ai-and-ml/github-copilot/how-to-use-evals-to-make-github-copilot-more-effective/#review-the-eval-before-you-run-it">Review the eval before you run it<span class="heading-link-symbol" aria-hidden="true"></span></a></h3>
<p>Review the eval Copilot wrote, including its stimuli and graders. Ask Copilot to explain anything you're not sure about, and to change anything that doesn't match your criteria. Check that:</p>
<ul>
<li>The test cases look like your real work.</li>
<li>Missing an essential requirement causes a grader to fail.</li>
<li>A correct answer still passes if it's worded differently or includes an extra detail from the input.</li>
<li>A grader records whether Copilot used your skill. Keep the skill's name out of the test requests so Copilot has to pick it up on its own, as it would in your normal work.</li>
</ul>
<p>If you started with an empty skill, you can <strong>ask Copilot:</strong></p>
<pre data-scroll-label="Text code"><code class="hljs language-text">Run the eval now.
</code></pre>
<p>This shows what Copilot can already handle on its own, and what the skill needs to help it with.</p>
<h2 id="3-build-the-skill-to-pass-the-eval" tabindex="-1"><span id="h-3-build-the-skill-to-pass-the-eval"></span><a class="heading-link" href="https://blog.github.com/ai-and-ml/github-copilot/how-to-use-evals-to-make-github-copilot-more-effective/#3-build-the-skill-to-pass-the-eval">3. Build the skill to pass the eval<span class="heading-link-symbol" aria-hidden="true"></span></a></h2>
<p>You have a skill and an eval. If you're starting from an empty skill, <strong>ask Copilot:</strong></p>
<pre data-scroll-label="Text code"><code class="hljs language-text">Now write the skill and run the eval.
</code></pre>
<p>If you picked a skill you already use, <strong>ask Copilot this instead:</strong></p>
<pre data-scroll-label="Text code"><code class="hljs language-text">Run the eval on my skill.
</code></pre>
<h3 id="review-the-results" tabindex="-1"><span id="h-review-the-results"></span><a class="heading-link" href="https://blog.github.com/ai-and-ml/github-copilot/how-to-use-evals-to-make-github-copilot-more-effective/#review-the-results">Review the results<span class="heading-link-symbol" aria-hidden="true"></span></a></h3>
<p>Copilot runs the eval once and shows you the results. You can read the results in the Canvas. Ask Copilot to open it if it isn't already open. You can also ask Copilot to walk through the results in chat.</p>
<p>Make sure the model answered each test case, then read its answers alongside the graders. A passing grader can miss a weak answer.</p>
<h3 id="fix-what-fails" tabindex="-1"><span id="h-fix-what-fails"></span><a class="heading-link" href="https://blog.github.com/ai-and-ml/github-copilot/how-to-use-evals-to-make-github-copilot-more-effective/#fix-what-fails">Fix what fails<span class="heading-link-symbol" aria-hidden="true"></span></a></h3>
<p>If any graders fail, or the eval couldn't run, figure out why before making changes. A failure can mean the skill needs work. It can also mean the eval needs fixing: a grader is too strict, unclear, or wrong, a test case doesn't match your real work, or something in the eval kept it from running. <strong>Ask Copilot:</strong></p>
<pre data-scroll-label="Text code"><code class="hljs language-text">Review the results with me. For each failure, tell me whether the skill or
the eval needs to change.
</code></pre>
<p>For each failure, decide what needs to change. Only change a grader or test case when it doesn't match your success criteria or your real work. Then <strong>ask Copilot:</strong></p>
<pre data-scroll-label="Text code"><code class="hljs language-text">Make one focused improvement based on the review, to the skill, or to the
eval if it couldn't run or doesn't match my success criteria. Then run the
eval again.
</code></pre>
<p>Look at the edit and the new results. In the Canvas, you can compare this run with your first run side by side to see what improved. Keep the change if it helps, or ask Copilot to undo it. Then repeat the prompt to fix the next failure until the eval passes. If you're OK with letting Copilot iterate on its own, add "Keep going until the eval passes" to the prompt.</p>
<h3 id="check-that-it-passes-consistently" tabindex="-1"><span id="h-check-that-it-passes-consistently"></span><a class="heading-link" href="https://blog.github.com/ai-and-ml/github-copilot/how-to-use-evals-to-make-github-copilot-more-effective/#check-that-it-passes-consistently">Check that it passes consistently<span class="heading-link-symbol" aria-hidden="true"></span></a></h3>
<p>When the eval passes, check that Copilot hasn't weakened the graders or copied details from your test cases into the skill. Either can make a weak skill look better.</p>
<p>AI output can vary, so one passing run is limited evidence. <strong>Ask Copilot:</strong></p>
<pre data-scroll-label="Text code"><code class="hljs language-text">Run the eval three more times to check that the skill passes consistently.
</code></pre>
<p>If any run fails, go back to <strong>Fix what fails</strong>.</p>
<h2 id="bonus-compare-models" tabindex="-1"><span id="h-bonus-compare-models"></span><a class="heading-link" href="https://blog.github.com/ai-and-ml/github-copilot/how-to-use-evals-to-make-github-copilot-more-effective/#bonus-compare-models">Bonus: Compare models<span class="heading-link-symbol" aria-hidden="true"></span></a></h2>
<p>Your skill might work well with one model and miss requirements with another. An eval lets you see how the models you use handle this task, how long they take, and how much they cost.</p>
<p>Pick three models you can use. You'll find them in your Copilot tool's model picker. <strong>Ask Copilot</strong>, and fill in their names:</p>
<pre data-scroll-label="Text code"><code class="hljs language-text">Run the eval with each of these models:
&#x3C;fill in with three models you can use>

Compare how they did. For each model, show which graders passed, whether it
loaded the skill, how long each test case took, how many tokens it used, and
what it cost.
</code></pre>
<p>Keep the test cases, skill, graders, and other settings the same across models so you're only comparing the model.</p>
<p>When you compare the results, look at the items below. The eval records all of them, but Copilot might not show every one in its summary. If something is missing, ask Copilot for it.</p>
<ul>
<li><strong>Getting it right:</strong> See which graders passed and read the outputs. For each model, check whether it loaded the skill. A model can give a good answer without loading it.</li>
<li><strong>Speed:</strong> See how long each test case took.</li>
<li><strong>Token use:</strong> Tokens are the pieces of text a model reads and writes. Compare how many tokens each run used. Fewer tokens for a result of the same quality is better.</li>
<li><strong>Cost:</strong> Compare AI credit use. Models charge different rates, so similar token counts can still cost different amounts. See <a href="https://docs.github.com/en/copilot/reference/copilot-billing/models-and-pricing">Models and pricing for GitHub Copilot</a> for current rates.</li>
</ul>
<p>One run per model isn't enough to decide. Run the eval a few more times with each model before you pick one, especially when two models look close.</p>
<p>If you want the skill to work better with a particular model, ask Copilot to improve the skill using <em>that model's results</em>. Then run the eval again with every model you want the skill to work with. A change that helps one model can hurt another, so check that each fix holds up across all of them.</p>
<h2 id="congratulations" tabindex="-1"><span id="h-congratulations"></span><a class="heading-link" href="https://blog.github.com/ai-and-ml/github-copilot/how-to-use-evals-to-make-github-copilot-more-effective/#congratulations">Congratulations!<span class="heading-link-symbol" aria-hidden="true"></span></a></h2>
<p>You defined what good looks like, turned it into an eval, and used the results to build or improve your skill through eval-driven development. You also have an eval you can reuse to compare models on work you actually do.</p>
<p>As you run into new situations in your work, ask Copilot to add them to your eval as new stimuli and graders.</p>
<hr>
<h2 id="optional-more-things-you-can-try" tabindex="-1"><span id="h-optional-more-things-you-can-try"></span><a class="heading-link" href="https://blog.github.com/ai-and-ml/github-copilot/how-to-use-evals-to-make-github-copilot-more-effective/#optional-more-things-you-can-try">Optional: more things you can try<span class="heading-link-symbol" aria-hidden="true"></span></a></h2>
<ul>
<li><strong>Try a newly released model.</strong> When a new model comes out, run your skill's eval with it. See whether it does better or worse than the model you use now, and whether you can improve your skill to work better with it.</li>
<li><strong>Cut token use by 20%.</strong> Try reducing average total input and output tokens per run by at least 20% while the same graders still pass. Compare repeated runs before and after the edit, using the same test cases, model, and settings.</li>
<li><strong>Check which skill runs.</strong> Put two skills for different tasks in your project, such as one for release notes and one for pull request descriptions. Ask Copilot to add both to the eval and check which skill each request loads. Include an unrelated request where neither should load.</li>
<li><strong>Share a skill with your team.</strong> Use <a href="https://github.com/github/plugin-marketplace-starter">GitHub's plugin marketplace starter</a> to create a marketplace for your team's skills and keep their evals in the same repo. The template includes a sample eval and a GitHub Actions workflow you can set up to run a skill's eval when a pull request from the same repo changes that skill.</li>
<li><strong>Check changes before they merge.</strong> The Evals Action runs your evals in GitHub Actions for supported pull requests. The <a href="https://github.com/github/evals-action#quick-start">Evals Action quick start</a> covers its same-repository branch, runner, and billing requirements.</li>
<li><strong>Learn what runs your evals.</strong> GitHub Copilot Evals uses Vally to run your evals. <a href="https://aka.ms/vally">Read about Vally</a> to see how it works.</li>
</ul>
<h2 id="share-feedback-and-what-you-built" tabindex="-1"><span id="h-share-feedback-and-what-you-built"></span><a class="heading-link" href="https://blog.github.com/ai-and-ml/github-copilot/how-to-use-evals-to-make-github-copilot-more-effective/#share-feedback-and-what-you-built">Share feedback and what you built<span class="heading-link-symbol" aria-hidden="true"></span></a></h2>
<p>What was useful, where did you get stuck, and what should we improve in GitHub Copilot Evals or Vally, the tool that runs your evals? <a href="https://aka.ms/evals/feedback">Share your feedback</a> through our public GitHub Issue tracker; posting requires a GitHub account.</p>
<p>We want to know what you built! <a href="https://github.com/github/evals/issues/new?template=showcase.yml">Share your skill and eval</a> with us. Tell us about the task, the graders you created, and what you learned, including anything that still fails. Include only material you have permission to share.</p>
<p>The post <a href="https://blog.github.com/ai-and-ml/github-copilot/how-to-use-evals-to-make-github-copilot-more-effective/">How to use evals to make GitHub Copilot more effective</a> appeared first on <a href="https://blog.github.com">The GitHub Blog</a>.</p>

---
*Artikel ini otomatis diambil dari [GitHub Blog](https://blog.github.com/ai-and-ml/github-copilot/how-to-use-evals-to-make-github-copilot-more-effective/). Baca artikel selengkapnya di sumber asli.*
