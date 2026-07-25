---
description: 'Audience: All users · Type: Troubleshooting · Last reviewed: 2026-02-09 · Status: NEEDS UPDATE'
---

# My meal plan won't generate

{% hint style="info" %}
**Build my week** fails, or returns fewer dinners than you asked for. Almost always this is too many filters stacked at once, not a fault.
{% endhint %}

{% hint style="warning" %}
This article is flagged **Needs update** — the retry guidance below predates the current app version and one screenshot is stale. It is accurate enough to follow; it is queued for a refresh. In the source workspace it sits in the "Needs review" maintenance view for exactly this reason.
{% endhint %}

## The usual cause: the recipe pool is too narrow

Every diet, allergy, and dislike removes recipes from what Plateful can choose. Stack enough and there are not enough left to fill a week, so generation fails or comes back short.

**Fix, in order:**

1. Open **Settings → Food preferences**.
2. Look at **Allergies & exclusions**. Each one is an absolute filter. Are they all genuine, or has a mild dislike ended up here?
3. Move anything that is a preference rather than an allergy into **Dislikes**, which is soft.
4. Rebuild the week.

## Fewer dinners than requested

If you asked for seven and got four, Plateful ran out of recipes that satisfy your filters without repeating. Either loosen a filter, or accept the shorter week and add a repeat by locking a favourite into the empty slot.

## Generation spins and never finishes

Usually the connection, not the plan.

| Check | Fix |
| --- | --- |
| Are you online? | Reconnect and retry |
| Does anything else load? | If nothing loads, it is your connection |
| Is it stuck past a minute? | Close and reopen the app, then retry |

<details>

<summary>It fails even with no allergies or dislikes set</summary>

With all filters cleared, an empty pool is not the cause. Sign out and back in to refresh your session, then retry. If it still fails, note the date and time and contact support@plateful.example — a generation failure with no filters is a genuine fault worth reporting, not a configuration issue you can fix from settings.

</details>

## Related

* [Set your dietary preferences and allergies](../meal-plans/dietary-preferences.md) — how filters narrow the pool
* [Set up Plateful and build your first meal plan](../getting-started/set-up-plateful.md) — the normal generation flow
