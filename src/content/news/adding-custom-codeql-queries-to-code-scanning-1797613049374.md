---
title: "Adding custom CodeQL queries to Code Scanning"
description: "Learn how to configure options in the advanced setup and add custom CodeQL queries. The post Adding custom CodeQL queries to Code Scanning appeared first on The GitHub Blog...."
pubDate: "2026-12-18T16:00:00.000Z"
authors: ["e-learning"]
organisations: ["github"]
category: "web-development"
tags: ["github", "web-development"]
thumbnail: "https://images.unsplash.com/photo-1573804633927-bfcbcd909acd?auto=format&fit=crop&w=800&h=450&q=80"
heroImage: "https://images.unsplash.com/photo-1573804633927-bfcbcd909acd?auto=format&fit=crop&w=800&h=450&q=80"
keywords: ["github", "tech news", "developer"]
canonicalUrl: "https://blog.github.com/security/adding-custom-codeql-queries-to-code-scanning/"
---

<p>CodeQL is a static code analysis tool that finds vulnerabilities in code and is built into GitHub’s <a href="https://docs.github.com/en/code-security/concepts/code-scanning/code-scanning">Code Scanning</a>. In most cases, the default setting is sufficient, but for others, for example, when you would like to catch bug classes specific to your codebase, it could be beneficial to set up custom CodeQL queries.</p>
<p>CodeQL finds vulnerabilities by taking the source code of a project, parsing that code into a database of facts about your source code—a CodeQL database—and then running specialized CodeQL queries which spot vulnerable patterns in the code. Maintainers of open source repositories on GitHub can enable <a href="https://docs.github.com/code-security/concepts/code-scanning/codeql/codeql-code-scanning">Code Scanning with CodeQL</a> for free to detect vulnerabilities in their projects.</p>
<p>Code Scanning launches a GitHub Actions workflow which runs CodeQL analyses for various vulnerability types and then uploads their results to the Code Scanning tab of your repository.</p>
<p>You can configure Code Scanning with CodeQL in one of the three ways:</p>
<ul>
<li><a href="https://docs.github.com/code-security/how-tos/find-and-fix-code-vulnerabilities/configure-code-scanning/configure-code-scanning">Default setup</a>, which automatically chooses the languages to analyze, query suite to run, and events that trigger scans.</li>
<li><a href="https://docs.github.com/code-security/how-tos/find-and-fix-code-vulnerabilities/configure-code-scanning/configuring-advanced-setup-for-code-scanning#configuring-advanced-setup-for-code-scanning-with-codeql">Advanced setup</a>, which adds the CodeQL workflow to your repository. Since CodeQL is run using an actions workflow, it can be customized like any actions workflow to best suit your project’s needs—on every push, pull request, on schedule, etc.</li>
<li><a href="https://docs.github.com/code-security/how-tos/find-and-fix-code-vulnerabilities/integrate-with-existing-tools/use-with-existing-ci-system">In an external CI system</a>, which runs the CodeQL CLI directly and uploads the results to GitHub.</li>
</ul>
<p>Using the default setup is straightforward and can be enabled in several clicks. But, if you want to get even more out of Code Scanning with CodeQL, you may want to configure its options in the advanced setup and add custom CodeQL queries. In this blog, we'll walk through how to do this.</p>
<h2 id="advanced-code-scanning-setup" tabindex="-1"><span id="h-advanced-code-scanning-setup"></span><a class="heading-link" href="https://blog.github.com/security/adding-custom-codeql-queries-to-code-scanning/#advanced-code-scanning-setup">Advanced Code Scanning setup<span class="heading-link-symbol" aria-hidden="true"></span></a></h2>
<p>We will use code scanning configurations from <a href="https://github.com/Exiv2/exiv2">Exiv2/exiv2</a> and <a href="https://github.com/pypi/warehouse">pypi/warehouse</a> as examples to make it easier to visualize the options that exist.</p>
<p>When enabling code scanning with CodeQL on GitHub, you will be presented with two options: the <a href="https://docs.github.com/code-security/how-tos/find-and-fix-code-vulnerabilities/configure-code-scanning/configure-code-scanning">default setup</a> and the <a href="https://docs.github.com/code-security/how-tos/find-and-fix-code-vulnerabilities/configure-code-scanning/configuring-advanced-setup-for-code-scanning">advanced setup</a>. If you choose the advanced setup, an automatically generated actions workflow file tailored to scan code in your repository will be created for you. Alternatively, you can add an actions workflow yourself. From a high-level point of view, the actions workflow will:</p>
<ol>
<li>Check out the code with <code>actions/checkout</code>. You can add steps to download submodules and dependencies here.</li>
<li>Initialize CodeQL with <code>github/codeql-action/init</code> to start CodeQL analysis. You can add CodeQL configuration options here either directly in the workflow, or in a separate yaml file (see "CodeQL configuration" section).</li>
<li>Optionally build your code with <code>github/codeql-action/autobuild</code>. Alternatively, you can supply manual build steps (see the "Language and build mode selection" and "Additional build steps (optional)" sections).</li>
<li>Perform CodeQL analysis with <code>github/codeql-action/analyze</code>.</li>
</ol>
<p>For a reminder on how actions workflows work and can be configured, see <a href="https://github.github.io/actions-cheat-sheet/actions-cheat-sheet.html">this Actions cheat sheet</a>.</p>
<h3 id="workflow-configuration-options" tabindex="-1"><span id="h-workflow-configuration-options"></span><a class="heading-link" href="https://blog.github.com/security/adding-custom-codeql-queries-to-code-scanning/#workflow-configuration-options">Workflow configuration options<span class="heading-link-symbol" aria-hidden="true"></span></a></h3>
<p>You can customize the actions workflow for Code Scanning. Some of the most relevant actions configuration options for Code Scanning are listed below, and selected bullet points have their own sections:</p>
<ul>
<li>Trigger options - <code>push</code>, <code>pull_request</code>, <code>schedule</code>, and more. See the docs for more options.</li>
<li>Languages to scan and build modes to use, which will be filled out automatically based on the languages used in your repository.</li>
<li>Install additional dependencies and submodules, so they are included in the analyzed code. For example, <code>warehouse</code> has <a href="https://github.com/pypi/warehouse/blob/6571ef3b05031a00ec10140abdfac2b8b9e4ad66/.github/workflows/codeql-analysis.yml#L39-L53">setup steps</a> for installing Python and dependencies.</li>
<li>Filter out files and paths to ignore with <code>paths-ignore</code>, so alerts are not created for these files. If you are using <code>manual</code> build mode for a language, follow the guidelines in “Filtering out results from irrelevant folders” section.</li>
<li>And naturally, the CodeQL configuration! Which we will do in a separate configuration file <code>codeql-config.yml</code> and outline the options in the “CodeQL configuration” section below.</li>
</ul>
<p>See the CodeQL analysis actions workflow for <a href="https://github.com/Exiv2/exiv2/blob/95e9f03b7ffb95083900a0e19c9bfbb64d4ca29e/.github/workflows/codeql-analysis.yml">exiv2</a> and for <a href="https://github.com/pypi/warehouse/blob/6571ef3b05031a00ec10140abdfac2b8b9e4ad66/.github/workflows/codeql-analysis.yml">warehouse</a> to use as an example.</p>
<h3 id="language-and-build-mode-selection" tabindex="-1"><span id="h-language-and-build-mode-selection"></span><a class="heading-link" href="https://blog.github.com/security/adding-custom-codeql-queries-to-code-scanning/#language-and-build-mode-selection">Language and build mode selection<span class="heading-link-symbol" aria-hidden="true"></span></a></h3>
<p>The generated Actions workflow will contain a section with the languages to be analyzed and the build modes used in a matrix. By default, the workflow will specify a language matrix with all the CodeQL-supported languages in the repository at the time of creating the workflow. For example, to have CodeQL scan actions workflows as well as C/C++ and Python code in a repository:</p>
<pre data-scroll-label="YAML code"><code class="hljs language-yaml">    <span class="hljs-attr">strategy:</span>
      <span class="hljs-attr">fail-fast:</span> <span class="hljs-literal">false</span>
      <span class="hljs-attr">matrix:</span>
        <span class="hljs-attr">include:</span>
        <span class="hljs-bullet">-</span> <span class="hljs-attr">language:</span> <span class="hljs-string">actions</span>
          <span class="hljs-attr">build-mode:</span> <span class="hljs-string">none</span>
        <span class="hljs-bullet">-</span> <span class="hljs-attr">language:</span> <span class="hljs-string">cpp</span>
          <span class="hljs-attr">build-mode:</span> <span class="hljs-string">manual</span>
        <span class="hljs-bullet">-</span> <span class="hljs-attr">language:</span> <span class="hljs-string">python</span>
          <span class="hljs-attr">build-mode:</span> <span class="hljs-string">none</span>
