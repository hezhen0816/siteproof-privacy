---
name: siteproof
description: Work with a construction punch list kept in Jira by the SiteProof Forge app, through its Atlassian MCP tools. Use when the user asks about defects, snag or punch-list items, close-out readiness, overdue subcontractor work, verifying or reopening a defect, or drafting a site diary on a Jira site that has SiteProof installed.
---

# SiteProof punch list

SiteProof stores each construction defect as a Jira issue of type Defect, with a location (Block/Level/Room/Grid), trade, severity, subcontractor and due date. Its four tools run as the signed-in user, with that user's Jira permissions and project role.

## Connect

1. A site or organization admin enables the tools once: **admin.atlassian.com → Apps → Sites → your site → Connected apps → SiteProof → Tools → Enable tools**.
2. Add the MCP server `https://mcp.atlassian.com/forge/db4ba739-577a-4900-859e-f7e63392c29a` (HTTP transport, OAuth). In Claude Code:
   ```bash
   claude mcp add --transport http siteproof https://mcp.atlassian.com/forge/db4ba739-577a-4900-859e-f7e63392c29a
   claude mcp login siteproof
   ```
3. Accept the consent screen for your site. Your client may show the tool names with a prefix.

## Tools

| Tool | Use it to | Required inputs |
| --- | --- | --- |
| `query-defects` | Count defects by status, show readiness and the locations blocking close-out | `projectKey`; optional `status`, `severity`, `locationText`, `trade`, `subcontractor`, `overdueAsOf` (YYYY-MM-DD) |
| `create-defect` | Log a new defect | `projectKey`, `summary`, `description`, `locationText`, `trade`, `severity` (critical, major, minor), `subcontractor`; optional `dueDate`, `inferredFields` |
| `verify-defect` | Mark a defect fixed, verify it, or reopen it | `issueKey`, `decision` (markFixed, verify, reopen); `note` is required for reopen |
| `draft-site-diary` | Create a draft Confluence page with one day's site diary | `spaceKey`, `projectKey`; optional `date`, `timezone` (IANA) |

## How to work

- Ask for the Jira project key if the user has not given one. Use `query-defects` first when the user asks what is open, late or blocking handover.
- For overdue work by one subcontractor, call `query-defects` with `subcontractor` and `overdueAsOf` set to today's date.
- Before `create-defect`, show the user the fields you will send and wait for a yes. Put every field you guessed rather than read from the user in `inferredFields` (for example `trade,severity`), so the defect shows them as inferred.
- Write `locationText` as Block/Level/Room/Grid, for example `A/L2/204/C-3`.
- Call `verify-defect` only when the user asks for that exact change and confirms it. A reopen needs a reason in `note`.
- The tool enforces project roles: a subcontractor can mark work fixed but cannot verify or reopen it; a site manager can. If the tool refuses, tell the user which role the action needs instead of retrying.
- `draft-site-diary` never publishes the page and leaves weather and labour blank. Tell the user to fill those in and publish it themselves.
- Photos and markups are not available through these tools; point the user to the defect in Jira.
