<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <title>Leadcreator – Comprehensive Overview</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      margin: 20px auto;
      max-width: 800px;
      line-height: 1.6;
    }
    h1, h2, h3 {
      margin-top: 1em;
    }
    code {
      background: #f4f4f4;
      padding: 0.2em 0.4em;
      border-radius: 4px;
    }
    pre {
      background: #f4f4f4;
      padding: 1em;
      border-radius: 4px;
      overflow-x: auto;
    }
    hr {
      margin: 2em 0;
    }
    ul {
      list-style-type: disc;
      margin-left: 1.5em;
    }
  </style>
</head>
<body>

<h1>Leadcreator – Comprehensive Overview and File-by-File Documentation</h1>
<hr>

<h2>Table of Contents</h2>
<ol>
  <li><a href="#introduction">Introduction &amp; Objectives</a></li>
  <li><a href="#structure">File &amp; Folder Structure</a></li>
  <li><a href="#workflow">Workflow Overview</a></li>
  <li><a href="#files">Detailed Explanation of Each File</a></li>
  <li><a href="#technologies">Technologies &amp; Libraries</a></li>
  <li><a href="#env">Environment Variables</a></li>
  <li><a href="#run">How to Run the Project</a></li>
  <li><a href="#extensions">Potential Extensions</a></li>
  <li><a href="#conclusion">Conclusion</a></li>
</ol>

<hr>

<h2 id="introduction">1. Introduction &amp; Objectives</h2>
<p><strong>Leadcreator</strong> is an end-to-end solution that:</p>
<ol>
  <li><strong>Searches</strong> Google using manually defined keywords.</li>
  <li><strong>Filters</strong> irrelevant/banned domains, retaining only viable homepages.</li>
  <li><strong>Analyzes</strong> each website’s SEO, design, load time, and optional PWA readiness.</li>
  <li><strong>Excludes</strong> sites with extreme scores (too low or too high).</li>
  <li><strong>Organizes</strong> mid-range sites into individual folders for deeper analysis &amp; final reporting.</li>
  <li><strong>Automates</strong> personalized outreach emails with an AI assistant (OpenAI API).</li>
</ol>
<p>By combining <strong>scraping</strong>, <strong>analysis</strong>, <strong>database management</strong>, and <strong>AI-driven emailing</strong>, Leadcreator automates the entire lead-generation pipeline from the very first keyword search to personalized email engagement.</p>

<hr>

<h2 id="structure">2. File &amp; Folder Structure</h2>
<p>A typical repository layout might be:</p>
<pre><code>Leadcreator/
├── main.py
├── scraper/
│   ├── google_search.py
│   └── banned_domains.txt
├── analysis/
│   ├── seo.py
│   ├── design.py
│   ├── load_time.py
│   └── pwa.py
├── database/
│   └── db_manager.py
├── results/
│   ├── domainA.com/
│   └── domainB.org/
├── reports/
├── logs/
│   ├── search_results.log
│   ├── analysis.log
│   └── ...
├── web_analysis.db
├── requirements.txt
├── .env.example
└── README.md
</code></pre>

<h3>Root Files</h3>
<ul>
  <li><code>main.py</code>: Primary entry point. Loads keywords, triggers Google searches, orchestrates all analysis phases, and initiates final emailing.</li>
  <li><code>requirements.txt</code>: Python dependencies.</li>
  <li><code>.env.example</code>: Template for environment variables (e.g., OpenAI keys, DB paths).</li>
</ul>

<h3>Scraper Module</h3>
<ul>
  <li><code>google_search.py</code>: Performs Google queries, filters banned/unwanted domains, extracts root URLs.</li>
  <li><code>banned_domains.txt</code> (Optional): Stores disallowed domains (e.g., social networks) line-by-line.</li>
</ul>

<h3>Analysis Module</h3>
<ul>
  <li><code>seo.py</code>: Evaluates on-page SEO elements (metadata, headings, robots.txt, etc.).</li>
  <li><code>design.py</code>: Checks layout, responsiveness, and user experience.</li>
  <li><code>load_time.py</code>: Gauges performance metrics like TTFB and total asset count.</li>
  <li><code>pwa.py</code> (Optional): Tests for PWA readiness (manifest, service worker, offline capabilities).</li>
</ul>

<h3>Database Module</h3>
<ul>
  <li><code>db_manager.py</code>: Interfaces with <code>web_analysis.db</code> (SQLite), handling inserts, updates, and queries.</li>
</ul>

<h3>Results &amp; Reports</h3>
<ul>
  <li><code>results/</code>: Post-phase folders for each retained site (score between 1–4). Stores logs, JSON analysis, screenshots.</li>
  <li><code>reports/</code>: Final consolidated summaries, e.g., PDFs or combined JSON, plus optional email drafts.</li>
