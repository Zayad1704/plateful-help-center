---
description: A five-minute script for presenting this help center, built around GitBook's features.
---

# Presentation & Demo Guide

{% hint style="success" %}
A script for presenting the GitBook build in about five minutes. It tells you what to open and what to say, built so the tool's features are what the audience remembers.
{% endhint %}

## The one sentence to open with

"This is a help center for a meal-planning app, authored as Markdown and published with GitBook — and the point isn't the writing, it's that a documentation *tool* gives you a navigable site, callouts, expandable answers, and a Git history a reviewer can approve, none of which a Word document offers."

That frames the demo around **features**, which is what is being marked.

## Five-minute run of show

| Time | Open | Say |
| --- | --- | --- |
| 0:00 | The published site / **README** | "A reader lands here. Clear front door, organized by what you're trying to do." |
| 0:40 | The **sidebar** | "This whole navigation tree is one file — `SUMMARY.md`. Change the file, the site's structure changes. Docs-as-code." |
| 1:20 | **Start Here** | "The getting-started path — ordinary documentation, done cleanly." |
| 2:00 | A **how-to** with a warning | "Here the tool shows through: a hint block. A warning looks like a warning, not like body text." |
| 2:40 | The **FAQ** | "Expandable answers — the reader opens only the one they need instead of scrolling past ten." |
| 3:20 | **Feature Tracker** | "The product's features and their state, each linked to the article documenting it. The gaps are visible." |
| 4:00 | **Search** (if published) | "Full-text search across every page — the reader's real entry point, not the sidebar." |
| 4:40 | The **Git repo / page history** | "And the part only a Git-backed tool gives you: every page is a file, every change is a diff, and edits go through review before they publish." |

## The three moments that land

If you only have two minutes, show these:

1. **`SUMMARY.md` next to the rendered sidebar.** One file drives the entire navigation. This is the clearest "documentation as code" demonstration in the project.
2. **A hint block and an expandable answer.** Small, but they visibly demonstrate block types a plain document has no equivalent for, and you can say *why* you'd use each.
3. **A diff in Git history.** If your docs live in a repo, showing a change as a reviewable diff is the single thing GitBook does that a database tool like Notion cannot.

## Feature-to-evidence map

If you're asked "where exactly does this use the tool's features?", this is your answer:

| Feature | Where to point |
| --- | --- |
| Navigation as code | `SUMMARY.md` and the rendered sidebar |
| Hint / callout blocks | Every article intro; warnings in Dietary preferences and Share with household |
| Expandable sections | FAQ, and the "..." toggles inside articles |
| Tables | Plans comparison, role permissions, troubleshooting causes |
| Reference pages | Glossary and Feature Tracker |
| Page metadata | The `description:` front matter on every page |
| Git-backed review | The repo history — diffs and pull requests |

## Questions you'll likely get

<details>

<summary>"Why GitBook and not Notion or ClickHelp?"</summary>

Honest answer: GitBook's advantage is that documentation lives beside code and moves through the same review process — diffs and pull requests. That is the right model when docs must stay in step with a codebase. Notion is stronger for *showing* structure quickly (databases with multiple views); ClickHelp is stronger for single-sourcing and formal review workflows. The [Project Report](project-report.md) covers this in full.

</details>

<details>

<summary>"Is any of this real?"</summary>

The product is fictional, on purpose. A made-up app lets the help center cover every documentation type at full depth without being limited to whatever a real product happens to have. The documentation techniques and the tool usage are entirely real.

</details>

<details>

<summary>"What would you improve?"</summary>

The same facts (plan limits, the four-step troubleshooting list) appear in more than one page. GitBook has reusable content, but this build keeps them inline — a place single-sourcing would help, which is the argument for ClickHelp. The Project Report lists this and other limitations.

</details>

## Two things not to do

* **Don't read the articles aloud.** The audience can read. Narrate the *structure* — why a page exists, who it's for.
* **Don't apologize for the product being fictional.** It's a deliberate choice that makes the documentation stronger, and framing it that way is a point in your favour.