</code></pre>
<p>In majority of the cases, you can leave the <code>language</code> and <code>build-mode</code> options in the matrix in the generated Actions workflow as-is. However, for some codebases in compiled languages, you might need to use the <code>autobuild</code> mode, in which CodeQL will try to infer what the build steps should be, or the <code>manual</code> mode, in which we explicitly list what the build steps should be in a step later in the workflow. See <a href="https://docs.github.com/code-security/how-tos/find-and-fix-code-vulnerabilities/manage-your-configuration/codeql-code-scanning-for-compiled-languages">more information on build modes for compiled languages</a>.</p>
<h2 id="codeql-configuration" tabindex="-1"><span id="h-codeql-configuration"></span><a class="heading-link" href="https://blog.github.com/security/adding-custom-codeql-queries-to-code-scanning/#codeql-configuration">CodeQL configuration<span class="heading-link-symbol" aria-hidden="true"></span></a></h2>
<p>In the step using the <code>github/codeql-action/init</code> action, we can configure additional CodeQL query suites or custom queries to run.</p>
<h3 id="query-selection" tabindex="-1"><span id="h-query-selection"></span><a class="heading-link" href="https://blog.github.com/security/adding-custom-codeql-queries-to-code-scanning/#query-selection">Query selection<span class="heading-link-symbol" aria-hidden="true"></span></a></h3>
<p>There are <a href="https://docs.github.com/code-security/concepts/code-scanning/codeql/codeql-query-suites">three query suites for each language provided by GitHub</a>:</p>
<ul>
<li>The default query suite, which is included in the Default Code Scanning setup and contains selected queries with lowest false positive rates.</li>
<li><code>security-extended</code>, which contains the queries from the default suite and additional queries related to security which may have higher false positive rates.</li>
<li><code>security-and-quality</code>, which contains the queries in <code>security-extended</code> and additional queries that spot issues related to code quality.</li>
</ul>
<p>You can see which queries are included in which query suite for each language in the documentation, for example <a href="https://docs.github.com/code-security/reference/code-scanning/codeql/codeql-queries/python-built-in-queries">here for Python query suites</a>.</p>
<p>You can also use other query suites or query packs or create your own (more on that in the "Creating and sharing custom CodeQL queries" section). Here are a few popular examples:</p>
<ul>
<li><a href="https://github.com/GitHubSecurityLab/CodeQL-Community-Packs">GitHub Security Lab CodeQL Community Packs</a></li>
<li><a href="https://github.com/trailofbits/codeql-queries">Trail of Bits CodeQL queries</a></li>
</ul>
<p>If you’d like to use the default suite, no changes are required here. To use e.g. <code>security-extended</code>, use <code>queries: security-extended</code> under <code>with:</code>. For <a href="https://docs.github.com/en/code-security/reference/code-scanning/workflow-configuration-options#using-query-packs">external query packs</a>, use <code>packs: scope/pack</code>. For example:</p>
<pre data-scroll-label="YAML code"><code class="hljs language-yaml"><span class="hljs-bullet">-</span> <span class="hljs-attr">uses:</span> <span class="hljs-string">github/codeql-action/init@v4</span>
  <span class="hljs-attr">with:</span>
    <span class="hljs-attr">languages:</span> <span class="hljs-string">${{</span> <span class="hljs-string">matrix.language</span> <span class="hljs-string">}}</span>
    <span class="hljs-attr">build-mode:</span> <span class="hljs-string">${{</span> <span class="hljs-string">matrix.build-mode</span> <span class="hljs-string">}}</span>
    <span class="hljs-attr">packs:</span> <span class="hljs-string">githubsecuritylab/codeql-${{</span> <span class="hljs-string">matrix.language</span> <span class="hljs-string">}}-queries</span>