</ul>

<h3>Logs</h3>
<ul>
  <li><code>logs/</code>: Various .log files capturing search queries, analysis outcomes, and other debugging info.</li>
</ul>

<hr>

<h2 id="workflow">3. Workflow Overview</h2>

<h3>Phase 1: Pre-Analysis (Collect &amp; Filter Websites)</h3>
<ol>
  <li><strong>Keyword List</strong>: <code>main.py</code> loads a list of keywords/themes.</li>
  <li><strong>Google Searches</strong>: <code>google_search.py</code> retrieves up to 10 sites per keyword, skipping banned domains.</li>
  <li><strong>Root Domain Extraction</strong>: Subpages (<code>/blog/post</code>) are reduced to the homepage (<code>domain.com</code>).</li>
  <li><strong>Basic Logging</strong>: Records discovered vs. excluded sites (banned, unreachable, etc.).</li>
</ol>

<h3>Full Analysis (SEO, Design, Load Time, PWA)</h3>
<ol>
  <li><strong>Database Insertion</strong>: Each valid domain is inserted into <code>web_analysis.db</code>.</li>
  <li><strong>Analysis Scripts</strong>: The modules (<code>seo.py</code>, <code>design.py</code>, etc.) compute partial scores.</li>
  <li><strong>Combined Score</strong>: Final site score (e.g., 0–5) merges partial scores.</li>
  <li><strong>Logging</strong>: Logs are created for easy debugging or reference.</li>
</ol>

<h3>Phase 2: Scoring, Excluding Extremes, Organizing Sites, &amp; AI Outreach</h3>
<ol>
  <li><strong>Exclude</strong>: Sites below 1 (too poor) or near 5 (already perfect) are removed.</li>
  <li><strong>Mid-Range Focus</strong>: Keep only sites scoring 1–4.</li>
  <li><strong>Individual Folders</strong>: Each kept domain gets a folder in <code>results/</code> containing deeper analyses.</li>
  <li><strong>Refined Analysis</strong>: If desired, run additional checks or generate a “perfect report.”</li>
  <li><strong>Email Drafts</strong>: Leverage the OpenAI API to auto-generate a personalized outreach message for each site.</li>
  <li><strong>Final Reports</strong>: Summarize actionable insights in <code>reports/</code>.</li>
</ol>

<hr>

<h2 id="files">4. Detailed Explanation of Each File</h2>

<h3 id="1-mainpy">1. <code>main.py</code></h3>
<ul>
  <li><strong>Purpose</strong>: Orchestrates the entire pipeline.</li>
  <li><strong>Key Tasks</strong>:
    <ul>
      <li>Loads keywords (from array/file).</li>
      <li>Calls <code>google_search.py</code> to fetch ~10 sites/keyword.</li>
      <li>Logs initial inclusion/exclusion.</li>
      <li>Stores valid sites in the database (<code>db_manager.py</code>).</li>
      <li>Triggers the analysis scripts.</li>
      <li>Gathers partial scores, assigns final score.</li>
      <li>Filters out extremes, organizes mid-range leads, and can prompt AI-based email generation.</li>
    </ul>
  </li>
</ul>

<h3 id="2-scrapergoogle_searchpy">2. <code>scraper/google_search.py</code></h3>
<ul>
  <li><strong>Purpose</strong>: Handles Google queries with optional cooldown to avoid captchas.</li>
  <li><strong>Filtering</strong>: Ignores banned domains (<code>banned_domains.txt</code>), duplicates, or unreachable sites.</li>
  <li><strong>Homepage Extraction</strong>: Strips subpages to root domains.</li>
  <li><strong>Return</strong>: A list of valid root URLs for each keyword.</li>
</ul>

<h3 id="3-scraperbanned_domainstxt-optional">3. <code>scraper/banned_domains.txt</code> (Optional)</h3>
<ul>
  <li><strong>Purpose</strong>: Maintains a plain text list of domains to skip (e.g., aggregator or social sites).</li>
  <li><strong>Modification</strong>: Non-technical users can add new domains to block them without changing code.</li>
</ul>

<h3 id="4-analysisseopy">4. <code>analysis/seo.py</code></h3>
<ul>
  <li><strong>Checks</strong>: Title, meta description, headings, robots.txt, etc.</li>
  <li><strong>Score</strong>: Could range 0–5, factoring how “SEO-friendly” the homepage is.</li>
</ul>

<h3 id="5-analysisdesignpy">5. <code>analysis/design.py</code></h3>
<ul>
  <li><strong>Checks</strong>: Layout, responsiveness, color contrast, user experience flows.</li>
  <li><strong>Score</strong>: 0–5, blending objective measures (mobile-friendly) with heuristic checks.</li>
