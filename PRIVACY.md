# SiteProof privacy policy

Effective date: 16 December 2026

SiteProof is an app for Jira, Confluence, Jira Service Management and Rovo that tracks construction defects (punch lists). This policy explains what data the app handles and where it is kept.

## Where SiteProof runs

SiteProof is built on Atlassian Forge (Atlassian's platform for building apps). It has no servers of its own and makes no calls to services outside Atlassian. Data the app reads or writes stays in your Atlassian site and in Forge storage, which Atlassian hosts.

## What SiteProof reads and writes

**Defects.** In projects you use SiteProof with, the app reads and writes Jira issues of the Defect type: summary, description, status, attachments and links. Defect details are stored as Jira issue properties (hidden data fields attached to a Jira issue): location (block, level, room, grid), trade, severity, subcontractor company, due date and a status history. Each history entry holds the Atlassian account ID (Atlassian's internal ID for a user, not their name or email) of the person who made the change, the time, and any note they typed. Status changes made directly in Jira are recorded the same way. SiteProof is notified when any issue's status changes on the site, and it ignores issues that are not SiteProof defects.

**Names.** Display names are looked up from account IDs when they are shown and are not stored.

**Photos and markup.** SiteProof reads photo attachments on defects to show them to users, including subcontractors on the service portal, who see photos of their own company's defects only. Markup that site managers draw (arrows, labels, dimension lines) is stored as an issue property next to the photo it belongs to. Photos are never modified.

**Forge storage.** Floor plans (room grids per level), the progress of the sample-data loader and short-lived locks are kept in Forge storage. No account IDs, names or other personal data are kept there.

**Setup.** When a Jira administrator runs Setup, SiteProof creates a Defect issue type, a workflow and two project roles (Site Manager and Subcontractor) in your Jira site and assigns them to the chosen project. It reads the current user's project roles and permissions to decide what that person may do.

**Sample data.** If a user clicks Load sample punch list, SiteProof creates fictional sample defects in that project, attaches three bundled sample photos to them and stores sample floor plans. Nothing is created unless a user clicks the button.

**Rovo agent and MCP tools.** Through the Site Inspector agent in Rovo, and through the same actions offered as MCP tools (a standard way for AI assistants to call an app), SiteProof can read defect data, create defect issues, change a defect's status and create draft Confluence pages for a daily site diary. It always does this as the user who asked.

**Jira Service Management portal.** When a subcontractor opens the SiteProof panel on a portal request, the app reads that request, its participants and the caller's organizations to decide what the caller may see. When the caller marks a defect as fixed, the app changes the defect's status, records the caller's account ID, the request key and any note in the defect history, links the request to the defect and adds a comment to the request. These changes are made by the app on the customer's behalf, so they appear in Jira as SiteProof.

## What SiteProof does not do

- It does not send data to any server outside Atlassian.
- It does not use analytics, advertising or tracking services.
- It does not sell or share data with third parties.
- It does not copy personal data into any system of its own. Account IDs are kept only in Jira issue properties on your site.

## AI assistants

Requests to the Site Inspector agent are processed by Atlassian Rovo under Atlassian's terms and privacy policy. If you connect another AI assistant to SiteProof's MCP tools, data those tools return goes to that assistant and is governed by its provider's terms.

## Logs

Forge records app logs, such as error messages, as part of the Atlassian platform. SiteProof does not write account IDs or typed notes to its logs. Whether the developer can see logs for your site depends on your site's log-sharing settings under Atlassian's Forge policies.

## Retention and deletion

Defect details, markup and history stay on your Jira issues until a user or administrator deletes the issues or removes the issue properties (for example through the Jira REST API). Uninstalling SiteProof does not remove properties already on issues. Forge storage is hosted by Atlassian; what happens to it after uninstall follows Atlassian's Forge documentation and terms.

## Contact

Questions about this policy: hezhen0816+siteproof@gmail.com
