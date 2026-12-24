---
type: UI Template
title: Page template
description: Research-paper UI: centered white sheet with the reference-topic sidebar in the left margin (a top strip on narrow screens), minified base CSS, HTML skeleton, CSS-only timeline flow diagram and diagram components, static inline-SVG chart components (comparison bars, graph-column tables, histograms, step charts), and an Optional CSS section at the end for lazy reads.
tags: [core, ui, html, css]
status: draft
stale_after: 2027-04-08T00:00:00Z
---

# Design intent

A calm paper-style page: serif body, tiny uppercase mono labels, centered title, hero timeline diagram, literal headings that name the content or state a checkable fact, amber highlights on one definition, rule, or exact cost per section, and a references list that says what each entry supports. Copy the base CSS verbatim, then fill the skeleton.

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

<figure><ol class="flow"><!-- 3 to 8 li items: <li><b>Label</b><span>Text</span></li> --></ol>
<figcaption>One-line description of what the figure shows</figcaption></figure>

<h2 id="s1">Heading that names the content or states a checkable fact</h2>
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

**Knowledge graph**: `.kg` styles are in the base CSS; markup per the [knowledge graph method](/core/knowledge-graph.md).

# Writing style

The full rules are in [writing rules](/core/writing-rules.md), read at every depth. The short version:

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