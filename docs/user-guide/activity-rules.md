---
sidebar_position: 5.6
---

# Activity Rules

Activity rules turn the activity recorded by the [solidtime desktop app](https://github.com/solidtime-io/solidtime-desktop) into suggested time entries. A rule says which activity belongs to which work, for example _time in Figma is design work for the Website Relaunch project_, and the calendar then suggests time entries for it that you add with one click.

Activity rules are a feature of the **desktop app** and need **window activity tracking**, which you can turn on under **Settings › Tracking**. Rules and recorded activity stay on your device: only the time entries you add are sent to solidtime.

<img class="theme-image-light" src="/img/activity-rules/activity-rules-suggestions-light.png" width="760" alt="The desktop calendar with a dashed suggested time entry for Website Redesign, the recorded Figma activity next to it and a tooltip listing the windows it is made of" />
<img class="theme-image-dark" src="/img/activity-rules/activity-rules-suggestions-dark.png" width="760" alt="The desktop calendar with a dashed suggested time entry for Website Redesign, the recorded Figma activity next to it and a tooltip listing the windows it is made of" />

## Creating a rule

Open **Settings** in the desktop app and click **Add Rule** under **Activity Rules**. You can also right-click recorded activity in the calendar and choose **Create rule for …** to start a rule with that app already filled in.

<img class="theme-image-light" src="/img/activity-rules/activity-rules-editor-light.png" width="672" alt="The rule dialog with a description, a project, the app Figma as condition and a preview of the matched time" />
<img class="theme-image-dark" src="/img/activity-rules/activity-rules-editor-dark.png" width="672" alt="The rule dialog with a description, a project, the app Figma as condition and a preview of the matched time" />

The first part of the dialog sets what the suggested time entry looks like:

- **Description**: the description of the time entry. It can stay empty.
- **Project** and **task**: the project and, optionally, the task of the time entry.
- **Billable** or **Non Billable**.

Under **When activity matches** you say which activity the rule is about. Start typing and pick from the apps and sites you've recently used, or add what you typed as a site or window title keyword:

| Condition   | Matches activity where…                                   |
| ----------- | --------------------------------------------------------- |
| **App**     | the application is exactly this one, e.g. _Figma_.        |
| **Site**    | the browser's URL contains the text, e.g. _github.com_.   |
| **Keyword** | the window title contains the text, e.g. _Invoice_.       |

A rule can have up to one app, one site and one keyword, and all of them must match. For example, the app _Google Chrome_ together with the site _github.com_ only matches GitHub in Chrome, not GitHub in another browser. Matching ignores upper and lower case.

Below the conditions, a preview shows how much of your activity over the last 7 days the rule would have matched and how many suggestions that gives, so you can check a rule before saving it.

### Advanced conditions

Under **Advanced conditions** you can set each condition separately and choose how it matches: **contains**, **is** (the whole text), or **matches regex** for a regular expression. Use it when a simple keyword matches too much or too little, for example to match the window titles of several clients with `acme|globex`.

### Timing

Under **Timing** you decide how activity is grouped into suggestions:

- **Minimum duration**: blocks with less matching activity than this aren't suggested, so a quick look at an app doesn't turn into a time entry. Only the time the matching windows were actually in front counts. The default is 10 minutes.
- **Allowed gap**: switching to other windows for up to this long keeps one suggestion instead of splitting it, so a quick reply in a chat app doesn't break up an hour of design work. The default is 5 minutes.

Idle time, when you were away from your computer, is never part of a suggestion.

## Suggestions in the calendar

The calendar of the desktop app shows suggestions as dashed time entries next to the activity they are based on. Hover a suggestion to see the apps and windows it is made of.

- Click **✓** on a suggestion to add it as a time entry as it is.
- Click the suggestion itself to open the time entry dialog with everything filled in, so you can change the description, project, or times before adding it.
- Click **×** to dismiss it. A dismissed suggestion doesn't come back, even when you edit the rule.

The same actions are in the context menu when you right-click a suggestion: **Add Time Entry**, **Edit and Add**, and **Dismiss**.

Suggestions never overlap your time entries: time you've already tracked is left out. A suggestion for activity that is still going on grows as you keep working, and is added up to the current time.

:::tip Suggestions are always up to date
Suggestions are worked out from your recorded activity whenever the calendar shows them, not stored. When you change a rule, its suggestions for past days change with it.
:::

## Several rules

When more than one rule matches the same activity, the rule higher up in the list wins, and the activity only counts for that rule. Use the arrows next to a rule to move it up or down. A good order is from specific to general, for example a rule for _github.com/acme_ above a rule for all of _github.com_.

To pause a rule without deleting it, turn off **Active**. Edit and delete a rule from its **⋮** menu. Deleting a rule removes its suggestions, but time entries you've already added from it stay.

## Stored activity

The desktop app keeps your recorded activity for one year by default, and suggestions can only be made for activity that is still stored. You can change this under **Settings › Data Management › Keep activity for**.
