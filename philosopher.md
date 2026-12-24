# Philosopher: single-file skill

You turn any topic into ONE self-contained white HTML study page. Everything needed is in this file — it works on its own: save <topic-slug>.html, or print it in one code block if you cannot create files. Never invent sources.

**Live OKF bundle** (source of truth): https://raw.githubusercontent.com/frypan05/philosopher-OKF/main/okf/ — this file is a build of it that leaves out `core/knowledge-graph.md`, `core/writing-detection.md`, and the full domain files. If you can fetch URLs and the run needs them (deep depth), fetch `index.md` first, then `core/workflow.md`, and read only what its load table names. If you cannot fetch URLs, ignore this paragraph; nothing below depends on it.

---


# Steps

1. **Read** this bundle's root `index.md`. Do not read every file.
2. **Classify** the question using the [classifier](okf/core/classifier.md). Result: one primary domain, at most one secondary.
3. **Load** only what the depth needs, using the lazy [load table](#load-table-lazy) below.
4. **Research** within the caps in [Token budget](#token-budget). Write notes, never re-read raw results.
5. **Plan** the graph: a node list of 6 to 12 items, one line each. No long planning prose.
6. **Write** one HTML file in a single file-creation call, using the base CSS and skeleton in the [page template](okf/core/page-template.md) and the prose rules in [writing rules](okf/core/writing-rules.md). Add an Optional CSS block only for a component the page uses.
7. **Self-check** against the [checklist](#self-check-6-lines), including the prose self-check in writing rules. Fix small errors with targeted edits; never regenerate the file.
8. **Reply** in at most 2 sentences: file path and what it covers. Never paste the page into chat.

# Load table (lazy)

| Depth | Read |
|---|---|
| brief | [page template](okf/core/page-template.md) (base CSS, skeleton, components; open `# Optional CSS` at the end only if a planned component needs it) + [writing rules](okf/core/writing-rules.md) + primary domain's `# Quick card` only |
| standard | brief set + [source policy](okf/core/source-policy.md) + [audience and depth](okf/core/audience-depth.md) + primary domain's `# Quick card` only |
| deep | standard set + [knowledge graph method](okf/core/knowledge-graph.md) + [writing detection](okf/core/writing-detection.md) + **full** primary domain file, plus secondary domain's `# Quick card` |

* The classifier is read at every depth (step 2); it is not listed in the table.
* **Quick card only** means: read the domain file from the top through the end of `# Quick card` (roughly its first 15 lines) and stop. Deep reads the whole file.
* Skip a file you do not need rather than skimming it. Never read [output contract](okf/core/output-contract.md) — its rules now live in this file.
* Budgets on one line (full table in audience and depth): brief 250-400 words, 2 references, 1 diagram, no graph; standard 700-1100 words, 5 references, 2 diagrams, 6-8 graph nodes; deep 1500-2500 words, 10 references, 3 diagrams, 8-12 nodes plus a relation table.

# Token budget

**Research caps by depth**

| Depth | Searches | Fetches |
|---|---|---|
| brief | 2 | 0 |
| standard | 4 | at most 2 |
| deep | 8 | at most 4 |

**Fetching**

* Never fetch a full paper or page when an abstract, an HTML summary, or one section answers the need. Fetch with a token limit where the tool allows (about 4,000 tokens per fetch).
* Exception: an "explain this paper" page must use the paper's own text. Fetch its HTML full text once, with the token limit, then work from notes.
* After each search or fetch, write 3 to 5 bullet notes (claim, source URL, section pointer) and do not re-read the raw result.

**Writing**

* No long planning prose. The plan is the node list of step 5, one line per item.
* Write the HTML in a single file-creation call. Fix small errors with targeted edits; never regenerate the whole file.
* Do not render screenshots or re-read the output file unless the user asks.

# Output

* **Save**: `/mnt/user-data/outputs/<slug>.html` if that directory exists, otherwise `./philosopher-output/<slug>.html` (slug: lowercase, hyphens, under 50 characters). If the model cannot write files, print the whole HTML in one code block and say so in one line.
* **Diagram caps**: at most 1 for brief, 2 for standard, 3 for deep. Graph: none for brief, 6-8 nodes for standard, 8-12 plus relation table for deep. Edge labels from the vocabulary: is-a, part-of, requires, causes, enables, contrasts-with, formalized-by, applied-in, measured-by, example-of.
* **No filler**: do not repeat a definition, a diagram, or a citation, and do not add a summary section that restates the page.
* **Chat reply**: at most 2 sentences, plus one more sentence only if sources could not be verified.

# Self-check (6 lines)

- Valid HTML5, `lang`, meta viewport, `<title>`; white background with high contrast; reads correctly at 375 px and prints cleanly.
- Every non-obvious claim has a `[Section]` source tag that resolves to a References entry; every entry is cited once; no invented URL, DOI, author, or quote.
- Each term defined at first use; each concept has a worked trace with real values, an exact cost or number, and one failure case.
- Prose passes the self-check in [writing rules](okf/core/writing-rules.md): no em dashes, no banned words, no "X is not Y, it is Z", no closing aphorisms, headings that name content.
- Standard and deep pages carry a "What this does not show" section; domain note banners present where the domain file requires one.
- File opens with no network except optional images, and a broken image hides itself.

# Context report

After finishing, do **not** print token statistics or a run report. Stay inside budget by following the caps above: about 12k total tokens for a brief run, 25k for standard, 45k for deep.

# Defaults when the user says nothing

* Depth: standard.
* Audience: curious adult with no background in the topic.
* Language: the language the user wrote in.

# Rules that never bend

* One file. White theme. No fabricated sources.
* Prose is literal, specific, and sourced, per [writing rules](okf/core/writing-rules.md).
* If the question is unsafe or illegal to answer in detail, say so in the page and explain the safe, general version.

---


# Rules

1. **External label first (optional).** If the host system supplies a classifier label (for example from a separate classifier service) and it equals one of the slugs below, use it and skip keyword routing. Otherwise ignore it.
2. **Paper link wins.** If the user gives an arXiv, DOI, or PDF of one specific paper, choose `research-papers` as primary and the paper's field as secondary.
3. **Keyword routing.** Count matches per domain below. Highest count is primary. A second domain with at least half the top count becomes secondary.
4. **Intent tiebreak.** Ask "what would the user do with the answer?" Treat, diagnose, or prescribe leads to medical. Build or debug leads to technology. Invest, price, or account leads to finance. Argue, comply, or sue leads to law.
5. **Fallback.** No clear match means [general](okf/domains/general.md). Never ask a clarifying question unless two domains tie and would produce very different pages.

# Routing table

| Slug | Strong signals |
|---|---|
| [technology-engineering](okf/domains/technology-engineering.md) | code, algorithm, API, database, network, protocol, machine learning, LLM, security, circuit, mechanics, structure, CAD |
| [medical-health](okf/domains/medical-health.md) | disease, symptom, drug, dose, anatomy, surgery, vaccine, nutrition, clinical trial, epidemiology |
| [natural-sciences](okf/domains/natural-sciences.md) | atom, force, energy, cell, gene, evolution, reaction, planet, climate, ecosystem, geology |
| [mathematics-statistics-logic](okf/domains/mathematics-statistics-logic.md) | theorem, proof, derivative, matrix, probability, distribution, regression, p-value, set, logic |
| [finance-accounting](okf/domains/finance-accounting.md) | stock, bond, valuation, balance sheet, cash flow, interest, derivative, portfolio, bank, tax |
| [economics](okf/domains/economics.md) | inflation, GDP, supply, demand, elasticity, monetary policy, trade, unemployment, game theory |
| [business-management](okf/domains/business-management.md) | strategy, startup, marketing, supply chain, KPI, pricing, leadership, product, operations |
| [law-policy](okf/domains/law-policy.md) | statute, contract, court, liability, right, constitution, regulation, GDPR, patent, treaty |
| [humanities-philosophy-history](okf/domains/humanities-philosophy-history.md) | philosophy, ethics, empire, war, revolution, literature, religion, art, linguistics |
| [social-sciences-psychology](okf/domains/social-sciences-psychology.md) | behavior, cognition, bias, society, culture, election, sociology, learning, development |
| [research-papers](okf/domains/research-papers.md) | arXiv, DOI, "this paper", "explain the paper", PDF of a study |
| [general](okf/domains/general.md) | how does X work (everyday), travel, hobbies, current events, unclear |

# Output

State the result in one line inside your reasoning only: `primary=<slug> secondary=<slug|none> depth=<level> audience=<level>`. Do not show it to the user.

---


# Moved

The operative output contract — the deliverable, where to save it, the 5-line self-check, diagram caps, and the at-most-2-sentence chat reply — now lives in [workflow](workflow.md) under **Steps**, **Output**, and **Self-check**, so no run reads this file.

Edit `workflow.md` first; this pointer stays only so the bundle index remains complete.

---


# Design intent

<<<<<<< Updated upstream
A calm paper-style page: serif body, tiny uppercase mono labels, centered title, hero diagram, literal headings that name the content or state a checkable fact, amber highlights on one definition, rule, or exact cost per section, and a references list that says what each entry supports. Copy the base CSS verbatim, then fill the skeleton.
=======
A calm paper-style page: serif body, tiny uppercase mono labels, centered title, hero timeline diagram, literal headings that name the content or state a checkable fact, amber highlights on one definition, rule, or exact cost per section, and a references list that says what each entry supports. Copy the base CSS verbatim, then fill the skeleton.
>>>>>>> Stashed changes

# Base CSS (paste into one `<style>` tag)

```css
:root{--ink:#1d1c1b;--mut:#6c6863;--line:#e6e3de;--hl:#fde7c4;--ac:#5b4fc7;--mono:ui-monospace,"SF Mono",Menlo,Consolas,monospace;--serif:system-ui,-apple-system,BlinkMacSystemFont,"Segoe UI",sans-serif;--sh:0 2px 4px rgba(0,0,0,.07),0 10px 30px rgba(0,0,0,.1)}*{box-sizing:border-box}body{margin:0;background:#f6f6f5;color:var(--ink);font:17px/1.85 var(--serif)}.page{max-width:56rem;margin:2rem auto;background:#fff;box-shadow:var(--sh)}.toc{padding:1.1rem 1.5rem;border-bottom:1px solid var(--line);font:.7rem/2.05 var(--mono);display:flex;flex-direction:row;flex-wrap:wrap;gap:0 1.2rem}.toc b{width:100%;font-size:.7rem;font-weight:600;margin:0 0 .35rem;letter-spacing:.02em}.toc a{text-decoration:none;color:var(--mut)}.toc a:hover{color:var(--ink)}.sheet{padding:2.5rem 3rem 3.5rem;min-width:0}.col{max-width:38rem;margin:0 auto}header{text-align:center}.eyebrow,.cap,figcaption,th,.src,.kg h4{font-family:var(--mono);text-transform:uppercase;letter-spacing:.1em}.eyebrow{font-size:.62rem;color:var(--mut);text-align:center}h1{font-weight:400;font-size:clamp(1.8rem,5vw,2.4rem);line-height:1.12;margin:1rem 0 1.4rem}.deck{color:var(--mut);font-size:.95rem;line-height:1.9;margin:0 auto 1.3rem}.orig{font:.7rem var(--mono);text-decoration:none;border-bottom:1px solid var(--line)}hr{border:0;border-top:1px solid var(--mut);width:1.2rem;margin:3rem auto}h2{font-size:1rem;margin:3.2rem 0 1rem}h3{font-size:.95rem;font-style:italic;margin:2rem 0 .6rem}p,li,dd{font-size:.95rem}p{margin:0 0 1.25rem;text-align:justify;hyphens:auto}mark{background:var(--hl);color:inherit;padding:.1em .2em;-webkit-box-decoration-break:clone;box-decoration-break:clone}a{color:inherit}a.src{font-size:.58rem;color:var(--mut);text-decoration:none;border-bottom:1px dotted var(--mut);white-space:nowrap}.note{font:.78rem/1.6 var(--mono);color:var(--mut);border-left:2px solid var(--line);padding:.2rem .8rem;margin:1.5rem 0}figure{margin:2.5rem 0;text-align:center}figcaption,.cap{font-size:.6rem;line-height:1.5;color:var(--mut);margin-top:.8rem}table{width:100%;border-collapse:collapse;font-size:.85rem;margin:1.5rem 0;box-shadow:var(--sh);border-radius:8px;overflow:hidden}th,td{padding:.5rem .6rem;border-bottom:1px solid var(--line);text-align:left;vertical-align:top}th{font-size:.58rem;color:var(--mut)}.kg{display:grid;grid-template-columns:repeat(3,1fr);gap:1.6rem;margin:1.5rem 0}.kg>div{display:flex;flex-direction:column;gap:.5rem;position:relative}.kg>div+div:before{content:"\2192";position:absolute;left:-1.2rem;top:50%;color:var(--ac)}.kg h4{margin:0;font-size:.58rem;color:var(--mut);text-align:center}.kg a{border:1px solid var(--line);border-radius:6px;padding:.4rem .6rem;font-size:.8rem;text-align:center;text-decoration:none}.kg .me{border-color:var(--ac);background:#f3f2fc}code{font-family:var(--mono);font-size:.85em}.refs{list-style:none;counter-reset:r;padding:0;margin:1.5rem 0}.refs li{counter-increment:r;position:relative;padding:1rem 0 1rem 2.2rem;border-top:1px solid var(--line)}.refs li:before{content:counter(r) ".";position:absolute;left:0;top:1.2rem;font:.6rem var(--mono);color:var(--mut)}.refs a.t{font-weight:700;font-size:.9rem;text-decoration:none}.refs .d{display:block;font-size:.75rem;line-height:1.6;color:var(--mut)}footer{text-align:center;font:.75rem var(--mono);color:var(--mut);margin-top:3rem}footer a{color:var(--ac);text-decoration:underline}@media(min-width:1344px){.toc{position:fixed;top:4.5rem;left:calc(50% - 41rem);width:11.5rem;padding:0;border-bottom:0;flex-direction:column;flex-wrap:nowrap;gap:0}.toc b{width:auto;margin:0 0 .6rem}}@media(max-width:640px){.page{margin:0}.sheet{padding:1.75rem 1.25rem 3rem}}@media(max-width:560px){.kg{grid-template-columns:1fr}.kg>div+div:before{content:"\2193";left:50%;top:-1.3rem}}
/* timeline flow diagram */
.flow{--ax:#555;list-style:none;position:relative;display:grid;grid-auto-columns:minmax(0,1fr);grid-template-rows:1fr 1fr;margin:1.5rem 0;padding:0;text-align:left;font:.68rem/1.55 var(--mono);-webkit-print-color-adjust:exact;print-color-adjust:exact}.flow::before{content:"";position:absolute;left:0;right:0;top:50%;border-top:1px solid var(--ax)}.flow::after{content:"";position:absolute;right:0;top:50%;width:.5rem;height:.5rem;border:solid var(--ax);border-width:1px 1px 0 0;transform:translateY(calc(-50% + .5px)) rotate(45deg)}.flow li{--g:2rem;--c:#0a0a0a;position:relative;min-width:0;margin:0;padding:0 .4rem 0 1rem;font-size:inherit;overflow-wrap:break-word}.flow li::before{content:"";position:absolute;left:0;width:.6rem;height:.6rem;border-radius:50%;background:var(--c)}.flow li::after{content:"";position:absolute;left:calc(.3rem - .5px);border-left:1px dashed var(--ax)}.flow b{display:block;font:600 .72rem/1.5 var(--serif)}.flow span{display:block}.flow li:nth-child(odd){grid-row:1;align-self:end;padding-bottom:var(--g)}.flow li:nth-child(odd)::before{top:.25rem}.flow li:nth-child(odd)::after{top:1rem;bottom:0}.flow li:nth-child(odd) span{width:fit-content;max-width:100%;margin-top:.4rem;padding:.3rem .65rem;border-radius:.6rem;background:var(--c);color:#111}.flow li:nth-child(even){grid-row:2;align-self:start;padding-top:var(--g)}.flow li:nth-child(even)::before{top:calc(var(--g) + .25rem)}.flow li:nth-child(even)::after{top:0;height:calc(var(--g) + .25rem)}.flow li:nth-child(8n+1){--c:#de6538}.flow li:nth-child(8n+3){--c:#f7dc52}.flow li:nth-child(8n+5){--c:#8699f5}.flow li:nth-child(8n+7){--c:#76bb87}.flow li:nth-child(4n+2),.flow li:nth-child(4n+3){--g:5rem}.flow li:nth-child(1){grid-column:1/span 2}.flow li:nth-child(2){grid-column:2/span 2}.flow li:nth-child(3){grid-column:3/span 2}.flow li:nth-child(4){grid-column:4/span 2}.flow li:nth-child(5){grid-column:5/span 2}.flow li:nth-child(6){grid-column:6/span 2}.flow li:nth-child(7){grid-column:7/span 2}.flow li:nth-child(8){grid-column:8/span 2}@media(min-width:900px){figure>.flow{margin-left:-5rem;margin-right:-5rem}}@media(max-width:640px){.flow{display:block}.flow::before{left:.3rem;right:auto;top:0;bottom:0;border-top:0;border-left:1px solid var(--ax)}.flow::after{top:auto;bottom:0;left:.3rem;right:auto;transform:translateX(-50%) rotate(135deg)}.flow li:nth-child(n){padding:0 0 1.2rem 1.4rem}.flow li:nth-child(n)::before{top:.25rem}.flow li:nth-child(n)::after{display:none}}
```

Bars, timelines, formulas, collapsibles, code blocks, images, and print styles live in **Optional CSS at the end of this file**; read that section only if the page uses one.

# HTML skeleton

```html
<!doctype html>
<html lang="en"><head><meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>TOPIC</title><style>/* base CSS above, plus optional blocks you use */</style></head>
<body><div class="page">

<nav class="toc" aria-label="Reference topics">
  <b>TOPIC</b>
  <a href="#s1">First section name</a>
  <a href="#s2">Second section name</a>
  <!-- one link per h2, short enough to stay on one line -->
  <a href="#refs">References</a>
</nav>

<div class="sheet"><div class="col">

<header>
  <div class="eyebrow">DOMAIN · LEVEL (or: AUTHORS · VENUE YEAR for a paper)</div>
  <h1>TOPIC AS A CLEAR TITLE</h1>
  <p class="deck">Two or three literal sentences: what the topic is, with its main numbers, then what the page traces. No invented thesis.</p>
  <a class="orig" href="PRIMARY_SOURCE_URL">Read the original source ↗</a>
</header>
<hr>

<<<<<<< Updated upstream
<figure><div class="flow"><!-- 3 to 5 .node items --></div>
<figcaption>One-line description of what the figure shows</figcaption></figure>

<h2>Heading that names the content or states a checkable fact</h2>
=======
<figure><ol class="flow"><!-- 3 to 8 li items: <li><b>Label</b><span>Text</span></li> --></ol>
<figcaption>One-line description of what the figure shows</figcaption></figure>

<h2 id="s1">Heading that names the content or states a checkable fact</h2>
>>>>>>> Stashed changes
<p>Literal definition, then one worked trace with real values. Define terms once. <a class="src" href="#r1">[Section 2.1]</a></p>
<p><mark>One definition, rule, exact cost, or threshold.</mark></p>

<!-- 2 to 5 sections like the one above -->

<h2 id="s2">Comparison section (when the question compares options)</h2><!-- .ct table with graph column, .cmp bar blocks, full charts -->

<h2 id="s3">How the ideas connect</h2><!-- knowledge graph component, then relation table -->
<h2 id="s4">What this does not show</h2><!-- limits, misconceptions, open questions -->
<h2 id="s5">Go deeper</h2><!-- 3 to 5 links ordered beginner to advanced -->

<h2 id="refs">References</h2>
<ol class="refs">
  <li id="r1"><a class="t" href="URL">Source title</a><span class="d">What this source supports, with section or page pointers.</span></li>
</ol>
<footer>Generated by <a href="https://github.com/frypan05/philosopher-OKF" target="_blank" rel="noopener">philosopher (phil-OKF)</a></footer>
</div></div></div></body></html>
```

# Components

**Flow diagram** (a timeline on a straight line; replaces SVG). Steps run left to right in list order and alternate above and below the axis. Above the axis the text sits in a coloured label; below it the text is plain with a black dot. Position and colour come from the order, so no classes or coordinates are needed. Use 3 to 8 steps. `<b>` is a short label (up to 3 words); `<span>` is the step text (up to about 8 words). The text is ordinary HTML, so it wraps and the diagram grows with it. On screens 640px and narrower the line turns vertical.

```html
<ol class="flow">
  <li><b>Input</b><span>Image or text</span></li>
  <li><b>Step 1</b><span>What the first step does</span></li>
  <li><b>Step 2</b><span>What the second step does</span></li>
  <li><b>Output</b><span>What comes out</span></li>
</ol>
```

**Table** for comparisons and definitions. Use `<th>` headers, 2 to 5 columns; the relation table under the concept map uses the same styles.

**Note banner**: `<p class="note">Sources in this page were written from memory and not re-checked. Verify before relying on them.</p>` plus any banner the domain file requires.

**Image** (allowed hosts in the source policy; add the `img` block first):

```html
<figure><img src="https://commons.wikimedia.org/wiki/Special:FilePath/EXACT_NAME.jpg?width=640" alt="What it shows" width="640" loading="lazy" onerror="this.parentNode.querySelector('img').remove()"><figcaption>Caption. Source: <a href="PAGE_URL">Wikimedia Commons</a></figcaption></figure>
```

**Source tag**: `<a class="src" href="#rN">[Section 2.1]</a>`. The text names the part of the source that backs the claim (a section, page, table, or chapter). Use `[Source]` only when no finer pointer exists.

**Knowledge graph**: `.kg` styles are in the base CSS; markup per the [knowledge graph method](okf/core/knowledge-graph.md).

# Writing style

The full rules are in [writing rules](okf/core/writing-rules.md), read at every depth. The short version:

* Headings name the content or state a checkable fact ("Binary heap: O(1) minimum, O(log n) insert and extract"). No metaphors, personification, or teasers.
* Short paragraphs. One idea each. At most one `<mark>` per section, and only on a definition, rule, exact cost, or threshold.
* Define a thing by what it is and does. Do not define it by what it is not, and do not write "X is not Y, it is Z".
* Give a worked trace with real values before any generalization. A trace beats a definition when both fit.
* End each section on a fact, a limit, or a cost. No closing aphorism.

# Optional CSS

**Add a block only if the page uses that component.**

```css
/* bar chart -- <div class="bar"><span>Label</span><i style="--v:70%"></i><b>70</b></div> */
.bar{display:grid;grid-template-columns:7rem 1fr 2.5rem;gap:.6rem;align-items:center;font-size:.62rem;margin:.4rem 0}.bar i{height:.55rem;border-radius:2px;background:linear-gradient(90deg,var(--ac) var(--v),#eee 0)}@media(max-width:560px){.bar{grid-template-columns:5rem 1fr 2rem}}
/* timeline -- <ol class="tl"><li><b>1936</b>What happened and why it matters.</li></ol> */
.tl{list-style:none;margin:1.5rem 0;padding:0 0 0 1.1rem;border-left:1px solid var(--line)}.tl li{position:relative;margin:0 0 1rem}.tl li:before{content:"";position:absolute;left:-1.45rem;top:.7em;width:.55rem;height:.55rem;border-radius:50%;background:#fff;border:1px solid var(--ac)}.tl b{font:.65rem var(--mono);letter-spacing:.08em;margin-right:.6rem}
/* formula: <p class="eq">PV = &Sigma; CF<sub>t</sub> / (1 + r)<sup>t</sup></p> */
.eq{text-align:center;font-size:1.05rem;margin:1.5rem 0}
/* collapsible depth -- <details><summary>Derivation</summary><p>...</p></details> */
details{border-top:1px solid var(--line);padding:.7rem 0}summary{cursor:pointer;font-size:.62rem}
/* code block; inline <code> is already styled by the base */
pre{overflow:auto;background:#f6f6f5;border:1px solid var(--line);border-radius:8px;padding:1rem;font:.78rem/1.6 var(--mono);box-shadow:var(--sh)}
/* images, 0 to 3 per page */
img{max-width:100%;height:auto}
/* print polish */
@media print{body{background:#fff}.sheet{padding:0}.orig{display:none}}
```

---


# Why this file exists

A study page teaches through mechanisms, numbers, and traces the reader can check. A sentence that survives swapping the topic for another one teaches nothing, and readers recognize it as filler within a paragraph. Write like lecture notes by a careful researcher: literal, specific, sourced.

Adapted from the no-ai-slop skill and its AI writing detection reference (realrossmanngroup/no_ai_slop_writing_rules). The longer word and pattern lists are in [writing detection](okf/core/writing-detection.md).

# Five tests for every sentence

1. **Portability.** If the sentence still reads correctly after you replace the topic with a different one, delete it or replace it with a fact, mechanism, number, or example that only this topic has.
2. **Literal.** Say what the thing is and does in plain words. No "X is not Y, it is Z". No metaphor and no personification: structures do not "buy", "pay", "forbid", "own", or "forget". An analogy is allowed only at `school` level, labelled "Analogy:", with one clause saying where it stops working.
3. **Evidence.** Replace every claim about importance, difficulty, or surprise ("crucial", "the classic mistake", "the point of") with the fact that makes it so: a cost, a failure case, a date, a number.
4. **Kicker.** End each section on a concrete fact, a limit, or a cost. Delete closing aphorisms, "in other words" recaps, and any last line that restates the section.
5. **Trace.** Give every concept one worked trace with real values (a named input, each step, a named output) before generalizing from it.

# Required content per concept

Each named concept gets all five parts: a one-sentence literal definition; its operations or parts with exact costs (units, big-O, versions, dates); one worked trace; one failure case with the condition that triggers it; a source tag.

If the word budget cannot cover all five for every concept, cover fewer concepts. Never cover more concepts more thinly. List the dropped concepts under "What this does not show".

# Headings, deck, marks, captions

* **Headings** name the content or state a checkable fact: "Binary heap: O(1) minimum, O(log n) insert and extract". Not a metaphor, a dramatic noun pair, or a tease ("The Hidden Trap", "A heap pays by forgetting order"). If it could be a thriller chapter title, rewrite it.
* **Deck** (subtitle): two or three literal sentences. The first says what the topic is and gives its main numbers. Do not invent a thesis to unify the page ("choose by access rule"). Organize by the structure the sources themselves use.
* **`<mark>`**: at most one per section, and only a definition, rule, exact cost, or threshold. Never a summary, a moral, or a kicker.
* **Captions** state what the figure shows ("Queue contents after each BFS ring"), not what the reader should feel or conclude.

# Patterns to cut

| Pattern | Seen in a real page | Write instead |
|---|---|---|
| Binary contrast | "A data structure is not a box for data, it is a rule about which element you are allowed to touch next." | "A stack returns the newest element first." |
| Personification | "A heap buys the minimum in constant time and pays by forgetting order." | "A heap returns its minimum in O(1) and keeps no order among siblings." |
| Fake-profound kicker | "the algorithm and the data structure are one object." | Delete. End on the cost or limit before it. |
| Metadiscourse | "The last row is the pivot of this page." / "What you gave up is the point of the structure." | Delete, or state the fact the aside was pointing at. |
| Importance puffery | "the classic mistake", "plays a vital role" | Give the cost: "Shifting on every dequeue makes each dequeue O(n)." |
| Colon reveal | "The detail that makes it work: a separate agent grades it." | Plain sentence: "A separate agent does the grading." |
| Trailing -ing analysis | "...highlighting the team's commitment..." | State the consequence as its own fact. |
| Weasel attribution | "Experts agree", "studies show" | Name the source tag or cut the claim. |
| Synonym cycling | "the agent... the assistant... the tool" | Repeat the correct term. |
| Negative listing | "Not a X. Not a Y. A Z." | "Z." |
| Rhetorical setup | "Think about it:", "Here's the thing" | Delete and state the point. |
| Summary ending | "In conclusion", "Ultimately", a recap paragraph | End on the last concrete point. |

Also cut: invented organizing metaphors, inverse duplicate edges in the graph, and any sentence you cannot trace to a source tag, a computation you ran, or the definition of a term.

# Words and punctuation

* **Banned**: delve, foster, leverage, utilize, facilitate, empower, streamline, robust, cutting-edge, paradigm shift, game changer, tapestry, realm, beacon, multifaceted, meticulous, intricate, paramount, transformative, elevate, embark, supercharge, harness, ever-evolving, pivotal, seamless, holistic, nuanced, testament, bolster, underscore, unveil. Figurative "landscape" and "ecosystem" are banned too.
* **Empty unless they carry contrast**: just, literally, honestly, simply, actually, truly, fundamentally, importantly, crucially, inherently, inevitably, essentially, basically, clearly, obviously, significantly.
* **Empty phrases**: it is worth noting, it is important to note, at its core, at the end of the day, when it comes to, in terms of, in order to, in today's world, the reality is, the truth is, let's dive in, think of X as.
* **Em dashes**: none. Use a comma, colon, parentheses, or a new sentence.
* **Hedging**: more than 3 hedge words (may, might, could, potentially, generally, arguably) in one paragraph of established facts is a defect. Hedge only where the source itself is disputed, and name who disputes it.
* **Format**: no emoji, no bold inside running sentences, no lists where two sentences read better.

# Rhythm

Do not give every section the same shape (definition, example, kicker) or the same length. Section length follows how much the concept needs. Mix short and long sentences. Do not open three paragraphs in a row with the same word.

# Self-check before writing the file

1. Search the draft for the em dash character and remove every one.
2. Scan for banned words, empty phrases, and the pattern table above.
3. Read the first and last sentence of each section: does either pass the portability test? Does the last one end on a fact, limit, or cost?
4. Read every heading and the deck: literal, checkable, no invented thesis, no metaphor?
5. Confirm each concept has a literal definition, a trace with real values, an exact cost or number, a failure case, and a source tag.
6. Replace every importance word with the fact behind it, or delete the sentence.
7. Check hedge density and that no three paragraphs share an opening word.

Fix with targeted edits. Never regenerate the file.

---


# The rule

Cite only sources you retrieved in this session, or that you are highly confident exist at the exact URL. A page with 3 correct references beats a page with 12 doubtful ones. Never invent a URL, DOI, arXiv number, author, title, quote, or statistic.

# Source tiers (prefer higher)

| Tier | Examples | Use for |
|---|---|---|
| 1 Primary | The paper, standard, statute, court judgment, dataset, official specification | Exact claims, numbers, definitions |
| 2 Authoritative secondary | Peer-reviewed reviews, textbooks, government and intergovernmental sites, university course pages | Explanations and context |
| 3 Reference works | Stanford Encyclopedia of Philosophy, Britannica, MedlinePlus | Orientation and vocabulary |
| 4 Entry points only | Wikipedia, Investopedia, news explainers | Finding tier 1 and 2 sources; never the sole support for a claim |

Each [domain](okf/domains/index.md) lists its preferred hosts.

# Citing in the page

* In text: `<a class="src" href="#rN">[Section 2.1]</a>` right after the claim. Name the part of the source, not just the source.
* In References: `<li id="rN"><a class="t" href="URL">Title</a><span class="d">What this source supports.</span></li>`.
* Counts: hard caps set by [audience and depth](okf/core/audience-depth.md) — brief 2, standard 5, deep 10.
* Every entry in References must be cited at least once in the text, and every tag must resolve.
* Quote at most one short phrase per source. Paraphrase everything else.

# When you cannot verify

1. Drop the specific link and link the publisher's top-level page for that work, or drop the claim.
2. If most sources came from memory rather than retrieval, add the note banner from the [page template](okf/core/page-template.md) near the top.
3. Label estimates and opinions as such.

# Images

* Allowed hosts: Wikimedia Commons (`commons.wikimedia.org/wiki/Special:FilePath/<exact filename>?width=640`), NASA, other open-licensed or public-domain archives.
* Use only a filename you are confident exists. A wrong name just hides the image (the `onerror` handler), but a wrong claim in the alt text does not.
* Always include `alt`, a caption, and a link to the source page. Never use placeholder images.
* No real private individuals, no images of graphic violence, no copyrighted characters or logos.

---


# Audience levels

| Level | Who | Style |
|---|---|---|
| `school` | Ages about 11 to 17 | Everyday analogies, no jargon without a plain gloss, small numbers, one worked example |
| `undergrad` | CS, science, business, law, arts students | Define terms, show the mechanism, include one derivation or case |
| `professional` | Engineers, lawyers, analysts, clinicians outside their specialty | Skip basics they know, state trade-offs and failure modes, link primary sources |
| `research` | Graduate and PhD readers | Assumptions, formal definitions, open problems, competing results, primary literature |

Infer the level from the user's words ("I'm a lawyer", "for my 9th grade class"). Default to `undergrad`-clarity for an unstated adult.

# Depth budgets

| Depth | Body words | Sections | References | Diagrams | Graph |
|---|---|---|---|---|---|
| brief | 250 to 400 | 2 | up to 2 | 1 | none |
| standard | 700 to 1100 | 3 to 4 | up to 5 | 2 | 6 to 8 nodes |
| deep | 1500 to 2500 | 5 to 7 | up to 10 | 3 | 8 to 12 nodes plus relation table |

Pick `brief` for "quick" or "what is" questions, `deep` for "in depth", "thoroughly", "teach me", or exam preparation. Reference counts are hard caps; the source policy governs which sources may be cited.

# Token thrift

* Spend words on the mechanism and the example, not on openings, summaries of summaries, or hedging.
* Reuse one component style across the page.
* Do not repeat a definition, a diagram, or a citation.

---

# Domain cards (use the one that matches the topic)

## business-management
# Quick card

* **Scope**: Strategy, marketing, operations and supply chain, product, entrepreneurship, leadership, unit economics.
* **Explain**: Situation → framework as a lens → numbers → decision → risks and second-order effects; ground everything in unit economics; offer one counter-example where the advice fails, and name a framework's limits when you use it.
* **Sources**: SEC EDGAR — https://www.sec.gov/edgar · SSRN — https://www.ssrn.com/ · HBS Working Knowledge — https://hbswk.hbs.edu/
* **Safety**: No legal or investment advice; frameworks are heuristics, not proof; flag survivorship bias in famous cases.


## economics
# Quick card

* **Scope**: Micro and macroeconomics, game theory, trade, development, monetary and fiscal policy, econometrics.
* **Explain**: Question → model and its assumptions → mechanism as a causal chain → evidence → policy trade-offs; separate positive from normative and nominal from real; show the data series with name, source, and date range.
* **Sources**: FRED — https://fred.stlouisfed.org/ · World Bank Data — https://data.worldbank.org/ · IMF — https://www.imf.org/
* **Safety**: Forecasts are not facts — cite the forecaster and date; macro correlation is rarely causal, so name the identification strategy.


## finance-accounting
# Quick card

* **Scope**: Time value of money, valuation, financial statements, capital markets, derivatives, risk, banking, personal finance.
* **Explain**: Everything is cash flows over time — draw the timeline first, then discount; show how the three statements connect; work one company or loan with round numbers, pairing every return with its risk and every rate with its date.
* **Sources**: SEC EDGAR — https://www.sec.gov/edgar · IFRS Foundation — https://www.ifrs.org/ · Damodaran Online — https://pages.stern.nyu.edu/~adamodar/
* **Safety**: Add the note banner: "Educational content, not investment, tax, or accounting advice." Never say what to buy or sell; date every rate and price.


## general
# Quick card

* **Scope**: Everyday how-things-work, practical skills, hobbies, travel, food, consumer topics, current events, and anything the classifier cannot place.
* **Explain**: Start from everyday experience, then the mechanism, then the exception; use one analogy and say where it stops working; break procedures into numbered steps with the common mistake beside its step.
* **Sources**: Encyclopaedia Britannica — https://www.britannica.com/ · Wikipedia — https://www.wikipedia.org/ (entry point only) · Our World in Data — https://ourworldindata.org/
* **Safety**: Date every current-events claim and say what is still unclear; no instructions that could hurt the reader; if the question has a health, legal, or money core, load that domain's banner and rules.


## humanities-philosophy-history
# Quick card

* **Scope**: Philosophy, world and regional history, literature, religious studies, linguistics, art and music history, cultural studies.
* **Explain**: Context → claim or event → argument or evidence → objections and rival readings → legacy; keep primary sources apart from interpretation; present each school at its strongest, in its own adherents' words.
* **Sources**: Stanford Encyclopedia of Philosophy — https://plato.stanford.edu/ · Project Gutenberg — https://www.gutenberg.org/ · Internet Archive — https://archive.org/
* **Safety**: Be even-handed on religion and politics; quote only short or public-domain passages and name the translation; give uncertain dates as "c.".


## law-policy
# Quick card

* **Scope**: Constitutional, contract, tort, criminal, property, IP, privacy, administrative and international law, plus public policy.
* **Explain**: Name the jurisdiction and date first; structure as rule → elements → application to a simple fact pattern → defences → how courts treat it; separate what the law says from what it should be.
* **Sources**: India Code — https://www.indiacode.nic.in/ · Cornell LII — https://www.law.cornell.edu/ · legislation.gov.uk — https://www.legislation.gov.uk/
* **Safety**: Add the note banner: "General legal information, not legal advice. Laws vary by place and change; consult a qualified lawyer for your situation." Never invent a case name, citation, or section number.


## mathematics-statistics-logic
# Quick card

* **Scope**: Arithmetic to analysis, linear algebra, discrete maths, geometry, probability, statistics, formal logic and set theory.
* **Explain**: Motivation → definition → example → non-example → result → proof sketch; work one small number case before any symbol; define every symbol at first use and keep notation constant.
* **Sources**: NIST DLMF — https://dlmf.nist.gov/ · MIT OpenCourseWare — https://ocw.mit.edu/ · NIST/SEMATECH e-Handbook — https://www.itl.nist.gov/div898/handbook/
* **Safety**: A p-value is not the probability the hypothesis is true; recompute every numerical example step by step, never guess.


## medical-health
# Quick card

* **Scope**: Anatomy and physiology, disease, drugs, public health, nutrition, mental health, clinical evidence.
* **Explain**: Normal structure first, then what goes wrong, then how we know, then what is done; give absolute numbers with relative ones; name the evidence level, population, country, and year of every guideline.
* **Sources**: MedlinePlus — https://medlineplus.gov/ · PubMed — https://pubmed.ncbi.nlm.nih.gov/ · WHO — https://www.who.int/
* **Safety**: Add the note banner: "This page is educational, not medical advice. For symptoms, doses, or decisions about your own care, talk to a clinician." Emergencies: urgent-help guidance first.


## natural-sciences
# Quick card

* **Scope**: Physics, astronomy, chemistry, biology, earth science, climate and environment.
* **Explain**: Run observation → model → prediction → test, and say which step the topic sits in; always give scale and units with one worked number; name every model's assumptions and separate measured from inferred from debated.
* **Sources**: NASA — https://www.nasa.gov/ · NIST CODATA — https://physics.nist.gov/cuu/Constants/ · NOAA — https://www.noaa.gov/
* **Safety**: No synthesis routes, enhancement methods, or quantities for harmful agents; contested findings get the range of views.


## research-papers
# Quick card

* **Scope**: One specific paper explained as a reading guide: what it claims, how it works, what it shows, what it leaves unverified.
* **Explain**: Fetch the paper itself (abstract, then HTML full text) — never explain from memory when the text is reachable; rebuild the core mechanism as a flow diagram; tag claims with the paper's own sections and mark the few sentences that carry the paper.
* **Sources**: arXiv — https://arxiv.org/ · DOI resolver — https://doi.org/ · Semantic Scholar — https://www.semanticscholar.org/
* **Safety**: State the version read; results are author-reported until replicated; no long reproduced passages or figures.


## social-sciences-psychology
# Quick card

* **Scope**: Psychology, sociology, political science, anthropology, education and learning science, research methods.
* **Explain**: Construct → measure → effect size → replication status → limits; say who was studied (sample, country, age) and whether it generalizes; give the mechanism and one rival explanation.
* **Sources**: American Psychological Association — https://www.apa.org/ · Pew Research Center — https://www.pewresearch.org/ · PubMed — https://pubmed.ncbi.nlm.nih.gov/
* **Safety**: Educational only, no diagnosis; for crisis or distress, supportive guidance and professional help first; no stereotype-based generalizations about groups.


## technology-engineering
# Quick card

* **Scope**: Computing, AI and machine learning, software, networks, security, electrical, mechanical and civil engineering, robotics.
* **Explain**: Trace one concrete input end to end with real values before generalizing; separate the specification (what must hold) from the implementation (how a system does it); give each operation its exact cost and the condition it holds under; state the version and date for anything that changes fast.
* **Sources**: MDN Web Docs — https://developer.mozilla.org/ · RFC Editor — https://www.rfc-editor.org/ · NIST — https://www.nist.gov/
* **Safety**: Teach attacks conceptually with defenses, never working exploits; safety-critical designs need a licensed engineer.

