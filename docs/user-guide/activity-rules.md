---
sidebar_position: 5.6
---

# Activity Rules

The solidtime desktop app can **suggest time entries** based on rules you define. A rule matches your recorded activity, for example time spent in Figma, and the calendar then shows a suggested time entry that you can accept or dismiss.

Activity rules need **window activity tracking**, which you can turn on under **Settings › Tracking**.

<img class="theme-image-light" src="/img/activity-rules/activity-rules-suggestions-light.png" width="760" alt="The desktop calendar with a dashed suggested time entry for Website Redesign, the recorded Figma activity next to it and a tooltip listing the windows it is made of" />
<img class="theme-image-dark" src="/img/activity-rules/activity-rules-suggestions-dark.png" width="760" alt="The desktop calendar with a dashed suggested time entry for Website Redesign, the recorded Figma activity next to it and a tooltip listing the windows it is made of" />

## Creating a rule

Open **Settings** and click **Add Rule** under **Activity Rules**. You can also right-click recorded activity in the calendar and choose **Create rule for …** to start with that app already filled in.

<img class="theme-image-light" src="/img/activity-rules/activity-rules-editor-light.png" width="672" alt="The rule dialog with a description, a project, the app Figma as condition and a preview of the matched time" />
<img class="theme-image-dark" src="/img/activity-rules/activity-rules-editor-dark.png" width="672" alt="The rule dialog with a description, a project, the app Figma as condition and a preview of the matched time" />

Under **When activity matches** you define which activity the rule is about. You can match:

- the **active application**, e.g. _Figma_
- the **active site**, e.g. the URL contains _github.com_
- a **keyword in the window title**, e.g. _invoice_

Start typing to pick from apps and sites you've recently used. A rule can combine one of each, and all of them must match: _Google Chrome_ together with _github.com_ only matches GitHub in Chrome. Upper and lower case don't matter.

### Advanced conditions

Need more control? Under **Advanced conditions** you can choose how each condition matches: **contains**, **is** (the whole text), or **matches regex**. For example, `acme|globex` matches the window titles of two clients at once.

## The suggested time entry

Each rule also defines what its suggested time entries look like:

- **Description**, which can stay empty
- **Project** and, optionally, a **task**
- **Billable** or **Non Billable**

## Timing

Under **Timing** you can customize how activity is grouped into suggestions:

- **Minimum duration** (default 10 minutes): shorter blocks aren't suggested, so a quick look at an app doesn't turn into a time entry. Only the time the matching windows were actually in front counts.
- **Allowed gap** (default 5 minutes): switching to other windows for up to this long keeps one suggestion, so a quick reply in a chat app doesn't split up an hour of design work.

Idle time, when you were away from your computer, is never part of a suggestion.

## Suggestions in the calendar

Suggestions show up in the calendar as dashed time entries, right next to the activity they are based on. Hover one to see which apps and windows it is made of.

- Click **✓** to add it as a time entry.
- Click the suggestion itself to edit the description, project or times before adding it.
- Click **×** to dismiss it. Dismissed suggestions don't come back, even when you edit the rule.

You'll find the same actions when you right-click a suggestion.

Suggestions never overlap time you've already tracked. If the activity is still going on, the suggestion keeps growing up to the current time.

:::tip Suggestions are always up to date
Suggestions are calculated from your activity whenever the calendar shows them, not stored. When you change a rule, its suggestions for past days change too.
:::

## Several rules

If more than one rule matches the same activity, the rule higher up in the list wins. Use the arrows next to a rule to change the order. It works best from specific to general, e.g. _github.com/acme_ above _github.com_.

To pause a rule, turn off **Active**. You can edit or delete a rule from its **⋮** menu. Deleting a rule removes its suggestions, but time entries you've already added stay.

## Your activity data

**All activity data stays on your device.** Your rules and recorded activity are never uploaded. Only the time entries you accept are synced to your solidtime instance.

The desktop app keeps recorded activity for one year by default. Suggestions can only be made for activity that is still stored. You can change this under **Settings › Data Management › Keep activity for**.