</code></pre>
<div class="ghd-alert ghd-alert-accent" data-container="alert"><p class="ghd-alert-title"><svg version="1.1" width="16" height="16" viewBox="0 0 16 16" class="octicon octicon-info mr-2" aria-hidden="true" data-component="Octicon"><path d="M0 8a8 8 0 1 1 16 0A8 8 0 0 1 0 8Zm8-6.5a6.5 6.5 0 1 0 0 13 6.5 6.5 0 0 0 0-13ZM6.5 7.75A.75.75 0 0 1 7.25 7h1a.75.75 0 0 1 .75.75v2.75h.25a.75.75 0 0 1 0 1.5h-2a.75.75 0 0 1 0-1.5h.25v-2h-.25a.75.75 0 0 1-.75-.75ZM8 6a1 1 0 1 1 0-2 1 1 0 0 1 0 2Z"></path></svg>Note</p>
<p>
About the version of the action in use, here <code>v4</code>: we recommend using <a href="https://docs.github.com/actions/concepts/security/workflow-dependency-lockfiles">workflow lockfiles</a>. Lockfiles pin a commit SHA to every action your workflows depend on and ensure the version of action code you run is the one you expect. See <a href="https://hugovk.dev/blog/2026/lock-github-actions/">this quickstart guide</a> for using workflows lockfiles in your repository. Alternatively, pin your workflow to a commit SHA of the action version tag you are using.</p>
</div>
<h3 id="separate-codeql-configuration-file" tabindex="-1"><span id="h-separate-codeql-configuration-file"></span><a class="heading-link" href="https://blog.github.com/security/adding-custom-codeql-queries-to-code-scanning/#separate-codeql-configuration-file">Separate CodeQL configuration file<span class="heading-link-symbol" aria-hidden="true"></span></a></h3>
<p>We can also set query configuration in a separate config file. For example, in a separate <code>codeql-config.yml</code> file in the <code>.github/codeql</code> folder (note the file can be named anything and placed anywhere, the naming scheme here is just a convention). Having a separate file for query configuration makes it more portable. It’s also possible to configure one <code>codeql-config.yml</code> to be used <a href="https://docs.github.com/code-security/how-tos/find-and-fix-code-vulnerabilities/manage-your-configuration/edit-default-setup#customizing-default-setup-with-a-configuration-file">across multiple repositories in an organization</a>.</p>
<pre data-scroll-label="YAML code"><code class="hljs language-yaml">    <span class="hljs-bullet">-</span> <span class="hljs-attr">name:</span> <span class="hljs-string">Initialize</span> <span class="hljs-string">CodeQL</span>
      <span class="hljs-attr">uses:</span> <span class="hljs-string">github/codeql-action/init@v4</span>
      <span class="hljs-attr">with:</span>
        <span class="hljs-attr">languages:</span> <span class="hljs-string">${{</span> <span class="hljs-string">matrix.language</span> <span class="hljs-string">}}</span>
        <span class="hljs-attr">build-mode:</span> <span class="hljs-string">${{</span> <span class="hljs-string">matrix.build-mode</span> <span class="hljs-string">}}</span>
        <span class="hljs-attr">config-file:</span> <span class="hljs-string">.github/codeql/codeql-config.yml</span>
