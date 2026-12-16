---
title: Frontend
description: Build pages that load and change data, place actions, show lists and route safely.
order: 6
section: Skills
---

# Frontend

`frontend` covers the browser side of your app: loading and changing data, forms and dialogs, lists and tables, pages and routes, and showing secrets safely. It works with any single-page app framework.

Use it to get pages that keep showing the old data while new data loads, buttons and forms that behave the same way everywhere, lists whose search and filters survive a page reload, and secrets that stay out of screenshots.

## When your agent uses it

Your agent loads `frontend` by itself when it builds a page that loads or changes data, or adds a form, dialog, button, list, table, route or secret display.

To ask for it directly, name it in your prompt:

```text
/frontend add a search filter to the projects list
```

## What's inside

| Part | Use it for |
| --- | --- |
| [ui-data](#ui-data) | Loading data, running actions and handling errors |
| [ui-forms](#ui-forms) | Buttons, forms, dialogs and confirmations |
| [ui-lists](#ui-lists) | Tables, search, sorting, filters and pagination |
| [ui-routing](#ui-routing) | Pages, URLs, layouts, tabs and redirects |
| [ui-secrets](#ui-secrets) | API keys, codes and other sensitive values |

### ui-data

Loads data through one shared loader and runs every create, update, delete and named action through one helper, so pending states, errors and refreshes work the same way everywhere.

**Ask for**

```text
Load a project's activity on its page from the API
```

```text
After saving a project, refresh its list and detail views
```

**What you get**

When you open a different project, the previous project stays visible and dimmed while the new one loads, instead of a blank page. If the request fails, the old data stays on screen with a notice and Retry beside it. Network and server errors are retried twice on their own; a refusal such as 403 is not. Double-clicking a button sends one request, and a save shows a toast such as "Project created."

### ui-forms

Places and styles buttons, and builds forms, dialogs and confirmations with the same layout and wording everywhere.

**Ask for**

```text
Add a confirmation dialog for deleting a project
```

```text
Build a Create project form for the projects page
```

**What you get**

Buttons sit at the bottom right of what they act on, with the primary action rightmost and only one solid button per group. Labels name the action, such as "Create project". Deleting a project opens a confirmation dialog rather than a page; its title names the project, it explains what happens, and if the delete fails it stays open with the error. A settings Save button is disabled until something changes and says "No changes made" or "Fill in required fields".

### ui-lists

Keeps a table's page, search, sort and filters in the URL, and draws it with one shared table component.

**Ask for**

```text
Add search, sorting and pagination to the projects table
```

```text
Make the workspace switcher load more workspaces as you scroll
```

**What you get**

Changing search or a filter goes back to page 1, and search waits 300 ms after you stop typing. A copied link reopens the same list view. The footer reads "Showing 21–40 of 57" on the left with page links on the right, only when there is more than one page. An empty list explains what to do; a search with no matches offers to clear the filters.

### ui-routing

Adds pages through one route list, builds links with typed helpers and keeps the signed-in layout mounted between pages.

**Ask for**

```text
Add a project settings page
```

```text
Add an activity tab to the project page
```

**What you get**

Every page is registered in one file and linked with a helper such as `routes.project.show(workspace, project)`. The sidebar and layout keep their state as you move around. An invalid ID in the URL such as `/project/not-an-id` shows "not found" without making a request. On each page change the browser title updates and keyboard focus moves to the page's main heading, so screen-reader users hear where they are.

### ui-secrets

Shows API keys, recovery codes and other secrets only when asked, and gives every Copy button the same behaviour.

**Ask for**

```text
Show a new API key once in a dialog
```

```text
Add a reveal toggle to the email address on the billing page
```

**What you get**

A new API key is not in the page's HTML until you select Reveal. A masked field holds bullets and still lets you copy the value. Closing the dialog early asks for confirmation, and when you finish the key is gone from the page, the cache and the URL. Sensitive values such as your email are drawn blurred with an eye toggle to reveal them. Copying shows "Copied" for 3 seconds and announces it once; a clipboard failure leaves instructions under the button.

## Related

- [Backend](backend.md) for the endpoints and lists these pages call.
- [Design](design.md) for how components look, move and read.
- [Testing](testing.md) for component, page and browser tests.
- [Security](security.md) for sessions, headers and browser storage.
- The full rules your agent follows: [`skills/frontend`](../../skills/frontend/SKILL.md).
