---
description: A help center for a fictional meal-planning app, built to demonstrate a documentation tool.
---

# Plateful Help Center

{% hint style="info" %}
**Course project.** A complete help center for a fictional product, provided as GitBook-ready Markdown. No application code — the deliverable is the documentation itself and the way a documentation tool is used to structure it.
{% endhint %}

## What this project is

This is the **Plateful Help Center** — the kind of self-serve documentation site a software company publishes so customers can answer their own questions. **Plateful** is a fictional meal-planning app: you tell it your dietary preferences and household size, it builds a weekly plan, and it turns that plan into a grocery list.

The product is fictional on purpose. It lets the help center cover every documentation shape — getting started, how-to, troubleshooting, reference, FAQ — without being limited to whatever a real product happens to have.

## Why this shows off the tool

A documentation tool is not a word processor. The point of choosing GitBook, Notion, or ClickHelp is the features a flat document cannot offer. This project puts those to work because a help center genuinely needs them:

| Tool feature | Where it is used here |
| --- | --- |
| **Navigation tree** | `SUMMARY.md` defines the whole sidebar and grouping |
| **Hint / callout blocks** | Warnings and notes that stand out from body text |
| **Expandable sections** | Long answers collapse until the reader asks for them |
| **Tables** | Plan comparisons, role permissions, troubleshooting causes |
| **Reference pages** | A glossary and a feature tracker, each maintained in one place |
| **Git-backed source** | Every page is a Markdown file — diffable, reviewable in pull requests |

The last row is GitBook's distinctive strength over Notion: the documentation lives beside code and moves through the same review process.

## How it is organized

The help center is arranged by what the reader is doing, not by product feature:

* **Start Here** — the front door for a new user
* **Getting started, Meal plans, Grocery lists, Account & billing** — how-to and reference articles
* **Troubleshooting** — symptom-first, ordered by how often each cause occurs
* **FAQ** — quick answers in expandable form
* **Reference** — the Glossary and the Feature Tracker
* **About the project** — the Presentation & Demo Guide and the Project Report

## For the marker

Start with the [Project Report](project/project-report.md). It explains the tool choice, what the project demonstrates, and its honest limitations. The [Presentation & Demo Guide](project/presentation-demo-guide.md) is the five-minute walkthrough.

Every article states its audience and its last-reviewed date, because a help center nobody maintains is worse than none.
