---
sidebar_position: 1
---

# Rule-based suggestions

The solidtime desktop app can **suggest time entries** based on rules you define. A rule matches your recorded activity, for example time spent in Figma, and the calendar and the time view then show a suggested time entry that you can accept or dismiss.

Activity rules need **window activity tracking**, which you can turn on under **Settings › Tracking**.

<img class="theme-image-light" src="/img/activity-rules/activity-rules-suggestions-light.png" width="896" alt="The desktop calendar with a dashed suggested time entry for Website Redesign, the recorded Figma activity next to it and a tooltip listing the windows it is made of" />
<img class="theme-image-dark" src="/img/activity-rules/activity-rules-suggestions-dark.png" width="896" alt="The desktop calendar with a dashed suggested time entry for Website Redesign, the recorded Figma activity next to it and a tooltip listing the windows it is made of" />

## Creating a rule

Open **Settings** and click **Add Rule** under **Activity Rules**.

<img class="theme-image-light" src="/img/activity-rules/activity-rules-editor-light.png" width="672" alt="The rule dialog with a description, a project, the app Figma as condition and a preview of the matched time" />
<img class="theme-image-dark" src="/img/activity-rules/activity-rules-editor-dark.png" width="672" alt="The rule dialog with a description, a project, the app Figma as condition and a preview of the matched time" />

Under **When activity matches** you define which activity the rule is about. You can match:

- the **active application**, e.g. _Figma_
- the **active site**, e.g. the URL contains _github.com_
- a **keyword in the window title**, e.g. _invoice_

Start typing to pick from apps and sites you've recently used. A rule can combine one of each, and all of them must match: _Google Chrome_ together with _github.com_ only matches GitHub in Chrome. Upper and lower case don't matter.

You can also right-click recorded activity in the calendar and choose **Create rule for …** to start with that app or site already filled in.

<img class="theme-image-light" src="/img/activity-rules/activity-rules-create-from-activity-light.png" width="896" alt="The context menu on recorded Figma activity in the calendar with Create rule for Figma, github.com and Slack" />
<img class="theme-image-dark" src="/img/activity-rules/activity-rules-create-from-activity-dark.png" width="896" alt="The context menu on recorded Figma activity in the calendar with Create rule for Figma, github.com and Slack" />

### Advanced conditions

Need more control? Under **Advanced conditions** you can choose how each condition matches: **contains** or **is** (the whole text).

## The suggested time entry

Each rule also defines what its suggested time entries look like:

- **Description**, which can stay empty
- **Project** and, optionally, a **task**
- **Billable** or **Non Billable**

## Suggestions in the calendar

Suggestions show up in the calendar as dashed time entries, right next to the activity they are based on. Hover one to see which apps and windows it is made of. Hovering also shows its **✓** and **×** buttons:

- Click **✓** to add it as a time entry.
- Click **×** to dismiss it. Dismissed suggestions don't come back, even when you edit the rule.
- Click the suggestion itself to edit the description, project or times before adding it.

You'll find the same actions when you right-click a suggestion.

<img class="theme-image-light" src="/img/activity-rules/activity-rules-suggestion-actions-light.png" width="896" alt="The context menu on a suggested time entry in the calendar with Add Time Entry, Edit and Add and Dismiss" />
<img class="theme-image-dark" src="/img/activity-rules/activity-rules-suggestion-actions-dark.png" width="896" alt="The context menu on a suggested time entry in the calendar with Add Time Entry, Edit and Add and Dismiss" />

Suggestions never overlap time you've already tracked. If the activity is still going on, the suggestion keeps growing up to the current time.

:::tip Suggestions are always up to date
Suggestions are calculated from your activity whenever the calendar shows them, not stored. When you change a rule, its suggestions for past days change too.
:::

## Suggestions in the time view

In the time view, each day with suggestions shows a **suggested entries** row under its date, with how many there are and their total time.

<img class="theme-image-light" src="/img/activity-rules/activity-rules-time-view-light.png" width="896" alt="The time view with a row saying 2 suggested entries, 2:35 under Wednesday, above the day's tracked time entry" />
<img class="theme-image-dark" src="/img/activity-rules/activity-rules-time-view-dark.png" width="896" alt="The time view with a row saying 2 suggested entries, 2:35 under Wednesday, above the day's tracked time entry" />

Click the row to review that day's suggestions. They are listed next to the day in the calendar, together with the activity they are based on. Click a suggestion in the list or in the calendar to select it:

- Edit its description, project, tags or billable status right in the list.
- Click **Add** to add it as a time entry with your changes, or **Dismiss** to dismiss it.
- Click **Add all** to add all of the day's suggestions at once.

<img class="theme-image-light" src="/img/activity-rules/activity-rules-time-view-review-light.png" width="896" alt="The suggestions of a day: a list with the selected suggestion Homepage design for Website Redesign and its Dismiss and Add buttons, next to the day in the calendar with the suggestion and its Figma activity" />
<img class="theme-image-dark" src="/img/activity-rules/activity-rules-time-view-review-dark.png" width="896" alt="The suggestions of a day: a list with the selected suggestion Homepage design for Website Redesign and its Dismiss and Add buttons, next to the day in the calendar with the suggestion and its Figma activity" />

The time view shows suggestions for the last 7 days. For older days, use the calendar.

## Several rules

If more than one rule matches the same activity, the rule higher up in the list wins. Use the arrows next to a rule to change the order. It works best from specific to general, e.g. _github.com/acme_ above _github.com_.

To pause a rule, turn off **Active**. You can edit or delete a rule from its **⋮** menu. Deleting a rule removes its suggestions, but time entries you've already added stay.

## Timing

Under **Timing** you can customize how activity is grouped into suggestions:

- **Minimum duration** (default 10 minutes): shorter blocks aren't suggested, so a quick look at an app doesn't turn into a time entry. Only the time the matching windows were actually in front counts.
- **Allowed gap** (default 5 minutes): switching to other windows for up to this long keeps one suggestion, so a quick reply in a chat app doesn't split up an hour of design work.

Idle time, when you were away from your computer, is never part of a suggestion.

## Your activity data

**All activity data stays on your device.** Your rules and recorded activity are never uploaded. Only the time entries you accept are synced to your solidtime instance.

The desktop app keeps recorded activity for one year by default. Suggestions can only be made for activity that is still stored. You can change this under **Settings › Data Management › Keep activity for**.