</code></pre>
<p>In our example, the <code>codeql-config.yml</code> file is configured to run a query suite <code>security-extended</code> as well as any queries that are in the <code>.github/codeql-queries/cpp-queries</code> folder. The query filter also excludes several queries, that are not relevant.</p>
<p><code>.github/codeql/codeql-config.yml</code></p>
<pre data-scroll-label="YAML code"><code class="hljs language-yaml"><span class="hljs-attr">query-filters:</span>
  <span class="hljs-bullet">-</span> <span class="hljs-attr">exclude:</span>
      <span class="hljs-attr">id:</span>
        <span class="hljs-bullet">-</span> <span class="hljs-string">cpp/openssl-heartbleed</span>
        <span class="hljs-bullet">-</span> <span class="hljs-string">cpp/cgi-xss</span>
</code></pre>
<h3 id="additional-build-steps-optional" tabindex="-1"><span id="h-additional-build-steps-optional"></span><a class="heading-link" href="https://blog.github.com/security/adding-custom-codeql-queries-to-code-scanning/#additional-build-steps-optional">Additional build steps (optional)<span class="heading-link-symbol" aria-hidden="true"></span></a></h3>
<p>In most cases, you can use <code>build-mode: none</code> for your advanced code scanning setup, but there are exceptions if your codebase uses build steps, which can generate files that should be included in CodeQL analysis. For most compiled languages, using <a href="https://docs.github.com/en/code-security/how-tos/find-and-fix-code-vulnerabilities/manage-your-configuration/codeql-for-compiled-languages#use-none-build-mode-for-codeql">build mode <code>none</code></a> or  <code>autobuild</code> is enough, but if you are getting CodeQL build errors, you might need to add build steps for the codebase. For example, you might want to specify the build process to use.</p>
<pre data-scroll-label="YAML code"><code class="hljs language-yaml">    <span class="hljs-bullet">-</span> <span class="hljs-attr">name:</span> <span class="hljs-string">Build</span> <span class="hljs-string">(manual)</span>
      <span class="hljs-attr">if:</span> <span class="hljs-string">matrix.build-mode</span> <span class="hljs-string">==</span> <span class="hljs-string">'manual'</span>
      <span class="hljs-attr">shell:</span> <span class="hljs-string">bash</span>
      <span class="hljs-attr">run:</span> <span class="hljs-string">|
        spin build
