---
description: The academic component — tool choice, what this demonstrates, and honest limitations.
---

# Project Report

{% hint style="info" %}
The academic component. The rest of this space is the artefact; this page explains the choices behind it and assesses the tool honestly.
{% endhint %}

## 1. Objective

Build a documentation project using an AI-enabled documentation tool, use the tool's own features — not just its text editor — with worked examples throughout, and deliver it in a form ready to present.

**Delivered:** the **Plateful Help Center**, a complete help center for a fictional meal-planning app. It comprises eight full articles, a getting-started page, an FAQ, a glossary of fourteen terms, a feature tracker of fourteen features, a presentation guide, and this report — organized by a navigation tree and using callouts, expandable sections, and tables throughout.

## 2. Why a fictional product

**Plateful** does not exist. A fictional subject was chosen deliberately: documenting a real product would limit the set to whatever that product happens to have, whereas an invented one can be shaped to exercise every documentation type at full depth — tutorial, how-to, reference, troubleshooting, and FAQ — while staying internally consistent. Every feature named in the Feature Tracker has an article; every term in the Glossary is used in one; the troubleshooting steps match the behaviour the how-tos describe.

## 3. Tool evaluation

Three tools were considered, drawn from the assignment's list. Capabilities were checked against vendor material in July 2026.

| Criterion | GitBook | Notion | ClickHelp |
| --- | --- | --- | --- |
| **AI assistance** | AI agent plus an assistant trained on your content; MCP support | Notion AI drafts, summarizes, answers across the workspace; MCP integration | AI suite aimed at docs: reader Q&A and author assist |
| **Structure** | Book / space / page hierarchy purpose-built for docs, defined in `SUMMARY.md` | Databases with multiple views — strongest for *showing* structure | Topic-based authoring, the traditional help-authoring model |
| **Single-sourcing** | Reusable content blocks, OpenAPI reference | Synced blocks only — no variables or conditional content | Full snippets, variables, conditional content — strongest |
| **Versioning / review** | Bi-directional Git sync, change requests — strongest | Page history, no review gate | Per-topic history and review workflows |
| **Output** | Hosted site, Git-synced Markdown | Web only | Web, PDF, DOCX, CHM |
| **Cost / access** | Free tier; paid scales per site and user | Free tier, already available | Professional pricing, free trial |

### Decision

This build is delivered in **GitBook Markdown**. GitBook's distinctive strength is that documentation is plain Markdown under Git: every page is a file, every change is a reviewable diff, and edits move through pull requests the same way code does. For documentation that must stay in step with a codebase, that is the decisive feature — the docs and the code they describe live and change together.

The honest picture is that no single tool wins on every axis. **Notion** is stronger for *demonstrating* structure quickly, because one database can be shown as a grid, a board, and a filtered view without duplicating content — very effective in a live demo. **ClickHelp** is the strongest for a large, maintained help center, because single-sourcing and a formal review workflow are exactly what such a set needs. GitBook was chosen here for the docs-as-code model and because Markdown is portable — this same content imports into other tools with little friction.

> This help center was in fact authored in two tools — Notion (using its databases and multiple views) and GitBook (this Markdown build) — specifically to compare them. That comparison is the most useful thing the project produced, and it is summarized in the table above.

## 4. What the project demonstrates

The assignment asked for the tool's *functions* to be used, with examples. Each is exercised deliberately:

| Feature | Demonstrated by | Example in the project |
| --- | --- | --- |
| Navigation as code | `SUMMARY.md` | The entire sidebar and its grouping |
| Hint / callout blocks | Every article | Warnings on allergy labels and shared lists; info intros |
| Expandable sections | FAQ and articles | Collapsible answers that hide detail until asked |
| Tables | Comparisons and reference | Plan tiers, role permissions, troubleshooting causes |
| Reference pages | Glossary, Feature Tracker | Terms and features maintained in one place each |
| Page metadata | Front matter | `description:` and audience/date on every page |
| Git-backed review | The repository | Diffs and pull requests as the review gate |

The **plan-wont-generate** article is deliberately flagged *Needs update* with an old review date, and the Feature Tracker deliberately lists a shipped feature ("Recipe nutrition labels") as *not yet documented*. Both model how a real documentation set surfaces its own stale and missing pages rather than pretending to be complete.

## 5. Information architecture

The help center is organized by what the reader is doing, following the same reasoning as the Diátaxis framework:

| Reader's situation | Where they go |
| --- | --- |
| Brand new | Start Here |
| Trying to do one thing | A how-to article |
| Looking up an exact detail | Reference articles and the Glossary |
| Something is broken | Troubleshooting, ordered by how often each cause occurs |
| A quick yes/no question | FAQ |

Every article records its audience and its last-reviewed date, because a help center nobody maintains is worse than none.

## 6. Limitations

Honest accounting of what this deliverable does not do.

1. **Single-sourcing is not used.** A few facts — the plan-comparison limits, the four-step "missing ingredient" list — appear in more than one place. GitBook supports reusable content; this build keeps them inline for simplicity, so one will eventually drift. ClickHelp's snippets would remove the duplication entirely.
2. **No conditional content.** Version- or audience-specific variants would need duplicate pages rather than one conditional page.
3. **The board became tables.** The Feature Tracker is a kanban in the Notion build; Markdown has no board, so it is rendered as tables per status. Some at-a-glance clarity is lost — a fair illustration of the trade-off between a database tool and a Git-based one.
4. **The audience is reasoned, not researched.** The personas behind the article choices are plausible, not drawn from real support tickets — which is the signal a real documentation team would prioritize.

## 7. What a real version would add

In order of value: real support-ticket data to drive which articles exist and how troubleshooting is ordered; reusable content blocks (or a move to ClickHelp) to remove the duplication in section 6; and analytics on failed searches, since a search that returns nothing is a reader telling you exactly what you failed to write.

## 8. Conclusion

No single tool was best on every axis, and the report says so plainly: Notion demonstrates structure fastest, ClickHelp maintains a large set best, and GitBook keeps documentation in step with code best. This build was delivered in GitBook because the docs-as-code model — Markdown, diffs, pull requests — is the one most defensible for documentation that has to track a changing product, and because Markdown is portable enough to move elsewhere later.

The broader lesson from building it in two tools: with AI assistance, producing the articles was the quick part. The work that mattered was structural — deciding what a reader is doing, which pages serve which audience, and what belongs in a reference table versus a how-to. Those are judgements the tool cannot make for you, and they are what separate a help center from a pile of documents.

## 9. References

1. Procida, D. *Diátaxis: A systematic framework for technical documentation.* diataxis.fr
2. GitBook. *Platform overview and documentation.* gitbook.com
3. Notion. *Documentation guides.* notion.com/help/guides/category/documentation
4. ClickHelp. *Features and pricing.* clickhelp.com
5. Google. *Developer Documentation Style Guide* — basis for the voice and formatting conventions used across the articles.

*Vendor capabilities were checked in July 2026 and change over time; verify before reuse.*
