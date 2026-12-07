<p align="center">
<img src="img/edlin-banner-2026-12.jpg" width="100%" alt="Michael Edlin — Computer vision and AI agents for construction drawings. Multi-trade 3D takeoff over dark architectural linework with the OpenTakeoff mark."/>
</p>

<div align="center">

**Founder, [Kentucky AI](https://kentucky-ai.com) · Creator of [OpenTakeoff](https://github.com/Kentucky-ai/opentakeoff) · Head of Estimating & Preconstruction**

[OpenTakeoff](https://github.com/Kentucky-ai/opentakeoff) &nbsp;·&nbsp; [Download App](https://kentucky-ai.com/download/) &nbsp;·&nbsp; [Marketplace](https://app.kentucky-ai.com) &nbsp;·&nbsp; [Hugging Face](https://huggingface.co/Kentucky-ai) &nbsp;·&nbsp; [LinkedIn](https://www.linkedin.com/in/michael-edlin-695127412/) &nbsp;·&nbsp; michael@kentucky-ai.com

<p>
<a href="https://github.com/Kentucky-ai/opentakeoff/stargazers"><img src="https://img.shields.io/github/stars/Kentucky-ai/opentakeoff?style=flat-square&color=2b8a93&labelColor=181c20&label=OpenTakeoff%20stars" alt="OpenTakeoff stars"/></a>
<a href="https://github.com/Kentucky-ai/opentakeoff/releases/latest"><img src="https://img.shields.io/github/v/release/Kentucky-ai/opentakeoff?filter=v*&style=flat-square&color=2b8a93&labelColor=181c20&label=release" alt="Latest release"/></a>
<a href="https://www.npmjs.com/package/opentakeoff-mcp"><img src="https://img.shields.io/npm/dm/opentakeoff-mcp?style=flat-square&color=2b8a93&labelColor=181c20&label=mcp%20downloads" alt="npm downloads"/></a>
<a href="https://github.com/Kentucky-ai/opentakeoff/blob/main/LICENSE"><img src="https://img.shields.io/badge/license-AGPL--3.0-2b8a93?style=flat-square&labelColor=181c20" alt="AGPL-3.0 license"/></a>
</p>

</div>

13+ years in commercial construction — from installing floors to leading a commercial estimating department bidding across 13 states. Today I build drawing-intelligence models, agent tooling, and open-source desktop takeoff software, and put them to work on live bids.

---

<p align="center">
<a href="https://github.com/Kentucky-ai/opentakeoff">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="img/brand/opentakeoff-lockup-cyan.svg"/>
    <source media="(prefers-color-scheme: light)" srcset="img/brand/opentakeoff-lockup-black.svg"/>
    <img src="img/brand/opentakeoff-lockup-black.svg" width="300" alt="OpenTakeoff"/>
  </picture>
</a>
</p>

Free, open-source (**AGPL-3.0**) desktop construction takeoff, estimating, and bidding for **macOS, Windows, and Linux**. Runs locally on your machine — PDF takeoff, assemblies, alternates, bid board, addenda/RFIs, 3D inspection, and proposals in one workspace.

- **Human + agent on the same sheet:** Built-in AI Assistant and native MCP server ([`opentakeoff-mcp`](https://www.npmjs.com/package/opentakeoff-mcp)). Every number traces to measured geometry on the sheet, and agent finds land in pencil until kept.
- **Composable model marketplace:** Plugs into the **[Kentucky AI Marketplace](https://app.kentucky-ai.com)** to add pay-per-use drawing models, plan-set indexing, and trade extensions on demand.

<a href="https://github.com/Kentucky-ai/opentakeoff"><img src="img/app/electrical-assistant.webp" width="100%" alt="OpenTakeoff desktop app running the in-app Assistant on a public bid set (Mt. Orab Medical Office Building, E1.1), placing 241 electrical suggestions in pencil and citing withheld items."/></a>

<p align="center"><sub>OpenTakeoff desktop app · in-app Assistant taking off electrical on a public bid set (Mt. Orab Medical Office Building, E1.1). Suggestions wait in pencil until kept.</sub></p>

<table>
<tr>
<td width="50%"><img src="img/app/hvac-3d.webp" alt="3D view of an HVAC takeoff in OpenTakeoff: supply, return, and exhaust duct runs, diffusers, and equipment over H1.1."/></td>
<td width="50%"><img src="img/app/framing-3d.webp" alt="3D view of a framing takeoff in OpenTakeoff: metal stud walls stood up over A1.2."/></td>
</tr>
<tr>
<td><sub><b>3D HVAC.</b> Duct runs, air devices, and equipment stood up over the mechanical plan.</sub></td>
<td><sub><b>3D Framing.</b> Measured stud-wall runs extruded over the architectural sheet.</sub></td>
</tr>
<tr>
<td><img src="img/app/flooring-3d.webp" alt="3D view of a flooring takeoff in OpenTakeoff: finish areas color-coded by tag over A9.1."/></td>
<td><img src="img/app/proposal.webp" alt="OpenTakeoff proposal composer with internal draft preview, pre-send checks, and Assistant review notes."/></td>
</tr>
<tr>
<td><sub><b>3D Flooring.</b> Finish conditions by tag with base, transitions, and room boundaries.</sub></td>
<td><sub><b>Estimate &amp; Proposal.</b> Measured quantities flow into priced lines, pre-send checks, and proposals (placeholder prices).</sub></td>
</tr>
</table>

<p align="center">
<a href="https://kentucky-ai.com/download/"><b>Download desktop app →</b></a> &nbsp;·&nbsp; <a href="https://github.com/Kentucky-ai/opentakeoff"><b>Source on GitHub →</b></a> &nbsp;·&nbsp; <a href="https://app.kentucky-ai.com"><b>Kentucky AI Marketplace →</b></a>
</p>

---

## Drawing-intelligence models

Construction drawings break generic vision pipelines: dense vector linework, overlapping hatches, stroked CAD fonts, oversized sheets, and zero tolerance for hallucinated quantities. Rather than outputting rough masks or ungrounded guesses, our models combine native PDF geometry with visual context to produce measured, reviewable takeoff elements tied back to the set's own schedules and legends.

| Model | Scope | Output & verification |
|---|---|---|
| **Commercial HVAC** | Supply, return, exhaust & outside-air ducts, equipment, air devices | Strict system separation, size callout recovery (including zero-text stroked SHX CAD & scans), and explicit `UNLABELED` flags on unsized runs. Blind audit across 42 unseen commercial projects: **94.7% median F1 / 95.8% median precision**. |
| **Walls & Partitions** | Interior, exterior & existing wall runs, columns, building envelope | Typed from the sheet's wall-type legend; centreline or dual-face LF with per-run confidence and a review queue for ambiguous segments. |
| **Doors & Openings** | Swings, openings, frames, leaves & cased openings by subtype | Matched row-by-row to the door schedule and color-coded by hardware set. |
| **Windows & Storefront** | Punched windows, storefront runs & borrowed lites | Vector-aligned glazing lengths matched to the window schedule (mark, size, operation). |
| **Floors & Rooms** | Closed room polygons for finish area (SF) & perimeter (LF) | Vector-aligned room boundaries separated at doors and openings. **Median 95.9%** of estimators' hand takeoffs on 27 live commercial plans (no human edits). |
| **[Open Weights (HF)](https://huggingface.co/Kentucky-ai)** | Domain fine-tunes & earlier research releases | Division 9 estimating adapters (`div9-flooring-estimator-gemma4-31b`) and public floor/door model checkpoints. |

<table>
<tr>
<td width="50%"><img src="img/models/hvac-4system.jpg" alt="Commercial HVAC model blind-eval vector output showing separated supply, return, exhaust, and outside-air ducts, equipment, and recovered size callouts."/></td>
<td width="50%"><img src="img/models/walls.webp" alt="Walls and Partitions model inside OpenTakeoff on public Baker County EOC sheet A101, typing walls from the wall-type legend with confidence scores."/></td>
</tr>
<tr>
<td><sub><b>Commercial HVAC.</b> Blind-eval vector output: 4-system duct separation (SA / RA / EA / OA), equipment, and size callouts.</sub></td>
<td><sub><b>Walls &amp; Partitions.</b> Wall runs typed against the legend with centreline/face quantities and review flags (public sheet).</sub></td>
</tr>
<tr>
<td><img src="img/models/doors.webp" alt="Doors and Openings model inside OpenTakeoff on public Baker County EOC sheet A101, coloring swings by hardware set and matching each row to the door schedule."/></td>
<td><img src="img/models/windows.webp" alt="Windows and Storefront model inside OpenTakeoff on public Baker County EOC sheet A101, boxing window marks and matching the window schedule."/></td>
</tr>
<tr>
<td><sub><b>Doors &amp; Openings.</b> Every swing colored by hardware set and reconciled row-by-row against the door schedule.</sub></td>
<td><sub><b>Windows &amp; Storefront.</b> Glazing marks boxed on plan and tied directly to the window schedule.</sub></td>
</tr>
</table>

<details>
<summary>See zero-text SHX CAD HVAC blind-eval output (0 selectable PDF words)</summary>
<br/>
<p><img src="img/models/hvac-shx-ocr.jpg" width="100%" alt="Commercial HVAC model blind-eval vector output on a stroked SHX CAD mechanical sheet with zero embedded PDF text, recovering duct sizes, airflows, and equipment symbols."/></p>
<p align="center"><sub>Blind-eval vector output on a zero-text SHX CAD sheet: 96.3% F1, 96.1% sizes recovered, zero hallucinated callouts.</sub></p>
</details>

---

## Also building

- **[Kentucky AI Marketplace](https://app.kentucky-ai.com)** — composable, pay-per-use drawing models, plan-set indexing, and construction extensions built by Kentucky AI and partners.
- **[The Union / OpenTakeoff Academy](https://github.com/Kentucky-ai/opentakeoff-academy)** — real-plan evaluation and open certification arena for construction-takeoff agents ([union.kentucky-ai.com](https://union.kentucky-ai.com)).
- **[Benchmarks & Open Research](https://github.com/orgs/Kentucky-ai/discussions/507)** — multi-model agent takeoff evaluations on real drawings, plus open weights and adapters on [Hugging Face](https://huggingface.co/Kentucky-ai).

## Operating principle

Rent the frontier model; own everything underneath it — the plans, the geometry, the estimator's judgment, and the estimated-vs-installed scoreboard. Open source where it builds the field; proprietary where it's the edge.

## Stack

`PyTorch` · `Python` · `TypeScript / React` · `Rust` · `PostgreSQL` · `Docker` · `MCP` · `CAD & PDF geometry` · `Commercial preconstruction`

## Off the clock

Co-authored a research paper on AI takeoff with Alejandro Amador. Reading Cormac McCarthy and westerns. Futsal and motorcycles.

---

<div align="center">
<a href="https://kentucky-ai.com">kentucky-ai.com</a> &nbsp;·&nbsp; <a href="https://github.com/Kentucky-ai/opentakeoff">OpenTakeoff</a> &nbsp;·&nbsp; <a href="https://huggingface.co/Kentucky-ai">Hugging Face</a> &nbsp;·&nbsp; <a href="https://www.linkedin.com/in/michael-edlin-695127412/">LinkedIn</a> &nbsp;·&nbsp; <a href="mailto:michael@kentucky-ai.com">michael@kentucky-ai.com</a>
</div>
