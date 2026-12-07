<p align="center">
<img src="img/edlin-banner-2026-12.jpg" width="100%" alt="Michael Edlin — Computer vision and AI agents for construction drawings. Multi-trade 3D takeoff over dark architectural linework with the OpenTakeoff mark."/>
</p>

<div align="center">

**Founder, [Kentucky AI](https://kentucky-ai.com) · Creator of [OpenTakeoff](https://github.com/Kentucky-ai/opentakeoff) · Head of Estimating & Preconstruction**

[OpenTakeoff](https://github.com/Kentucky-ai/opentakeoff) &nbsp;·&nbsp; [Download](https://kentucky-ai.com/download/) &nbsp;·&nbsp; [Marketplace](https://app.kentucky-ai.com) &nbsp;·&nbsp; [Hugging Face](https://huggingface.co/Kentucky-ai) &nbsp;·&nbsp; [LinkedIn](https://www.linkedin.com/in/michael-edlin-695127412/) &nbsp;·&nbsp; michael@kentucky-ai.com

<p>
<a href="https://github.com/Kentucky-ai/opentakeoff/stargazers"><img src="https://img.shields.io/github/stars/Kentucky-ai/opentakeoff?style=flat-square&color=2b8a93&labelColor=181c20&label=OpenTakeoff%20stars" alt="OpenTakeoff stars"/></a>
<a href="https://github.com/Kentucky-ai/opentakeoff/releases/latest"><img src="https://img.shields.io/github/v/release/Kentucky-ai/opentakeoff?filter=v*&style=flat-square&color=2b8a93&labelColor=181c20&label=release" alt="Latest release"/></a>
<a href="https://www.npmjs.com/package/opentakeoff-mcp"><img src="https://img.shields.io/npm/dm/opentakeoff-mcp?style=flat-square&color=2b8a93&labelColor=181c20&label=mcp%20downloads" alt="npm downloads"/></a>
<a href="https://github.com/Kentucky-ai/opentakeoff/blob/main/LICENSE"><img src="https://img.shields.io/badge/license-AGPL--3.0-2b8a93?style=flat-square&labelColor=181c20" alt="AGPL-3.0 license"/></a>
</p>

</div>

13+ years in commercial construction — from installing floors to leading preconstruction across 13 states. Now building the drawing-intelligence models, agent tools, and open-source desktop takeoff software my own team runs on live bids.

---

<p align="center">
<a href="https://github.com/Kentucky-ai/opentakeoff">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="img/brand/opentakeoff-lockup-cyan.svg"/>
    <source media="(prefers-color-scheme: light)" srcset="img/brand/opentakeoff-lockup-black.svg"/>
    <img src="img/brand/opentakeoff-lockup-black.svg" width="280" alt="OpenTakeoff"/>
  </picture>
</a>
</p>

Free, open-source (**AGPL-3.0**) desktop construction takeoff, estimating, and bidding for **macOS, Windows, and Linux**. Built for estimators and AI agents on the same geometry over MCP ([`opentakeoff-mcp`](https://www.npmjs.com/package/opentakeoff-mcp)), and wired into the **[Kentucky AI Marketplace](https://app.kentucky-ai.com)** for pay-per-use drawing models.

<a href="https://github.com/Kentucky-ai/opentakeoff"><img src="img/app/opentakeoff-demo.gif" width="100%" alt="OpenTakeoff desktop app demo on the public Elmwood Community Center bid set: 2D commercial floor and wall takeoff orbiting into 3D, followed by 2D and 3D commercial electrical conduit and lighting."/></a>

<p align="center"><sub>OpenTakeoff desktop app · live 2D → 3D architectural and electrical takeoff (public Elmwood Community Center set)</sub></p>

<p align="center">
<a href="https://kentucky-ai.com/download/"><b>Download desktop app →</b></a> &nbsp;·&nbsp; <a href="https://github.com/Kentucky-ai/opentakeoff"><b>Source on GitHub →</b></a> &nbsp;·&nbsp; <a href="https://app.kentucky-ai.com"><b>Kentucky AI Marketplace →</b></a>
</p>

---

### Drawing-intelligence models

Plans break generic vision pipelines. Our models combine native PDF geometry with visual context to output measured, schedule-matched takeoff elements — flagging uncertain calls for estimator review instead of guessing.

<table>
<tr>
<td width="50%"><img src="img/models/hvac-4system.jpg" alt="Commercial HVAC model blind-eval vector output showing separated supply, return, exhaust, and outside-air ducts, equipment, and size callouts."/></td>
<td width="50%"><img src="img/models/walls.webp" alt="Walls and Partitions model inside OpenTakeoff on public Baker County EOC sheet A101, typing walls from the wall-type legend with confidence scores."/></td>
</tr>
<tr>
<td><sub><b>Commercial HVAC.</b> 4-system duct separation (SA / RA / EA / OA), equipment, and size recovery — including zero-text SHX CAD &amp; scans. Blind audit across 42 unseen commercial projects: <b>94.7% median F1 / 95.8% median precision</b>.</sub></td>
<td><sub><b>Walls &amp; Partitions.</b> Interior, exterior, and existing wall runs typed against the sheet's legend, with centreline or dual-face LF, confidence scores, and review flags (public sheet).</sub></td>
</tr>
</table>

Also shipping on the **[Kentucky AI Marketplace](https://app.kentucky-ai.com)**: **Doors & Openings** (matched row-by-row to door schedules), **Windows & Storefront**, and **Floors & Rooms** (median 95.9% of hand takeoffs on 27 live commercial plans, unedited) — plus open estimating weights and earlier releases on **[Hugging Face](https://huggingface.co/Kentucky-ai)**.

---

- **Also building:** [The Union / OpenTakeoff Academy](https://github.com/Kentucky-ai/opentakeoff-academy) (real-plan agent benchmarks) · [Multi-model takeoff evaluations](https://github.com/orgs/Kentucky-ai/discussions/507) · Research paper on AI takeoff with Alejandro Amador.
- **Operating principle:** Rent the frontier model; own everything underneath it — the plans, the geometry, the estimator's judgment, and the estimated-vs-installed scoreboard.
- **Stack:** `PyTorch` · `Python` · `TypeScript / React` · `Rust` · `PostgreSQL` · `MCP` · `CAD & PDF geometry`
- **Off the clock:** Cormac McCarthy & westerns · futsal · motorcycles.
