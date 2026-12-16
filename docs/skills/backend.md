---
title: Backend
description: Build endpoints, lists, database changes and audit events that stay safe and consistent.
order: 1
section: Skills
---

# Backend

`backend` covers the server side of your app: the API, paginated lists, the database, and recording what happened. It works with any language or framework.

Use it to get endpoints that all behave the same way, queries that can't leak another customer's data, and migrations that don't take production down.

## When your agent uses it

Your agent loads `backend` by itself when it adds or changes an endpoint, list, query, migration, transaction or event. You don't need to mention it.

To ask for it directly, name it in your prompt:

```text
/backend add an endpoint to archive a project
```

## What's inside

| Part | Use it for |
| --- | --- |
| [api](#api) | Endpoints, validation and error responses |
| [api-lists](#api-lists) | Pagination, search, filters and sorting |
| [database](#database) | Tables, queries, transactions, migrations and test data |
| [domain-events](#domain-events) | Audit logs, and emails or webhooks that follow a change |

### api

Gives every endpoint the same request checks, status codes and error shape, so your frontend can handle any failure with one piece of code.

**Ask for**

```text
Add an endpoint to rename a project
```

```text
Our API returns errors in three different shapes. Make them consistent.
```

**What you get**

Someone submits the form with two mistakes, and the response lists both at once:

```json
{
  "error": {
    "code": "validation_failed",
    "message": "Check the highlighted fields.",
    "fields": [
      { "field": "name", "code": "required", "message": "Name is required." },
      { "field": "description", "code": "required", "message": "Description is required." }
    ]
  }
}
```

A project that doesn't exist and a project that belongs to another customer give the same "Not found", so nobody can probe for other people's records.

### api-lists

Adds lists that page, search and sort on the server, and stay fast as the data grows.

**Ask for**

```text
Add search and sorting to the projects list endpoint
```

```text
The activity log is slow with a million rows. Fix the pagination.
```

**What you get**

`GET …/projects?q=website&sort=-updated&page=2` returns the rows with everything a pager needs:

```json
{
  "data": [{ "id": "prj_j292s2S2j7Qx4B", "name": "Website" }],
  "pages": { "current": 2, "total": 7, "perPage": 20, "items": 131 }
}
```

Long logs get "older" and "newer" pages instead of numbered ones, because counting millions of rows is the slow part.

### database

Covers everything that touches stored data: creating tables, writing queries, changing a live schema, and generating realistic test data.

**Ask for**

```text
Add a comments table for projects
```

```text
Rename the users.name column to full_name without downtime
```

```text
Two people can both take the last seat. Fix the race.
```

**What you get**

For the column rename, the change is split across releases so that old and new code both work at every point:

1. Add `full_name`, and write to both columns.
2. Copy the existing values across.
3. Read from `full_name`.
4. Stop writing to `name`, and drop it in a later release.

A new table comes with its migration, indexes, factory, seed data and tests, not just the `CREATE TABLE`.

### domain-events

Records who did what and when, and sends the emails or webhooks that follow without losing or duplicating them.

**Ask for**

```text
Record when someone changes a project's name, and email the owner
```

```text
Customers sometimes get the welcome email twice. Find out why.
```

**What you get**

The rename and its audit record are saved together, so you never have one without the other. The email is sent afterwards by a background worker that retries if your mail provider is down, so the person renaming the project never waits for it.

## Related

- [Accounts](accounts.md) for sign-up, sign-in and API keys.
- [Security](security.md) for permissions and rate limits.
- [Testing](testing.md) for testing endpoints against a real database.
- The full rules your agent follows: [`skills/backend`](../../skills/backend/SKILL.md).
