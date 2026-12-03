# Changelog

## 0.7.2

Data Studio is available on every plan (DA-0074). The README and the woku skill no longer list it as a Corporate capability; support tickets stay Corporate.

## 0.7.1

README only. ChatGPT users install the official woku plugin from the ChatGPT plugin directory; developer mode is no longer needed. No skill changes.

## 0.7.0

Two paths for a program (SV-0022). The woku skill no longer assumes a customer journey: it presents two independent decisions, structure (a journey for a repeatable process, or folders for a program that varies such as courses, teachers, trainings or events) and routing (by folder, or by trackers, which also carry CRM or ERP values sent by integrations), starts by diagnosing what the company already uses and asks when it is not clear. `design_voc_program` takes `structure`, `routing` and `folderLevels`; without `structure` it returns the criteria for both paths. Requires the server release that ships it.

Company reports (RP-0060). The woku skill documents `get_company_tools_metrics` (the metrics of the company report of one type, every tool of that type in the company) and `get_woku_report` without `wokuId` (the company report of wokus). The SDK skills cover `tools.metrics` and `reports.companyWoku` / `reports.company_woku`. Requires the server and SDK releases that ship them.

## 0.6.0

Support and plans by folder. The woku skill documents `scopeKind: "folder"` with `folderId` on `create_ticket_destination`, `update_ticket_destination`, `create_action_plan_group` and `update_action_plan_group` (the destination or group listens to every tool inside the folder, at any depth, never mixed with tracker rows), the `folderId` filter on `list_ticket_destinations`, `list_action_plan_groups` and `list_tickets`, and the `FOLDER_HAS_DEPENDENTS` confirmation (`confirmDependents: true`) of `delete_folder`. The SDK skills add the same options (`scopeKind`/`folderId`, `folderId` filters, `confirmDependents` / `confirm_dependents`). Requires the server and SDK releases that ship them.

## 0.5.0

The woku skill documents folder participants (`get_folder_participants`, `set_folder_participants`, `remove_folder_participant`, `resend_to_missing_participants`), scheduled report emails (`list_scheduled_reports`, `schedule_report`, `update_scheduled_report`, `delete_scheduled_report`, `send_scheduled_report_now`), the period on the folder CSV and the `lastResponse` sort of `search_voc_tools`. The SDK skills add `folderParticipants` / `folder_participants`, `reportSubscriptions` / `report_subscriptions`, the CSV period and the sort. Requires the server and SDK releases that ship them.

The woku skill documents `allReviews` on the `whatsappAlertRecipients` of `update_folder`: the admin switch "All reviews" that alerts a number for recognitions too (off by default, improvements only). Requires the server release that ships it.

The woku skill documents the response settings of NPS, CSAT and CES (`anonymousDisabled`, `onlyOneResponsePerClient` on `create_*_tool` and `update_*_tool`), editable even after a survey has responses. Requires the server release that ships it.

## 0.4.0

Follow the admin period picker, search box and Sends tab. The woku skill documents `from`/`to` on `get_woku_report`, `get_folder_report` and `get_company_nps_report` (period reports generated on demand, with `periodFrom`/`periodTo`), the custom `from`/`to` range on `get_folder_tools_metrics`, the `q` text search on `list_woku_reviews`, `list_nps_responses`, `list_csat_responses` and `list_ces_responses`, and the read-only `invitations` toolset (`get_invitation_stats`, `list_invitations_by_tool`, `list_invitation_recipients`). It adds the reports the admin opens and the MCP now serves (`get_nps_tool_report`, `get_csat_report`, `get_ces_report`, `scope` on `get_company_nps_report`, `regenerate` on every report tool), and the SDK skills drop `quarantines`, which left the public API. Requires the server and SDK releases that ship them.

## 0.3.0

Also the per-tool metrics of a folder (`get_folder_tools_metrics`, `folders.metrics`), tracker chips on `search_voc_tools` and `tools.list` (`trackers`) and `integrationProvider` on integration folders.

Cover folders and the unified tools view: the woku skill documents the MCP tools
`search_voc_tools`, `get_voc_tools_stats`, `move_voc_tools`, `update_folder` (also sets the folder's `whatsappAlertRecipients`),
`delete_folder`, `get_folder_report` (`scope: "all"`, `format: "csv"`), `folderId`
on `create_nps_tool`, `create_csat_tool` and `create_ces_tool`, and the
`organize_listening` playbook, flows with ordered steps (`create_flow`, `update_flow`, `get_flow` with `steps`), and journeys in folders (`get_journey_folders_status`, `organize_journey_folders`, `folderId` and `momentFolders` on journeys). The JavaScript and Python SDK skills add the
`folders` and `tools` resources. Requires the server and SDK releases that ship them. The skills also cover the folder PDF in the SDKs (`folders.pdf`) and the folders paging (`foldersLimit`, `foldersCursor`) of `search_voc_tools` and `tools.list`.

## 0.2.2

Reconcile journey/MCP workflows, reviewed proposals, local media, SDK v4 methods,
retry boundaries and instrument selection in the shipped skills. Correct NPS
variable examples and public cursor limits.

## 0.2.1

Remove the action-plan external-send example (Jira/Monday/ClickUp/Notion) from the SDK skills: those destinations are not available in production and the SDKs dropped `actionPlans.send`. The skills now show approve plus manage-in-woku.

## 0.2.0

Add two developer skills so the agent can build server-side woku integrations in code, not only operate the account through the MCP server:

- `woku-sdk-javascript`: use the official `@wokuapp/sdk` (Node.js) to manage trackers, VoC tools, sends, tickets and action plans.
- `woku-sdk-python`: use the official `woku` package (sync and async over httpx) with the same surface.

Both skills are auto-discovered from `skills/`; no manifest changes are needed to load them.

## 0.1.0

Initial release. Bundles woku's MCP server connection (`https://api.woku.app/mcp`) and the woku skill (the woku method plus the `woku_guide` / `design_voc_program` entry points). Plugin manifests for Claude Code (`.claude-plugin/`), Codex (`.codex-plugin/`), OpenClaw (`openclaw.plugin.json`) and Pi (`package.json`). OpenCode, claude.ai and ChatGPT connect to the MCP server through their own configuration.