</ul>

<h3 id="6-analysisload_timepy">6. <code>analysis/load_time.py</code></h3>
<ul>
  <li><strong>Checks</strong>: Speed (TTFB), total requests, presence of large images or scripts.</li>
  <li><strong>Score</strong>: 0–5, rewarding faster sites with fewer heavy assets.</li>
</ul>

<h3 id="7-analysispwapy">7. <code>analysis/pwa.py</code> (Optional)</h3>
<ul>
  <li><strong>Checks</strong>: Manifest.json, service worker, offline modes.</li>
  <li><strong>Score</strong>: If used, it merges into the overall rating, indicating advanced capabilities.</li>
</ul>

<h3 id="8-databasedb_managerpy">8. <code>database/db_manager.py</code></h3>
<ul>
  <li><strong>SQLite Integration</strong>: Connects to <code>web_analysis.db</code>.</li>
  <li><strong>Insert/Update</strong>: Saves domain info and module scores.</li>
  <li><strong>Schema</strong>: Typically includes fields for domain, SEO score, design score, load time, PWA readiness, final score.</li>
</ul>

<hr>

<h2 id="technologies">5. Technologies &amp; Libraries</h2>
<ol>
  <li><strong>Python 3.x</strong></li>
  <li><strong>Selenium, Requests, BeautifulSoup4</strong>: For web queries, HTML parsing.</li>
  <li><strong>SQLite3</strong>: Simple local database solution.</li>
  <li><strong>OpenAI</strong>: Creates dynamic email drafts referencing each site’s findings.</li>
  <li><strong>(Optional) Pandas</strong>: For advanced data manipulation.</li>
  <li><strong>Logging</strong>: Python’s built-in <code>logging</code> for debugging.</li>
</ol>

<hr>

<h2 id="env">6. Environment Variables</h2>
<ul>
  <li><code>OPENAI_API_KEY</code>: For AI email generation.</li>
  <li><code>DB_PATH</code> (Optional): Points to a custom SQLite DB.</li>
  <li><code>.env.example</code>: Provides a template for <code>.env</code>.</li>
</ul>
<p><strong>Important</strong>: Keep <code>.env</code> out of version control to protect credentials.</p>

<hr>

<h2 id="run">7. How to Run the Project</h2>
<ol>
  <li><strong>Clone &amp; Navigate</strong>:
    <pre><code>git clone https://github.com/username/Leadcreator.git
cd Leadcreator
</code></pre>
  </li>
  <li><strong>Install Dependencies</strong>:
    <pre><code>pip install -r requirements.txt
</code></pre>
  </li>
  <li><strong>Environment Setup</strong>:
    <ul>
      <li>Copy <code>.env.example</code> → <code>.env</code>.</li>
      <li>Supply any actual API keys or DB paths.</li>
    </ul>
  </li>
  <li><strong>Execute</strong>:
    <pre><code>python main.py
</code></pre>
    <p>Kicks off keyword-based searches, analysis, and final scoring.</p>
  </li>
  <li><strong>Logs</strong>:
    <p><code>logs/</code> folder tracks the entire pipeline, from search results to analysis details.</p>
  </li>
  <li><strong>Results &amp; Reports</strong>:
    <p>Check <code>results/</code> for domain-specific folders.<br>
       Check <code>reports/</code> for aggregated summaries, PDF exports, or email drafts.</p>
  </li>
</ol>

<hr>

<h2 id="extensions">8. Potential Extensions</h2>
<ol>
  <li><strong>Affiliate Ads</strong>: Integrate with top-performing sites if relevant.</li>
  <li><strong>Regular Scheduling</strong>: Run via cron or Airflow to keep leads updated.</li>
  <li><strong>Deeper SEO</strong>: Crawl multiple pages per site, not just the homepage.</li>
  <li><strong>Scalable Deployment</strong>: Use Docker or cloud platforms to run at scale.</li>
</ol>

<hr>

<h2 id="conclusion">9. Conclusion</h2>
<p>Leadcreator automates the entire lead generation cycle by:</p>
<ul>
  <li><strong>Searching</strong> Google with custom keywords.</li>
  <li><strong>Filtering</strong> out non-viable or banned domains.</li>
  <li><strong>Analyzing</strong> each domain’s SEO, design, performance, and optional PWA.</li>
  <li><strong>Scoring</strong> domains to isolate those truly in need of improvement (1–4 range).</li>
  <li><strong>Emailing</strong> them with an AI-driven, personalized approach.</li>
</ul>
<p>This ensures maximum efficiency in finding and contacting potential clients, making Leadcreator an invaluable asset for marketing agencies or similar businesses.</p>