</span></code></pre>
<p>Remember that if your codebase requires submodules or dependencies to build, you can either add the steps to run them here or after the <code>actions/checkout</code> step.</p>
<h3 id="filtering-out-results-from-irrelevant-folders" tabindex="-1"><span id="h-filtering-out-results-from-irrelevant-folders"></span><a class="heading-link" href="https://blog.github.com/security/adding-custom-codeql-queries-to-code-scanning/#filtering-out-results-from-irrelevant-folders">Filtering out results from irrelevant folders<span class="heading-link-symbol" aria-hidden="true"></span></a></h3>
<p>When the CodeQL analysis finishes, it produces the alert results in the <a href="https://docs.github.com/code-security/concepts/code-scanning/sarif-files">SARIF format</a>.</p>
<p>For interpreted languages and compiled languages without custom build steps, we can <a href="https://docs.github.com/code-security/reference/code-scanning/workflow-configuration-options#specifying-directories-to-scan">filter out irrelevant folders from the analysis by adding <code>paths-ignore</code></a> to the custom configuration file. For example, <a href="https://github.com/pypi/warehouse/blob/main/.github/codeql/codeql-config.yml#L1-L13">warehouse excludes several folders</a>.</p>
<p>However, if we are using <code>build-mode: manual</code>, instead of using <code>paths-ignore</code>, we can filter out irrelevant folders from results after the analysis by using a separate <code>filter-sarif</code> action. Using <code>filter-sarif</code> removes the results that are in the irrelevant folders from the SARIF. For example:</p>
<pre data-scroll-label="YAML code"><code class="hljs language-yaml">    <span class="hljs-bullet">-</span> <span class="hljs-attr">name:</span> <span class="hljs-string">Perform</span> <span class="hljs-string">CodeQL</span> <span class="hljs-string">Analysis</span>
      <span class="hljs-attr">uses:</span> <span class="hljs-string">github/codeql-action/analyze@v4</span>
      <span class="hljs-attr">with:</span>
        <span class="hljs-attr">category:</span> <span class="hljs-string">"/language:$<span class="hljs-template-variable">{{matrix.language}}</span>"</span>
        <span class="hljs-attr">output:</span> <span class="hljs-string">sarif-results</span>
        <span class="hljs-attr">upload:</span> <span class="hljs-string">failure-only</span>

    <span class="hljs-bullet">-</span> <span class="hljs-attr">name:</span> <span class="hljs-string">Filter</span> <span class="hljs-string">SARIF</span> <span class="hljs-string">results</span>
      <span class="hljs-attr">if:</span> <span class="hljs-string">matrix.language</span> <span class="hljs-string">==</span> <span class="hljs-string">'cpp'</span>
      <span class="hljs-attr">uses:</span> <span class="hljs-string">advanced-security/filter-sarif@v1</span>
      <span class="hljs-attr">with:</span>
        <span class="hljs-attr">patterns:</span> <span class="hljs-string">|
          -dist/**
          -build/**
          -test/**
</span>        <span class="hljs-attr">input:</span> <span class="hljs-string">sarif-results/cpp.sarif</span>
        <span class="hljs-attr">output:</span> <span class="hljs-string">sarif-results/cpp.sarif</span>

    <span class="hljs-bullet">-</span> <span class="hljs-attr">name:</span> <span class="hljs-string">Upload</span> <span class="hljs-string">SARIF</span>
      <span class="hljs-attr">uses:</span> <span class="hljs-string">github/codeql-action/upload-sarif@v4</span>
      <span class="hljs-attr">with:</span>
        <span class="hljs-attr">sarif_file:</span> <span class="hljs-string">sarif-results</span>
</code></pre>
<p>Here we filter out results from <code>dist</code>, <code>build</code>, and <code>test</code> folders.</p>
<h2 id="creating-and-adding-custom-codeql-queries-to-code-scanning" tabindex="-1"><span id="h-creating-and-adding-custom-codeql-queries-to-code-scanning"></span><a class="heading-link" href="https://blog.github.com/security/adding-custom-codeql-queries-to-code-scanning/#creating-and-adding-custom-codeql-queries-to-code-scanning">Creating and adding custom CodeQL queries to Code Scanning<span class="heading-link-symbol" aria-hidden="true"></span></a></h2>
<p>If you want to catch bugs or vulnerabilities specific to your codebase, you could create a CodeQL query for them and add it to your Code Scanning configuration so they are run each time you run CodeQL.</p>
<p>Alternatively, if your project is a library that is used by others, it may have its own sources, sinks, or ways to use it insecurely, for example, by not using the secure default. In that case, you might want to create CodeQL models for sources, sinks or write queries, which projects that use your library could add to their Code Scanning configuration.</p>
<p>The easiest way to create and test a CodeQL query or a model is by using the <a href="https://github.com/github/vscode-codeql-starter">VS Code CodeQL Starter Workspace</a>.</p>
<h3 id="create-custom-codeql-queries-and-models-with-copilot" tabindex="-1"><span id="h-create-custom-codeql-queries-and-models-with-copilot"></span><a class="heading-link" href="https://blog.github.com/security/adding-custom-codeql-queries-to-code-scanning/#create-custom-codeql-queries-and-models-with-copilot">Create custom CodeQL queries and models with Copilot<span class="heading-link-symbol" aria-hidden="true"></span></a></h3>
<p>Knowing what queries your codebase could have requires deep knowledge of the codebase, security vulnerabilities that might affect it, as well as knowing how to write CodeQL. Depending on if your project is a standalone app or a library, you might want to write queries to find bugs common in your codebase or CodeQL models, in case your project could be used in an insecure way (e.g., if it allows a less secure default, you may want your users to be able to catch that with CodeQL).</p>
<p>You can prompt Copilot to suggest CodeQL queries and models that could be used in your code scanning setup. The maintainer of <a href="https://github.com/openapistack/openapi-backend">openapistack/openapi-backend</a>, <a href="https://github.com/anttiviljami">anttiviljami</a>, prompted Copilot with a threat model of the codebase and a prompt:</p>
<pre data-scroll-label="Code example"><code>Research are there insecure setups / uses / configurations of this library, that we could distribute a codeql query for
</code></pre>
<p>Copilot then created QL packs with queries and models, which detect insecure ways the library could be used and users of <code>openapi-backend</code> can add these packs and models in their advanced code scanning setup. The packs are available in <a href="https://github.com/openapistack/openapi-backend-codeql">openapistack/openapi-backend-codeql</a>.</p>
<h3 id="create-a-ql-pack-in-the-vs-code-codeql-starter-workspace" tabindex="-1"><span id="h-create-a-ql-pack-in-the-vs-code-codeql-starter-workspace"></span><a class="heading-link" href="https://blog.github.com/security/adding-custom-codeql-queries-to-code-scanning/#create-a-ql-pack-in-the-vs-code-codeql-starter-workspace">Create a QL pack in the VS Code CodeQL Starter workspace<span class="heading-link-symbol" aria-hidden="true"></span></a></h3>
<p>For running CodeQL queries, we need <a href="https://docs.github.com/code-security/tutorials/customize-code-scanning/creating-and-working-with-codeql-packs">CodeQL packs</a>, which are directories with a <code>qlpack.yml</code> file that contains information about the dependencies needed for running the queries in that directory and are used to package and version queries.</p>
<p>The VS Code CodeQL Starter Workspace contains CodeQL packs for each language, which you can use for writing and testing queries, but if you want to create and share queries, you will want to create your own CodeQL pack. You can create one by using the CodeQL CLI by <a href="https://github.com/github/gh-codeql/">using the <code>gh</code> CLI extension</a>, <a href="https://docs.github.com/code-security/how-tos/find-and-fix-code-vulnerabilities/scan-from-the-command-line/setting-up-the-codeql-cli">installing it yourself</a>, or using the CodeQL CLI that comes with the VS Code CodeQL extension.</p>
<p>In short, you’d need to first create a pack:</p>
<pre data-scroll-label="Shell code"><code class="hljs language-sh">codeql pack init my-repo/repo-codeql-queries-cpp
</code></pre>
<p>Then add and install its dependencies:</p>
<pre data-scroll-label="Shell code"><code class="hljs language-sh">codeql pack add codeql/cpp-all
codeql pack install
</code></pre>
<p>This will create a QL pack with contents:</p>
<pre data-scroll-label="YAML code"><code class="hljs language-yaml"><span class="hljs-meta">---</span>
<span class="hljs-attr">library:</span> <span class="hljs-literal">false</span>
<span class="hljs-attr">warnOnImplicitThis:</span> <span class="hljs-literal">false</span>
<span class="hljs-attr">name:</span> <span class="hljs-string">my-repo/repo-codeql-queries-cpp</span>
<span class="hljs-attr">version:</span> <span class="hljs-number">1.0</span><span class="hljs-number">.0</span>
<span class="hljs-attr">dependencies:</span>
  <span class="hljs-attr">codeql/cpp-all:</span> <span class="hljs-string">^8.0.1</span>
</code></pre>
<p>For details, follow <a href="https://github.blog/security/vulnerability-research/sharing-security-expertise-through-codeql-packs-part-i/">this guide to create and share CodeQL queries with CodeQL packs</a>.</p>
<h3 id="write-a-codeql-query-and-upload-it-to-your-repository" tabindex="-1"><span id="h-write-a-codeql-query-and-upload-it-to-your-repository"></span><a class="heading-link" href="https://blog.github.com/security/adding-custom-codeql-queries-to-code-scanning/#write-a-codeql-query-and-upload-it-to-your-repository">Write a CodeQL query and upload it to your repository<span class="heading-link-symbol" aria-hidden="true"></span></a></h3>
<p><a href="https://blog.github.com/developer-skills/github/codeql-zero-to-hero-part-2-getting-started-with-codeql/">CodeQL zero to hero part 2: Getting started with CodeQL</a> introduces how to write CodeQL queries in more depth. In short: get a CodeQL database of your codebase, write queries in the folder with a CodeQL pack in the VS Code CodeQL Starter Workspace and run them against the codebase, then either upload the pack and queries to the repository with an advanced code scanning setup or publish the pack and reference it in the CodeQL configuration.</p>
<p>In the "Separate CodeQL configuration file" section we described a CodeQL configuration, which we paste here again for easier reference:</p>
<p><code>.github/codeql/codeql-config.yml</code></p>
<pre data-scroll-label="YAML code"><code class="hljs language-yaml"><span class="hljs-attr">name:</span> <span class="hljs-string">"Advanced CodeQL config"</span>

<span class="hljs-attr">queries:</span>
    <span class="hljs-bullet">-</span> <span class="hljs-attr">uses:</span> <span class="hljs-string">security-extended</span>
    <span class="hljs-bullet">-</span> <span class="hljs-attr">uses:</span> <span class="hljs-string">./.github/codeql-queries/cpp-queries</span>
<span class="hljs-attr">query-filters:</span>
  <span class="hljs-bullet">-</span> <span class="hljs-attr">exclude:</span>
      <span class="hljs-attr">id:</span>
        <span class="hljs-bullet">-</span> <span class="hljs-string">cpp/openssl-heartbleed</span>
        <span class="hljs-bullet">-</span> <span class="hljs-string">cpp/cgi-xss</span>
</code></pre>
<p>The configuration uses queries stored in the repository in the <code>./.github/codeql-queries/cpp-queries</code>. For example, <code>exiv2</code> uses queries stored in <a href="https://github.com/Exiv2/exiv2/tree/95e9f03b7ffb95083900a0e19c9bfbb64d4ca29e/.github/codeql-queries/exiv2-cpp-queries"><code>exiv2-cpp-queries</code> folder</a>.</p>
<h3 id="publish-queries-as-a-ql-pack-for-others-to-use" tabindex="-1"><span id="h-publish-queries-as-a-ql-pack-for-others-to-use"></span><a class="heading-link" href="https://blog.github.com/security/adding-custom-codeql-queries-to-code-scanning/#publish-queries-as-a-ql-pack-for-others-to-use">Publish queries as a QL pack for others to use<span class="heading-link-symbol" aria-hidden="true"></span></a></h3>
<p>Note that if you plan to use the queries you’ve written in only one repository, you don’t need to publish the CodeQL pack. The queries can live in the repository and be referenced by the CodeQL actions workflow directly, which is what we described in the "Separate CodeQL configuration file" section. See <a href="https://docs.github.com/code-security/how-tos/find-and-fix-code-vulnerabilities/scan-from-the-command-line/publish-and-use-packs">more information on publishing QL packs</a>.</p>
<h2 id="next-steps" tabindex="-1"><span id="h-next-steps"></span><a class="heading-link" href="https://blog.github.com/security/adding-custom-codeql-queries-to-code-scanning/#next-steps">Next steps<span class="heading-link-symbol" aria-hidden="true"></span></a></h2>
<p>When you have your advanced code scanning configuration ready, you can <a href="https://docs.github.com/code-security/how-tos/secure-at-scale/configure-organization-security/configure-specific-tools/configuring-advanced-setup-for-code-scanning-with-codeql-at-scale">enable it in your organization at scale</a>. If you use the default setup, you can also <a href="https://docs.github.com/code-security/how-tos/secure-at-scale/configure-organization-security/configure-specific-tools/code-scanning-at-scale">enable it at scale</a>.</p>
<p>For another look on CodeQL and Code Scanning, also check out <a href="https://appsec.guide/docs/static-analysis/codeql/">this great CodeQL guide</a> by Trail of Bits.</p>
<p>The post <a href="https://blog.github.com/security/adding-custom-codeql-queries-to-code-scanning/">Adding custom CodeQL queries to Code Scanning</a> appeared first on <a href="https://blog.github.com">The GitHub Blog</a>.</p>

---
*Artikel ini otomatis diambil dari [GitHub Blog](https://blog.github.com/security/adding-custom-codeql-queries-to-code-scanning/). Baca artikel selengkapnya di sumber asli.*
