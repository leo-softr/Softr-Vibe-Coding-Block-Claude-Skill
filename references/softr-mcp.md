# Softr MCP Server

The official Softr MCP server (`https://mcp.softr.io/mcp`) gives an AI assistant (Claude Code, Claude Desktop, claude.ai, Cursor, ChatGPT, Mistral) direct access to a Softr **workspace**: databases, applications, vibe coding blocks, integrations (external data sources), and workflows. On this workspace server, everything the assistant does happens as the connected user, with their permissions, and shows up in Studio like any other change.

**There are now TWO server classes.** Besides the workspace server above, Softr ships **per-application MCP servers** — one server per published app, exposing that app's data (and only what the app's pages actually use) through the app's own permission model. Different tools, different schema doc, and (apparently) a different identity model. See [Per-application MCP servers](#per-application-mcp-servers). (Live-enumerated 2026-08-31; roster facts below marked "roster-verified" mean the tool exists — its behavior was not necessarily exercised.)

**This file is a sibling concern to the [../datasources/](../datasources/) guides, which cover in-block data fetching (`useRecords` + `q.select()`).** The MCP runs at chat-build time, not inside the block. For Vibe Coding work it matters twice: it answers "what fields does this table have?" without any paste-ins, and it can create and deploy the block itself — no copy-paste into Studio.

> Historical note: this file was previously named `softr-database-mcp.md` and described a databases-only server with granular scopes. That server has since grown into the workspace-wide MCP documented here; the old "does NOT cover external sources" limitation is gone (see [Integrations](#browsing-integrations-external-data-sources)).

> **The workspace server's tools were renamed on 2026-10-01** — noun first: `get_vibe_coding_block_code` is now `vibe_coding_block_get_code`, `publish_app` is `application_publish`, `get_schema` is `database_get_field_reference`. This file uses the new names throughout. Notes, prompts or scripts written before then use the old ones; translate them with the [old → new map](#tool-names--the-2026-10-01-rename). The Workflows tools kept their names, and the per-application servers are a separate tool set — `list_tables`, `get_record`, `update_record` and `get_schema` there are NOT the old workspace tools.

## Contents

- [What it covers](#what-it-covers)
- [Tool names — the 2026-10-01 rename](#tool-names--the-2026-10-01-rename)
- [Connection and auth](#connection-and-auth)
- [Permissions model](#permissions-model)
- [Vibe coding block tools](#vibe-coding-block-tools) — incl. [what the server enforces on a block's data endpoints](#what-the-server-enforces-on-a-blocks-data-endpoints), [a create-only connection on a public block](#a-create-only-connection-on-a-public-block) and [when a push is blocked](#when-a-push-is-blocked)
- [Adopting Studio-AI-generated code](#adopting-studio-ai-generated-code)
- [Vibe coding gotchas (official)](#vibe-coding-gotchas-official)
- [Application management tools](#application-management-tools) — incl. [navigation menus and their items](#navigation-menus-and-their-items), [condition-based user groups](#condition-based-user-groups), [testing as any user via "Preview as"](#testing-as-any-app-user-without-logins--the-preview-as-switcher), [data restrictions](#data-restrictions) and [server reads in code apps, which stop at 100 rows](#code-apps-server-reads-stop-at-100-rows)
- [Browsing integrations (external data sources)](#browsing-integrations-external-data-sources)
- [Softr Database tools](#softr-database-tools) — incl. [putting files into attachment fields](#putting-files-into-attachment-fields), [choosing a table's primary field](#choosing-a-tables-primary-field) and [saved views](#saved-views)
- [Workflows](#workflows) — incl. writing FILTER conditions with `workflow_update_filter_node_condition` (2026-11-13), `workflow_validate`, run history, [webhook workflows](#webhook-workflows), whose reply body the MCP does not save (2026-12-11), and [sending email](#sending-email-from-a-workflow): credits per email, and the send step inside a loop that cannot be node-tested (2026-12-14)
- [Per-application MCP servers](#per-application-mcp-servers)
- [Two delivery paths for this skill](#two-delivery-paths-for-this-skill)
- [When the MCP is not installed](#when-the-mcp-is-not-installed)

## What it covers

| Area | What the assistant can do | Official docs |
|---|---|---|
| Databases | Query, filter, aggregate; create/update **and delete** records; build **and delete** tables, fields, databases; choose a table's primary field; put files into attachment fields, from a URL or from a file on the assistant's machine | https://docs.softr.io/mcp/databases |
| Applications | **Create whole apps**; manage app users, login and session settings; read apps, pages, blocks, permissions, user groups; read and set data restrictions; read and edit navigations (menu items, layout, display settings, which navigation a page shows); preview; publish — see [Application management tools](#application-management-tools) | https://docs.softr.io/mcp/apps |
| Vibe coding blocks | Create and edit blocks, manage settings, visibility, versions, data source connections | https://docs.softr.io/mcp/vibe-coding |
| Integrations | Browse external data sources connected to the workspace, down to field level, and read a sample of their real records | https://docs.softr.io/mcp/integrations |
| Workflows | Build, wire, test, and publish workflows, set FILTER and branch conditions, read run history — 36 tools (2026-11-13) and a 418-node trigger/action catalog; see [Workflows](#workflows) | https://docs.softr.io/mcp/workflows |

`workspace_list` is often the first call — it turns "my Sales workspace" into the workspace ID every other tool needs. The server's own instructions now start from `application_list` (applications and their workspace IDs) and `database_list` (databases), and keep `workspace_list` for turning a workspace name into an ID.

## Tool names — the 2026-10-01 rename

On 2026-10-01 Softr renamed the workspace-server tools outside Workflows to **area first, then verb**:
`vibe_coding_block_*`, `application_*` (pages are `application_page_*`), `database_*`,
`integration_*` and `workspace_*`. 79 tools were renamed and one was added
(`application_update_pwa_settings`); the 28 Workflows tools and `get_workspace_integrations` kept their names. The
map below was checked against the tool lists the server delivered on 2026-09-30 (old) and 2026-10-01 (new).

**The Workflows tools have since followed** (when exactly is not known; first seen 2026-10-05). The 2026-10-05 roster delivered all 28 as `workflow_*`:
`workflow_create`, `workflow_get`, `workflow_list`, `workflow_publish`, `workflow_update_node_inputs`,
`workflow_get_node_specifications`, `workflow_list_node_types`, `workflow_test_node` and the rest,
i.e. area first, then the old verb and object. [Workflows](#workflows) below uses the new names
(re-checked against the live roster 2026-10-06: all 28 present). That roster had no `get_workspace_integrations`;
`integration_list` covers it.

Most new names are the old words reordered. These are the ones you would not guess:

| Old | New |
|---|---|
| `get_schema` | `database_get_field_reference` |
| `aggregate_data` | `database_aggregate_records` |
| `get_access_control` | `application_get_access_overview` |
| `search_databases` | `database_search` |
| `list_integrations` (earlier `list_data_sources`) | `integration_list` |
| `list_data_source_databases` / `_schemas` / `_tables` / `_table_fields` | `integration_list_databases` / `_schemas` / `_tables` / `_table_fields` |
| `get_page`, `get_block`, `list_pages`, `create_page`, `get_page_permissions` | `application_page_get`, `application_page_get_block`, `application_page_list`, `application_page_create`, `application_page_get_permissions` (`application_page_set_permissions` and `application_page_delete` are new, 2026-10-23) |
| `preview_app`, `publish_app` | `application_preview`, `application_publish` |
| `create_database`, `get_database`, `list_databases`, `update_database`, `delete_database` | `database_create`, `database_get`, `database_list`, `database_update`, `database_delete` |

<details>
<summary>Full old → new map (79 tools)</summary>

| Area | Old | New |
|---|---|---|
| Vibe coding blocks | `get_vibe_coding_docs` | `vibe_coding_block_get_docs` |
| | `create_vibe_coding_block` | `vibe_coding_block_create` |
| | `delete_vibe_coding_block` | `vibe_coding_block_delete` |
| | `get_vibe_coding_block_code` | `vibe_coding_block_get_code` |
| | `get_vibe_coding_block_settings` | `vibe_coding_block_get_settings` |
| | `update_vibe_coding_block_code` | `vibe_coding_block_update_code` |
| | `update_vibe_coding_block_code_search_replace` | `vibe_coding_block_update_code_search_replace` |
| | `update_vibe_coding_block_settings` | `vibe_coding_block_update_settings` |
| | `set_vibe_coding_block_visibility` | `vibe_coding_block_set_visibility` |
| | `set_vibe_coding_block_action_visibility` | `vibe_coding_block_set_action_visibility` |
| | `list_vibe_coding_block_versions` | `vibe_coding_block_list_versions` |
| | `restore_vibe_coding_block_version` | `vibe_coding_block_restore_version` |
| | `duplicate_vibe_coding_block_from_version` | `vibe_coding_block_duplicate_from_version` |
| | `connect_vibe_coding_block_data_source` | `vibe_coding_block_connect_data_source` |
| | `disconnect_vibe_coding_block_data_source` | `vibe_coding_block_disconnect_data_source` |
| | `set_vibe_coding_block_data_source_sort` | `vibe_coding_block_set_data_source_sort` |
| | `set_vibe_coding_block_data_source_record_filters` | `vibe_coding_block_set_data_source_record_filters` |
| Applications | `list_applications` | `application_list` |
| | `get_application` | `application_get` |
| | `create_application` | `application_create` |
| | `set_application_name` | `application_set_name` |
| | `set_application_subdomain` | `application_set_subdomain` |
| | `set_application_domain` | `application_set_domain` |
| | `set_application_login` | `application_set_login` |
| | `configure_application_sign_up` | `application_configure_sign_up` |
| | `configure_application_email_sender` | `application_configure_email_sender` |
| | `update_application_data_source` | `application_update_data_source` *(not in the roster of 2026-10-23)* |
| | `get_access_control` | `application_get_access_overview` |
| | `list_application_users` | `application_list_users` |
| | `add_application_user` | `application_add_user` |
| | `remove_application_user` | `application_remove_user` |
| | `set_application_user_activation` | `application_set_user_activation` |
| | `list_user_groups` | `application_list_user_groups` |
| | `create_user_group` | `application_create_user_group` |
| | `update_user_group` | `application_update_user_group` |
| | `delete_user_group` | `application_delete_user_group` |
| | `create_user_connection` | `application_create_user_connection` |
| | `get_user_connection` | `application_get_user_connection` |
| | `remove_user_connection` | `application_remove_user_connection` |
| | `list_pages` | `application_page_list` |
| | `get_page` | `application_page_get` |
| | `create_page` | `application_page_create` |
| | `get_block` | `application_page_get_block` |
| | `get_page_permissions` | `application_page_get_permissions` |
| | `preview_app` | `application_preview` |
| | `publish_app` | `application_publish` |
| | *(new)* | `application_update_pwa_settings` *(not in the roster of 2026-10-23)* |
| Databases | `list_databases` | `database_list` |
| | `search_databases` | `database_search` |
| | `get_database` | `database_get` |
| | `create_database` | `database_create` |
| | `update_database` | `database_update` |
| | `delete_database` | `database_delete` |
| | `get_schema` | `database_get_field_reference` |
| | `list_tables` | `database_list_tables` |
| | `get_table` | `database_get_table` |
| | `create_table` | `database_create_table` |
| | `update_table` | `database_update_table` |
| | `delete_table` | `database_delete_table` |
| | `list_fields` | `database_list_fields` |
| | `create_field` | `database_create_field` |
| | `update_field` | `database_update_field` |
| | `delete_field` | `database_delete_field` |
| | `list_views` | `database_list_views` |
| | `list_records` | `database_list_records` |
| | `search_records` | `database_search_records` |
| | `get_record` | `database_get_record` |
| | `create_record` | `database_create_record` |
| | `create_records` | `database_create_records` |
| | `update_record` | `database_update_record` |
| | `delete_record` | `database_delete_record` |
| | `delete_records` | `database_delete_records` |
| | `aggregate_data` | `database_aggregate_records` |
| Integrations | `list_integrations` | `integration_list` |
| | `list_data_source_databases` | `integration_list_databases` |
| | `list_data_source_schemas` | `integration_list_schemas` |
| | `list_data_source_tables` | `integration_list_tables` |
| | `list_data_source_table_fields` | `integration_list_table_fields` |
| Workspace | `list_workspaces` | `workspace_list` |
| | `list_workspace_email_senders` | `workspace_list_email_senders` |

</details>

**Per-application servers are a different tool set, and are not covered by this map.** Their
`list_tables`, `get_record`, `create_record`, `update_record`, `delete_record` and `get_schema` share
names with the old workspace tools but belong to [those servers](#per-application-mcp-servers). When
translating an old note, check which server a call went to before renaming it.

**Tools added since the rename.** The roster of 2026-10-13 carries eight tools that are not in the map
above: `database_create_attachment_upload_link` and `database_attach_file_from_url` (see
[Putting files into ATTACHMENT fields](#putting-files-into-attachment-fields)), `database_set_primary_field`
(see [Choosing a table's primary field](#choosing-a-tables-primary-field)),
`application_list_data_restrictions`, `application_set_data_restriction`,
`application_delete_data_restriction` (see [Data restrictions](#data-restrictions)) and
`report_missing_capability` (since replaced by `send_feedback`: see [Sending feedback to Softr](#sending-feedback-to-softr)) and
`database_create_view` (see [Saved views](#saved-views); released to production 2026-10-13).
All but two were exercised on 2026-10-13 on a throwaway database and app (ours). The two left are
documented from their descriptions only: `application_delete_data_restriction`, because agents
delete nothing, and `report_missing_capability`, because every call files a report with Softr's
product team.

The roster of 2026-10-23 adds the navigation tools: `application_navigation_list`,
`application_navigation_get`, `application_navigation_create`, `application_navigation_rename`,
`application_navigation_delete`, `application_navigation_set_items`,
`application_navigation_set_layout`, `application_navigation_update_settings`,
`application_list_icons` and `application_page_set_navigation` (see
[Navigation](#navigation-menus-and-their-items)). `application_navigation_set_items` was exercised
on 2026-10-23 on a client app; the rest are documented from their descriptions. The page reads
that go with them, `application_page_get_block`, `application_page_get_permissions` and
`application_get_access_overview`, were in the roster already (renamed on 2026-10-01).

**Gone, replaced or new outside navigation in the roster of 2026-10-23:**

- `report_missing_capability` is gone. `send_feedback` takes its place and covers more than missing
  capabilities: [Sending feedback to Softr](#sending-feedback-to-softr).
- `application_update_data_source` and `application_update_pwa_settings` are gone, and no other tool
  in that roster is named for swapping an app's data source or setting the installable-app name,
  short name and theme colour. Treat both as Studio jobs until a tool comes back. (A block's own data
  source is still set per block with `vibe_coding_block_connect_data_source`.)
- New: `application_configure_user_sessions` (how long a login lasts and the inactivity timeout:
  [Application management tools](#application-management-tools)), `workspace_verify_email_sender`
  (re-checks a sender's confirmation and DNS records: [Email senders](#application-management-tools))
  and `integration_get_sample_records` (real records from an external table:
  [Browsing integrations](#browsing-integrations-external-data-sources)). All three are documented
  from their descriptions; none was exercised.

## Connection and auth

- **Server URL:** `https://mcp.softr.io/mcp` (streamable HTTP)
- **Official docs:** https://docs.softr.io/mcp/overview

Install in Claude Code:

```bash
claude mcp add --transport http softr https://mcp.softr.io/mcp
```

Then start a new session and run `/mcp` to complete OAuth in the browser.

Two auth methods:

1. **OAuth (recommended)** — pre-built clients exist for Claude (claude.ai), Cursor, ChatGPT, and Mistral. If a Client ID is requested, use the value from the [overview docs](https://docs.softr.io/mcp/overview); leave Client Secret blank (Softr's OAuth clients are public). The assistant cannot request permissions — the user always picks them on Softr's authorization screen.
2. **Personal access token** — for custom clients. Created in Softr under **Settings → API tokens** (name, expiry, workspace + permission scoping), then used as a Bearer token.

Revoke or edit access anytime in **Settings → API tokens** (Authorized apps section for OAuth, token list for PATs).

**A connector the person has just reconnected can sit at `pending`, and its tools appear one turn later** (verified live 2026-10-19). The person said it was connected mid-turn; the session's connector status still read `pending`, enabling it answered "already enabled", the reconnect call could not find it by name or id, and the roughly 140 Softr tools (deferred, schemas through a tool search) were there only at the start of the next turn. Do not loop on reconnect calls. Say what you are waiting for, end the turn, look again at the start of the next one, and then run the account check below before any write. Why the tools wait for the next turn was not investigated.

## Permissions model

Permissions are chosen per workspace across **three areas with bundled levels** — not granular per-tool scopes. Each level includes everything below it (no "write without read").

| Area | Levels | Highest level adds |
|---|---|---|
| Applications & Forms | Full access · Read only · None | Creating/editing vibe coding blocks, previewing, publishing |
| Databases | Full access · Edit data · View only · None | Schema changes (tables/fields); Edit data adds record writes |
| Workflows | Full access · Read only · None | Building, testing, publishing workflows |

For block-building work you need **Applications & Forms: Full access** (to create/edit blocks) plus at least **Databases: View only** (schema discovery). Integrations browsing rides on Applications & Forms read access.

**Workspace membership is not enough.** The OAuth grant covers only the workspaces ticked on the authorization screen. On 2026-09-01 a user who was a member of a client's workspace in Softr still could not reach it through the MCP; re-authorizing the connector with that workspace ticked fixed it. When an app or workspace you can open in Studio is missing from `application_list` / `workspace_list`, check the grant under Settings → API tokens → Authorized apps.

**A connector can also be signed in to the wrong Softr account.** It then reads as connected, with its full tool list, and still cannot see the app. In the case seen (2026-10-09), `application_get` answered `NOT_FOUND`, `database_get` answered `FORBIDDEN`, and `workspace_list` showed only workspaces that were not the client's. Subagents inherit that login, so a whole wave of blocks can be built and none of them pushed. `application_preview` fails the same way, so there is no browser fallback, and the published site shows only the published build.

**Before any push, preview or QA wave, call `application_get` on the app id and `workspace_list`, and stop at once if the app's workspace is missing from the list.** Two calls up front are cheaper than finding out after the build work is done. Only the person can fix it: they re-authorise the connector (`/mcp`, or the claude.ai connector settings). Finished work that is blocked meanwhile is handled in [When a push is blocked](#when-a-push-is-blocked). A QA pass or a build pipeline stops on a repeated NOT_FOUND or FORBIDDEN instead of looping ([qa-playbook.md](qa-playbook.md#running-qa-with-several-agents-and-skeptics)).

## Vibe coding block tools

Before writing any block code through the MCP, call `vibe_coding_block_get_docs` — it returns the current version of the [Vibe Coding Developer Guide](https://docs.softr.io/vibe-coding-developer-guide), which is the authority on hook signatures if it and this skill ever disagree. On runtime *behaviour* the guide's prose can lag a live capture, and where it does this skill says so: the guide still describes `useRecords({ enabled })` as a way to defer loading (checked 2026-10-06), while a 2026-09-18 network capture showed `useRecords` fetching anyway ([reading.md](../datasources/reading.md#userecords-ignores-enabled-false)). Trust the capture until a newer one says otherwise.

| Group | Tools |
|---|---|
| Create / read | `vibe_coding_block_get_docs`, `vibe_coding_block_create`, `vibe_coding_block_get_code`, `vibe_coding_block_get_settings` |
| Edit code | `vibe_coding_block_update_code` (full replace), `vibe_coding_block_update_code_search_replace` (targeted edit) |
| Settings / visibility | `vibe_coding_block_update_settings`, `vibe_coding_block_set_visibility`, `vibe_coding_block_set_action_visibility` |
| Versions | `vibe_coding_block_list_versions`, `vibe_coding_block_restore_version`, `vibe_coding_block_duplicate_from_version` |
| Data sources | `vibe_coding_block_connect_data_source`, `vibe_coding_block_disconnect_data_source`, `vibe_coding_block_set_data_source_sort`, `vibe_coding_block_set_data_source_record_filters` |
| Any block | `application_page_get_block` (roster-verified 2026-08-31; presumed to read any block type, not just vibe blocks — unconfirmed by a live call on a native block) |

Editable settings via MCP are the same fields as the block's **Content → Settings** panel; sort and record filters are the same as the **Source** tab. Duplicating from a version is the safe way to try an alternative — the original keeps working while you experiment on the copy.

**Set a new block's visibility with `vibe_coding_block_set_visibility` right after creating it, before any further code push.** A new block is visible to All users, and ADD_RECORD's default follows the block's visibility at compile time ([why](#the-array-argument-rejection-and-why-it-is-a-security-issue)). So every push to an ungated block reopens its ADD actions to logged-out visitors: a rebuild's pushes left 28 ADD_RECORD actions at All users (2026-10-05). `customUserGroupIds` is accepted only together with `LOGGED_IN_USERS`, and it narrows that group. Running the app as a user outside an Administrator-only block's group confirmed it: that user did not get the block (impersonation, 2026-10-08). Set groups by id, from `application_list_user_groups`, so a group renamed in Studio later changes nothing on the block (checked 2026-10-07).

**A new block is created, pushed, given its id and mirrored by one job.** The block id exists only after `vibe_coding_block_create`, so a builder can only leave a placeholder for it in the file's header, such as "NOT DEPLOYED, the id is written here after the push". Changing that line afterwards breaks mirror = live, and four new blocks in one push each needed a separate header-only push afterwards (2026-10-15). So one job, the agent or person that pushes the block, does the whole sequence:

1. Create the block, connect its data source if it reads or writes, and set its visibility (above).
2. Push the code, and read back `sourceSha256`.
3. Write the block id and the date into the header comment.
4. Push that header-only change, as a small search-replace anchored on the header line, and read back `sourceSha256` again.
5. Re-apply the Action permissions and read them back. The header-only push is one more recompile, so it resets them like any other push.
6. Move the mirror to the pushed bytes.

If the block is created without code (the path for a block with data: create it empty, `vibe_coding_block_connect_data_source`, then push), write the id and the date into the header before the first real push, so that push carries them, and skip steps 3 and 4. The header-only push is for a block whose first push already carried the placeholder.

The job is done when the mirror's hash equals the live `sourceSha256`. A block is never handed back with the placeholder line still in its header.

**Which read to use** (from the tools' own descriptions, 2026-10-01):

- `vibe_coding_block_get_settings` returns the block's settings, its `actions` (type, `dataSourceId`,
  mapped fields, `permission`, `isDefaultVisibility`) and its wired `dataSources` — everything except
  the source. It is the cheap read before any permission, sort, filter or settings change, and for
  checking what a restore or duplicate kept.
- `vibe_coding_block_get_code` adds the source. Its `dataSources` list is the only reliable answer to
  "is a datasource actually wired to this block?" — the compiler never sees the wiring — and each entry's
  `fieldReferenceKey` (`id` or `name`) says how that source's fields must be referenced in `q.select()`.
- `vibe_coding_block_get_code` with **`includeCode: false`** skips the source text but still returns
  `sourceSha256` and `sourceBytes`. Use it to [verify a
  push](#verifying-a-push--the-deployed-source-is-the-only-proof) (verified live 2026-10-01). It drops
  only the source: the response still carries every data source's field list. It came to about 1 KB for
  a block with few connections, but about 40 KB on a block with 11, and `vibe_coding_block_get_settings`
  was the same size (QA rounds, 2026-10-08). Read it once after a push, not after every call.
- `vibe_coding_block_list_versions` with **`includeCode: false`** and **`limit: 1`** is the cheap "did
  anything change" read. It returns the newest entry only, with its list id, `versionNumber`, `title`,
  `prompt` and `createdAt`, and no source and no data-source list, so it is far smaller than
  `vibe_coding_block_get_code` or `vibe_coding_block_get_settings` (the sizes above). A QA pass used it
  per block to show that nobody pushed during the run: the newest `createdAt` was earlier than the
  first save (QA round 2, 2026-10-08). It sees code writes only: a settings-only change adds no
  version, and Source conditions and Action permissions are not versioned
  ([below](#vibe-coding-gotchas-official)). Whether connecting or disconnecting a data source adds a
  version was not tested.
- Push results now report `sourceSha256` and `sourceBytes` too, for the source Softr actually stored.
  A search-replace result also carries `actions`, so one `includeCode: false` read afterwards is enough.
- **"Page not found" from a block tool** means `pageId` and `blockId` were passed the wrong way round, or
  one of them is wrong. Three agents swapped the two (same rounds).

### Which edit tool: full replace vs. targeted search-replace

`vibe_coding_block_update_code` sends the whole file; `vibe_coding_block_update_code_search_replace`
sends only the fragments that change. This is not just a bandwidth choice — it changes what can go wrong.

**Reach for search-replace when ONE source file is deployed to SEVERAL blocks.** Datasource UUIDs are
per BLOCK, not per table, so a file living on two pages needs a different `datasource.define()` pair in
each. A full replace overwrites that pair and forces a manual swap on every single push — the classic
way to point a project page at the company page's data. Targeted replacements never touch lines you did
not name, so **each block keeps its own pair and the swap step disappears entirely** (verified
2026-09-09 across a report block deployed to two pages). It is also the safer option on large files:
retransmitting ~100KB verbatim to change one class string is its own corruption risk.

**Search-replace on a 100KB+ block — the working recipe (verified live 2026-09-18).** Sent a real
array of `{ search, replace }` objects (not a JSON string — see
[the array-argument rejection](#the-array-argument-rejection-and-why-it-is-a-security-issue)), the
tool patches large blocks reliably, and nothing but the fragments passes through the model's
context. Keep the local mirror in step mechanically rather than by hand:

1. Prove deployed == disk first ([below](#verifying-a-push--the-deployed-source-is-the-only-proof)).
2. Write the ops once, as data. Send them to the tool, and apply the **identical** ops to the local
   mirror with a script that asserts each `search` occurs exactly once before replacing it.
3. Several rounds of ops are fine, but **each call is its own push**: it compiles and saves on its
   own. These follow.
   - **Cut a large plan into calls by size and op count, with one tested script.** On a big rebuild
     the plans were large: 84 to 110 ops and 113 to 134 KB were seen (2026-10-15). A tool that
     splits a push in two and no further was not enough at that size, and a cut made by hand in each
     push is its own source of error. No per-call limit is recorded here; plans of this size were
     far more than one call should carry, so choose the caps yourself and keep every call small
     enough to replay and gate. Write the script that cuts the plan once, give it a byte cap and an
     op cap, test it, and let every push use the same script. Order the ops so each prefix is meant
     to compile, then replay every split on the base and gate every state anyway, since a prefix
     can still leave a helper undefined (next bullet).
   - **Every intermediate state must compile.** Replay the ops on the base and gate the text after
     each planned call before you send any of them. Top-down ops can leave a helper undefined
     halfway (only 3 of 54 op prefixes compiled in one plan), so keep the old helper in call 1 and
     delete it in the last call. **Compiling is a weaker test than rendering.** A middle state can
     compile and still throw when the block renders, for example when one call names symbols that
     only a later call adds (a block threw at render for a few minutes in one split push). In the
     draft, which only the team sees, that is harmless. But never publish while a split push is in
     flight, and publish only after the last call is read back against the plan's `sourceSha256`.
   - **Replay the exact ops JSON you will send, read as bytes, on the exact base bytes**, and compare
     the `sha256` after each call with the plan, instead of trusting the planner's own check. A
     planner that reads files in text mode turns CRLF into LF, so its plan describes bytes that exist
     nowhere while it still reports success; the replay of the sent JSON on the real base then fails
     with "search occurs 0 times". When a polish edit changes the target after the ops were built,
     rebuild the ops, replay and gate again, and set the old ops aside under another name so nobody
     sends them.
   - **Write down the `sourceSha256` each call must return, and check it per call**, not only at the
     end. A mismatch means an op landed differently on one side. The digest describes the source
     Softr stored after merging your edits, not the edits you sent, which is what makes it usable
     here: on this path you never see the merged file yourself.
   - **Each call resets the block's Action permissions and leaves its intermediate code in the
     draft.** Send the calls back to back, re-apply restricted permissions once after the last call,
     then read them back. Anyone who publishes in between ships the intermediate state. In one
     two-call push, an Administrator-only void action was open to any logged-in user for about two
     minutes, between call 1 and the re-apply (2026-10-08). Mark the calls in their
     `versionName` ("… (part 1 of 2)").

**Shrink the ops before you send them.** Trim the common prefix and suffix of each search/replace
pair, then grow the search until it is unique (24 characters or more worked). Keep long runs of hyphens
(comment rule lines such as `// ----------`) out of a search string and anchor on the text beside the
rule line instead. The log gives no reason; two likely ones are that a rule line repeats through a
file, and that a long run of one character is easy to miscount when it is retyped. Check uniqueness in the
state each op applies to: ops apply in order, and only the first occurrence is replaced. Replay the
ops on the base to rebuild the target byte for byte. Smaller payloads mean less text retyped through
the model, and every shrunk push matched its hash on the first try: one plan went from 20,665 B to
10,721 B, another from 19.8 to 16.5 KB, and one header edit's search from 1,173 B to 40 B (on
2026-10-08). A large insertion needs no full replace: one op anchored on a short unique line carried a
33 KB component, and the returned hash matched the replayed file. On a long one-line header, use a
short unique tail of the line as the search.

One encoding trap: JSON `\uXXXX` escapes inside the ops are **decoded to the real characters** on
Softr's side (`"\u2014"` is stored as `—`). The mirror must therefore hold raw UTF-8 — apply the
ops to it *after* JSON-decoding them, never as the escaped text, or the final comparison
fails on every non-ASCII character.
The same decoding happens to an agent's own tool-call arguments: a `\u2014` typed into a
file-writing tool lands on disk as `—` (it put a wrong example into this very paragraph
twice, 2026-09-18 and 2026-10-06). When a file must hold a literal backslash-u sequence, build the
backslash at runtime (`chr(92)` in Python) and check the bytes afterwards.

**Reach for the full replace when the change is structural** — reordering JSX, moving logic between
components, adding a hook — where being sure of "the exact current text" of a dozen scattered fragments
is harder than being sure of the whole file. Also use it when the local file is the source of truth and
has drifted from the deployed block in ways you have not enumerated.

### Verifying a push — the deployed source is the only proof

`vibe_coding_block_update_code` returning `errors: null, warnings: null` proves the code **compiled**.
It does not prove the block now holds the code you meant to send. Verified 2026-09-09: a push of a
67KB block came back clean and had silently dropped one blank line at a read-chunk boundary — valid
JavaScript, so the compiler had nothing to say. Only a byte comparison caught it. Treat every push as
unverified until the deployed source is proven identical to your file. When you report the push, say
which checks ran and which did not ([qa-playbook.md](qa-playbook.md#say-what-did-not-run)).

**Since 2026-10-01 that proof is a hash, not a download.** Push results (create, full replace,
search-replace) and `vibe_coding_block_get_code` carry `sourceSha256` and `sourceBytes`: the SHA-256
of the UTF-8 source Softr persisted, and its length in bytes. A failed compile stores nothing and
reports neither field. With `includeCode: false`, `vibe_coding_block_get_code` returns the digest and
`sourceCode: null`. Verified live 2026-10-01: a deployed block's `sourceSha256` equalled the SHA-256
of the exact source last pushed to it (taken from the push call), and the read came back at about
1 KB for a 15 KB block. The same check showed that block's local mirror had picked up three comment
edits since that push, which is exactly what step 1 below exists to catch. (The digest on push results was first known from Softr's release notes; our own pushes have returned it since at least 2026-10-08.)
Right after that release our client's copy of the tool definition did not declare `includeCode`, so
the argument went out as the string `"false"` and the server still honoured it. Whatever the loaded
definition says, check that `sourceCode` came back `null`.

**The protocol, per block:**

1. **Before editing, prove deployed == disk.** Call `vibe_coding_block_get_code` with
   `includeCode: false` and compare `sourceSha256` and `sourceBytes` to `shasum -a 256 <file>` and
   `wc -c < <file>`. If they differ, the block has changed since your last push: fetch the full
   source, diff it against yours and reconcile. Do not overwrite work you have not seen.
   - **A Studio edit is one cause, not the only one.** Another session or agent can push (and
     publish) in between: a second session pushed to five blocks and published while a QA pass was
     running, which left every scratch copy stale (2026-10-08). And an agent can push, then die
     before it writes the mirror: twice the mirror held a version older than the deployed block, and
     the version history rebuilt what was live.
   - **So compare again at review time and right before the push**, not only before editing, and
     start every edit from the project mirror, never from a scratch copy.
   - **`vibe_coding_block_list_versions` with `includeCode: false` dates every save.** Each entry
     carries its `title` (the `versionName` you passed, or a generated summary) and its `prompt` (the
     `userPrompt` you passed). Pass a descriptive `versionName` and `userPrompt` on every push, and
     the history reads as a log.
2. Edit the local file. Run a parser and `no-undef` lint on it first — `node --check` does **not**
   accept a `.jsx` extension, so use esbuild (`esbuild file.jsx --loader:.jsx=jsx --jsx=automatic
   --log-level=error --outfile=/dev/null`) plus eslint with `@babel/eslint-parser`. The bugs that
   actually bite Softr blocks are semantic — `useRecordUpdate({ select: … })` instead of `fields:`,
   an invented identifier — and the push is the first thing that reports them.
   - **This gate is weaker than Softr's compiler for TypeScript.** esbuild strips types without
     checking them, so a duplicate `type X` passes, and Softr then refuses the push with `Identifier
     'X' has already been declared` (a reviewed block, refused at the second declaration,
     2026-10-08). The `jsx` loader cannot parse type annotations at all, so TypeScript source in a
     `.jsx` file needs `--loader:.jsx=tsx`. Add a duplicate-declaration check, for example `tsc
     --noEmit` failing on TS2300, TS2451 and TS2393, and grep the file for each new top-level name
     before you add it.
   - **In any script that asserts a fix, assert on the exact code**, such as `new Date().toISOString()`,
     never on a bare word a comment may also hold: `assert "toISOString" not in out` failed on the
     comment that explained the fix (same pass).
3. Push the **entire** file — or, for a targeted patch on a large block, send search-replace ops
   and apply the identical ops to the mirror
   ([recipe above](#which-edit-tool-full-replace-vs-targeted-search-replace)).
4. **Compare the push result's `sourceSha256` with the hash of what you meant to deploy.**
   Identical, or you are not done: diff, fix, re-push. If the result carries no digest (an older
   server instance can answer during a rollout), read it with `includeCode: false`. If that has none
   either, fall back to fetching `sourceCode` and comparing byte for byte. Most clients save a large
   result to a file rather than returning it inline, so compare from that file with a script, never
   by eye.

Matching hashes prove what Softr stored, not how the block behaves: for that, check it in a fresh preview with saves blocked, per [browser-checks.md](browser-checks.md).

**Hash the exact bytes, trailing newline included.** Softr stores exactly the text that reaches it: across
112 push→fetch pairs between 2026-09-09 and 2026-09-30 the fetched
`sourceCode` was byte- and MD5-identical to the text sent, including two pushes sent *without* a
final newline and stored without one. (One thing does not reach Softr as written: a `\uXXXX`
escape in the source arrives decoded, see [below](#unicode-escapes-come-back-decoded).)
The "deployed block is one byte shorter" we chased on
2026-09-09 was our own read: an agent that reads a large file in chunks can drop the final
newline (or a blank line at a chunk boundary) before transmission. A comparison that normalises
the trailing newline hides exactly that class of error — so do not normalise anything; a mismatch
means re-send, whatever the byte.

**One file, two blocks, two datasource pairs.** When the same source is deployed to two pages, the
local file holds ONE page's `datasource.define()` pair. Push it as-is to that block; for the other,
build the swapped text in a scratch location, push that, and verify each block against the hash of
its own expected text (disk for the first, disk-with-swap for the second). Never save the swapped copy over
the local mirror — the mirror records which page it belongs to, and the block's header comment
records the other page's pair. Search-replace would avoid the swap altogether
([above](#which-edit-tool-full-replace-vs-targeted-search-replace)) — when the client can send its
array argument ([below](#the-array-argument-rejection-and-why-it-is-a-security-issue)).

**The `versionId` in a push result is the script's build id, not a version-history id.** It is the
segment in the path the page loads, `…/vibe-coding/…/<blockId>/<buildId>/index.js`.
`vibe_coding_block_list_versions` returns `NOT_FOUND` for it, even though that tool's own description
says it accepts a write tool's `versionId`. Every pushing agent in two QA rounds met both ids, and
two looked the build id up in `list_versions` and got `NOT_FOUND` (2026-10-08). The two ids do
two jobs:

- **To prove the preview serves a push**, compare the push result's `versionId` with the build id in the
  served script's URL. [browser-checks.md](browser-checks.md#2-session-preview-cookie-page) (step 2) has the check.
- **To name the version**, use the `versionNumber` from `vibe_coding_block_list_versions`, with its list
  id. Report both ids.

**A push call that times out may still have landed.** Read `sourceSha256` with `includeCode: false`
before you send anything again. A call that answered "server isn't responding" had landed: the
read-back matched the planned hash, and nothing was retried (2026-10-08). A re-sent search-replace
fails on text it already changed, or applies twice where the replacement still contains the search. A
refused push stores nothing, so read the deployed hash back before you send the fix as well. And
when the deployed block, the working copy and the mirror already hash the same, skip the push: every
code write adds a version and resets Action permissions for nothing (a no-op push skipped this way
in the same rounds).

**Do not read a 100KB block into a model's context to push it.** The full-replace tool takes the
whole file as a string parameter, so the source has to pass through whatever is making the call.
Verification no longer has to: the digest is a few hundred bytes (the read that returns it can be larger on a block with many data sources, [above](#vibe-coding-block-tools)). A large multi-block deploy is still
safer farmed out one file per subagent — a fresh context per file means no compaction can land
mid-file — and the hash comparison is what makes that delegation safe, not trust in the agent. The
steps that need judgement are the *edit* and the *review of the diff*; the hashing, the compare and
the push itself are mechanical, and can run on the cheapest tier available without lowering the bar,
because a wrong result fails loudly rather than plausibly.

**What a push also resets.** Every code push puts the block's derived Actions back on Softr's
default permissions (see the next section for why that can be a security problem and how to verify
the restoration). If page-level visibility is the access control in your app, record that decision
so nobody chases the reset after every round; if it is not, re-tighten and read back.

**What a push leaves alone, and when it goes live** (our observations on Softr Database, not
from the docs):

- **A code push does not clear Source conditions** (verified 2026-09-18). Only the Actions reset.
- **Disconnecting and reconnecting a data source does.** `vibe_coding_block_disconnect_data_source`,
  then `vibe_coding_block_connect_data_source` with the same table, brings the block back bound to
  that table with an **empty** condition (2026-09-10). Other blocks bound to the same data source id
  kept theirs. That makes it a way to clear a broken condition when the filter tool cannot be called,
  and it also means a reconnect done for any other reason drops the row gate: read the conditions
  back afterwards. The next code push re-derives the block's Actions at the defaults, as any push does.
- **A push lands in the draft.** The live app serves it only after the next app publish, and that
  publish, whoever runs it, takes every other pending draft change live with it, unversioned
  settings edits included. Before calling a block "staged", compare the app's last publish time
  (`application_get`) with the version's `createdAt` (`vibe_coding_block_list_versions`): on
  2026-09-01 a block we believed staged went live with a publish 28 minutes after it was saved.

#### When a push is blocked

A push can be blocked while the work behind it is finished, for example when the connector is signed in to another account ([Permissions model](#permissions-model)). Three habits keep that work from being lost or mistaken for deployed (2026-10-09).

- **Copy the work out of the session's scratch folder the same day.** A scratch folder can be wiped overnight, and one was. Put the working copy, the ops files and the plan into the project, in a pending-push folder one level below the page folder, so a glob over the mirrors (such as `<pages>/*/*.jsx`) skips it. Put "NOT DEPLOYED" and the expected shas in the file names. The mirror, and the base the ops were built on, stay at the deployed bytes until the push is read back, and a working-copy header that says "matches deployed <date>" counts as pending until then. The QA side of this, push and check scripts kept outside the scratch folder, is in [qa-playbook.md → Set-up](qa-playbook.md#set-up).
- **Do the offline half of the push anyway.** Gate the working copy, run the [shared-kit sync check](date-picker.md#the-kit-between-markers) where the block carries a kit, replay the ops on the mirror, and confirm that the planned base equals the mirror. The retry then needs only the live sha proof, the push, the Action re-apply and the mirror move. A verify agent stuck behind the same block repeats these read-only proofs and reports them as notes, never as live passes.
- **A base copied from the mirror is not a proof of what is deployed.** When the live read was unavailable, the ops were built on a base taken from the mirror. Mark that base unproven (an UNPROVEN note beside it), and treat ops built on it as not ready to send, until `vibe_coding_block_get_code` with `includeCode: false` returns the same `sourceSha256`. That is step 1 of the protocol above, for the case where the base itself was never read live.

#### Unicode escapes come back decoded

Verified 2026-10-08 on a large dashboard block pushed in stages with `vibe_coding_block_update_code`
and `vibe_coding_block_update_code_search_replace`: exactly the calls whose text held a JavaScript
`\uXXXX` escape came back with a `sourceSha256` that differed from the hash of the planned text. The
block's accent-folding regex, `/[\u0300-\u036f]/g`, was stored with both escapes replaced by the
characters themselves, two combining marks sitting raw between the brackets. `\d`, `\D` and `\s` in
the same block arrived as written.

The decoding happens somewhere between the tool call and storage (the client's JSON handling of
the argument, or the server), not in Softr's compiler: the stored source text itself changed. It
looks like the [encoding trap](#which-edit-tool-full-replace-vs-targeted-search-replace) above,
reaching a backslash-u that was meant to stay in the source. The exception is a lone surrogate:
`\udc00-\udfff` in the same regexes has no character form, and those pushes stored it unchanged.
(The `\u{…}` form is untested; treat it the same.)

**So: no `\uXXXX` in pushed source, lone surrogates aside.** Find them before a push with
`grep -n '\\u[0-9a-fA-F]\{4\}' <file>`, then either:

- **Write the characters themselves**, with a comment saying why, since combining marks and other
  invisible characters cannot be read in an editor. Spell "backslash-u" out in that comment so it
  holds no escape either. Check first that the character means the same raw in that spot: a range
  of combining marks in a character class does (the block's regexes, escaped and raw, matched the
  same set across all 65,536 BMP code points), but written raw, a `/` ends a regex literal, a `]`
  closes a class, a backslash or quote changes the token, and U+2028/U+2029 are line terminators a
  regex literal may not contain.
- **Build it from code points** where a raw character is unwanted or unsafe:
  `new RegExp("[" + String.fromCharCode(0x300) + "-" + String.fromCharCode(0x36f) + "]", "g")`,
  created once at module scope. No backslash-u reaches the tool, so there is nothing to decode.
  Strings likewise: `String.fromCharCode(0x2014)`, not `"\u2014"`.

If a push has already stored the decoded form, applying the same replacement to the mirror brings
the hashes back together; confirm the raw characters behave the same (first bullet) before calling
it done.

### The array-argument rejection, and why it is a security issue

**Several workspace-server tools take an array argument, and a call that sends it as a JSON *string*
is rejected** before it reaches any business logic. Since 2026-10-01 the error names the parameter
(wording from Softr's release notes):

```
Parameter 'updates' must be an array of objects, but a string was sent. It looks like JSON
encoded as a string — send the value itself, not a string containing it.
```

Before that, the same rejection came back as a bare Jackson message:

```
Cannot deserialize value of type `java.util.ArrayList<java.util.Map<String,Object>>`
from String value (token `JsonToken.VALUE_STRING`)
```

| Tool | Array argument | First fix | Fallback if it still fails |
|---|---|---|---|
| `vibe_coding_block_update_code_search_replace` | `operations` | Start a fresh session (below) | Use `vibe_coding_block_update_code` (full replace) |
| `vibe_coding_block_set_action_visibility` | `updates` | Start a fresh session (below) | **NONE — a human must fix it in Studio** |

**Where the string comes from: tool stubs on the client side (found 2026-10-01).** In the sessions
we examined, our client (Claude Code) at times held the Softr tools as **stubs**: the description is
just the tool name and the input schema is `{"type":"object"}`, with no properties. A stub declares
no types, so an array argument goes out as a JSON string and Softr rejects it. Nothing is written,
so the failure is safe, but no amount of care on the caller's side gets an array through a stub.
The evidence, from the complete transcripts of one build:

- On 2026-09-09 every successful array call came before that session was resumed, and every
  rejected one came after.
- On 2026-09-30, after the session was picked up again, every Softr tool definition the client
  recorded was a stub: in the session itself and in all 47 subagents it spawned. A live tool-list
  update from the server that day did not change that.
- Only two things ever replaced the stubs with real definitions: re-adding the connector (once) and
  a fresh session (2026-10-01).
- Not every pick-up produced stubs: a session picked up on the morning of 2026-09-09 held real
  definitions. So the trigger is not fully understood. The stubs most likely come from our side
  rather than Softr's server, since a fresh session got full definitions from the same server.

This replaces two earlier explanations in this file: that the model "had not loaded the tool
definitions" (2026-09-10), and that the workspace server's tools "can arrive schema-less"
(2026-09-30). Both were describing the stubs without knowing where they came from. The old remark
that Softr's *per-application* servers advertise empty schemas is withdrawn too. Every per-app
definition we ever recorded had the same stub signature, and Softr reports that those servers
publish full schemas.

**The rule:** before any array-argument call, look at the tool's loaded definition (ToolSearch shows
it). If the description is just the tool name and there are no `properties`, do not make the call:
start a fresh top-level session first. A subagent is not a fresh session; it inherits the stubs.
That matters most for `vibe_coding_block_set_action_visibility`, which
has no fallback. For a code edit, a full replace is an acceptable stopgap: one file per subagent for
a large block, hash-verified.

**Why the second row is a security problem, not an inconvenience.** Every code push rebuilds the
block's auto-registered Actions at Softr's default permissions. Per Softr (2026-10-01), the default
for **ADD_RECORD follows the block's own visibility**. On a block everyone can see, it comes back
`ALL_USERS`, writable by logged-OUT visitors. UPDATE_RECORD and DELETE_RECORD are always reset to
`LOGGED_IN_USERS`. That is what we saw on 2026-09-09, when one round of pushes (two saves, one per
block) left four ADD_RECORD actions open across two blocks and every restore call was rejected. The remedy is to re-apply the permissions with
`vibe_coding_block_set_action_visibility`. When that call is the one that fails, a routine cosmetic
push silently leaves public write access on the block. Nothing in the push result says so: the push
itself returns `errors: null, warnings: null`.

This is the platform's behaviour, not an MCP quirk. Per Softr, Studio rebuilds the Actions the same
way: on a Save in the code editor, an AI-assistant edit, a search-replace or a version restore. Only
`OPEN_CHAT` and `TRIGGER_CUSTOM_WORKFLOW` actions survive a recompile intact. As of 2026-10-01 nothing
preserves explicitly set permissions across a recompile, so every recompile needs the restore below.

**So treat permission restoration as a step that must be VERIFIED, never assumed:**

1. **Before the push, record what was set.** `vibe_coding_block_get_settings` lists each action
   with its `actionType`, `dataSourceId`, `permission` and `isDefaultVisibility`. Every action with
   `isDefaultVisibility: false` was set by someone, and the push will discard it.
2. Push the code.
3. **Re-apply** with `vibe_coding_block_set_action_visibility`. Address each action by `actionType`,
   plus `dataSourceId` when the block has several actions of that type. Never address one by its
   action id, because every compile issues new ids. Each update **replaces** that action's whole
   permission (`predefinedGroup`, plus `customGroups` and `recordCondition` where used), so send the
   complete intended state, not a delta. These rules come from the tool's own description
   (2026-10-01).
4. **Read the permissions back with `vibe_coding_block_get_settings` and confirm each one actually
   changed.** A successful-looking sequence is not evidence; the failure is an argument rejection, so
   the call errors rather than lying, but an agent that batches calls can easily miss which one failed.
5. If any action is still broader than intended (typically ADD_RECORD at `ALL_USERS`), **report it
   and let the builder decide.** Check the page's own VIEW permission first with
   `application_page_get_permissions`, because that is what sets the severity, and report the
   block's own Visibility with it (`vibe_coding_block_get_settings`): it gates the block's reads
   and sets ADD_RECORD's default (2026-10-05), but whether it refuses writes on its own is untested
   ([below](#what-the-server-enforces-on-a-blocks-data-endpoints)):
   - **Page VIEW is gated** (e.g. `LOGGED_IN_USERS`) — an anonymous visitor cannot load the page at
     all, so exploiting the open action means calling its endpoint directly, and the realistic worst
     case is junk records rather than data exposure or deletion. Housekeeping: worth fixing on the
     next Studio pass, not worth holding a release for.
   - **Page VIEW is `ALL_USERS`** — the action permission is the only gate known to hold on writes
     (the block's Visibility may also refuse them; untested). That is a genuine hole and deserves
     to be called one.

   Report page, block, action type, data source and current group; say which of the two cases applies;
   note that a human sets them on the block's Actions tab in Studio. Then stop — **do not unilaterally
   block the publish.** It is not your app, and the person whose app it is needs the finding and the
   severity, not a veto.

   One caveat worth stating: page visibility and action permissions are *separate* gates. Page VIEW
   **is** enforced on the block's datasource **records** endpoint (verified live 2026-09-18 — a
   viewer who cannot view the page gets a 403 whose message names "block/action visibility rules";
   see [below](#what-the-server-enforces-on-a-blocks-data-endpoints)). The *action* (write) endpoint
   refuses outsiders too: on 2026-10-05 a replayed PATCH from outside the block's group got 403
   ([hubspot.md](../datasources/hubspot.md#writing)). The block and its actions were both limited to
   that group, so which rule refused it is not known, and whether page VIEW alone gates writes is
   untested. So the reason to treat a gated page as low-severity is still the practical
   difficulty and low blast radius — and note that "gated to logged-in users" keeps out anonymous
   visitors only: any logged-in user can view that page, and therefore reach its endpoints. Say that
   plainly rather than implying the action is safe.

   **Calibration matters.** This guidance read "do not publish" in v2.5.1 and immediately fired at
   maximum severity on a logged-in-gated app where the real exposure was junk records. A warning that
   cannot distinguish housekeeping from a breach gets tuned out, and then it is worth nothing on the
   day it matters.

Do not improvise around a rejection. `vibe_coding_block_update_settings` is not a substitute: it writes
far more than one permission, and guessing its payload risks clobbering the block's data source
connections. Restoring an older block version is not a substitute either. It reverts the code you just
pushed, and per Softr a restore recompiles like any other save, so its Actions come back at the
defaults anyway.

Both edit paths recompile, so both reset Action permissions either way (Hard Constraint 21).

### What the server enforces on a block's data endpoints

*Verified live 2026-09-18 (Softr Database; draft preview, "Preview as" different users, requests
captured from the app iframe); the block-visibility row verified 2026-10-05 (HubSpot; preview link,
impersonated users, direct POSTs); the data-restriction row verified 2026-10-13 (Softr Database; the
same method); the probe shapes and the create-only guard verified 2026-10-15 (Softr Database; a
signed-in preview user, direct POSTs).* A block's data lives behind per-connection endpoints, and these
are the gates that actually exist on them. Which name sits in the path matters when you read a network
log or write a request guard:

- **In a block that declares `datasource.define`, reads use the define name** (HubSpot capture,
  2026-10-05; Softr Database capture, 2026-10-08). A list is
  `POST …/blocks/<blockId>/datasources/<name>/records`, and one record is
  `POST …/datasources/<name>/records/<recordId>`. A `*/datasources/*/records` pattern does not match
  the single-record read.
- **Writes do not use the name.** A create is `POST …/datasources/<uuid>/records-trigger/new`, and an
  update is `PATCH …/records-trigger/<recordId>`. The uuid differed between runs (in the HubSpot capture
  it changed on recompile), so key write guards and log filters on `records-trigger`, never on the name
  or the uuid.
- **One earlier capture is not explained by this.** A 2026-09-18 Softr Database capture recorded a
  read under the connection's id. That case (possibly a block without `datasource.define`) was not
  re-checked.

**Writing a probe** (Softr Database, 2026-10-15; direct requests as a signed-in preview user):

- **The body of a read** (the URL forms are above) has this shape; `filterCriteria` is optional:

  ```json
  {
    "options": { "timeZone": "<zone>", "userLocale": "<locale>" },
    "pageContext": null,
    "filterCriteria": {
      "filterConditionGroup": {
        "logicalOperator": "AND",
        "filterGroups": [
          {
            "logicalOperator": "AND",
            "filters": [
              { "subject": "<fieldId>", "type": "<type>", "operator": "<operator>", "value": "<value>" }
            ]
          }
        ]
      }
    },
    "pagingOption": { "offset": null, "count": 100 }
  }
  ```

- **Auth rides on cookies, with no `Authorization` header:** `jwtToken` (readable by script),
  `studioJwtToken` (HttpOnly), `previewVersion` and two redirection cookies. A `fetch` with
  `credentials: "omit"` therefore gets 403. `jwtToken` is a session credential, so a probe prints
  cookie names, never values.
- **A GET is not a read.** A GET on `…/records` or `…/records/<id>` returns 500 for everyone.
  `GET …/metadata` answers a signed-in session with the table id, name and primary field id and an
  empty field list, and answers 403 without credentials.
- **Every unauthenticated call gets the same 403 text**, "You cannot add or edit a record
  because…", even a read. It says nothing about which gate refused the call, and a logged-out 403
  does not prove the write guard.

The gates:

| Gate | Enforced server-side? |
|---|---|
| **Page VIEW permission** | **Yes.** A viewer who cannot view the page gets **403** ("block/action visibility rules…") from the block's datasource endpoint — crafting the request by hand does not get around it |
| **The block's Visibility** (`predefinedUserGroup` + `customUserGroupIds`; `vibe_coding_block_set_visibility`) | **Yes.** A viewer outside the block's group gets the same **403**, on list and by-id, even where the page lets them in. The body reads like a write error on a read: "You cannot add or edit a record because either the block/action visibility rules, user group conditions, or the user/record data in the datasource has changed." Per block: the same table on an ungated block stays open. Five code pushes left the setting intact |
| **The connection's Source conditions** (Source tab / `vibe_coding_block_set_data_source_record_filters`) | **Yes — one of the two server-side ROW gates** (the other is the next row). A by-id request for a record the condition excludes answers differently per backend: **HTTP 200 with an empty body** on Softr Database (2026-09-18), **404** on HubSpot (2026-10-05). Treat both as "not found". A condition that matches nothing also closes a create-only connection's list: [below](#a-create-only-connection-on-a-public-block) |
| **The app's data restrictions** (Studio → Users → Data Restrictions / `application_set_data_restriction`) | **Yes — the other ROW gate, app-wide per table.** A VIEW `ALLOW_ONLY` rule matching the owner's email to `{USER:::EMAIL}` cut an unfiltered block's list to each user's own row (`total` 1), and a by-id request for another user's record returned **HTTP 200 with an empty body**, as above. See [Data restrictions](#data-restrictions) |
| A `where` filter in the block's code | No — it is a request parameter the caller controls. It can also **fail open**: on 2026-09-19 (Softr Database) a request filter on a field that was not in the connection's read-select union was silently ignored, with no error, and the query returned everything. Confirm the filtered field is selected on the connection and prove the `where` narrows the result (compare counts with and without it); see [reading.md](../datasources/reading.md#filters-fail-open). A `where` naming an alias missing from its own hook's `select` fails the other way and crashes the block (Hard Constraint 29) |
| Which fields the block *renders*, a second / conditional `q.select`, `enabled: false` on `useRecords` | No — the endpoint returns the union of the connection's read selects to anyone allowed to call it (see [multi-datasource.md](../datasources/multi-datasource.md#one-connection--one-read-payload-the-union-of-its-selects)) |

The consequence to design around: **on a page any logged-in user may view, every datasource
connected to its ungated blocks is readable by any logged-in user who crafts the request** — all rows the
Source conditions allow, all fields the block's read selects name. A per-record access check in
React ("is this viewer a party to this record?") shapes the UI; it is not access control. When rows
must be private per user, put it in the Source conditions (e.g. a logged-in-user condition; see
[below](#logged-in-user-values-in-source-conditions) for the two forms known to work) or on a
page only the right group can view. A [data restriction](#data-restrictions) on the table does it
app-wide, for the groups it binds. When a field must be private, a second connection of the table
keeps it out of every ordinary browser's payload — but not away from a crafted request by someone
who may view the page; for that it has to live on a page (or in a group-gated block) the viewer
cannot see. Conversely, a block gated to a staff group may read unfiltered connections for a staff
view: on 2026-10-05 group members got all 41 deals and 16 tickets, and everyone else got 403, with
the page VIEW permission at `LOGGED_IN_USERS` throughout.

This is also what makes the open-`ADD_RECORD` finding above severity-dependent on the page's VIEW
permission rather than uniformly critical.

**Saves carry the page URL.** Every save body holds `context.pageURL` and `context.URLParameter`. A
value a block keeps in the URL, such as a `?q=` search holding client names, therefore goes to Softr's
server with every save on that page (seen on a blocked save, 2026-10-08). Decide on purpose whether
such a value may sit in the URL, and record the decision.

#### A create-only connection on a public block

*Seen 2026-10-15 on Softr Database, on one block: a signed-in preview user, the same direct POST before and after the guard, and a second session that redid the probes.* The block probed was a public application form. It connects its table for the write alone, selects no fields, and a fresh load sent no read at all: the create was its only request. Its records endpoint still answered. A signed-in session that POSTed to it got the table's row count as `total` and the record ids, with `fields: {}`. So any valid session could read how many rows the table holds and every record id, though no values, because the block selects none. Filters on fields the block does not select, and the body keys `select`, `fields` and `fieldIds`, were all ignored, so no value could be read or tested one at a time.

The probe ran as a signed-in user while the page was still logged-in-only. What a logged-out visitor gets on the public page was not tested (see [Logged out](qa-playbook.md#logged-out)), and a sign-up or a check-in block was not probed either. The shape is the same as the union finding in [One connection = one read payload](../datasources/multi-datasource.md#one-connection--one-read-payload-the-union-of-its-selects), and [Proving a read guard](qa-playbook.md#proving-a-read-guard) is the order to prove a guard in.

**As a precaution, assume the records endpoint of every create-only connection answers, and make it answer with nothing.** Close it with a Source record filter that matches nothing:

- Call `vibe_coding_block_set_data_source_record_filters` for that data source with AND and one expression: a field IS a sentinel value no record holds, a string such as `__never_matches__`. Softr accepted it at the first try.
- Afterwards the signed-in read returned `total 0` and no items, as did all ten filter and body-key variants, and none of the client filters tried could undo it (the field IS_NOT the sentinel, and an OR of other values; two were tried).
- **It is enforced per block and per data source entry.** Two other blocks reading the same table still returned its rows, so every block that reads that table for a public page needs its own guard.
- It touches no code. It leaves the `ADD_RECORD` action as it was and does not stop the create.
- **The cost:** the block can never read back its own row. A version that must show a submission needs another route; the guard stays.
- **A filter change creates no version** and does not move the preview's `&version=` number, so read it back with `vibe_coding_block_get_settings` (`dataSources[].condition`). Like any draft change it goes live only with the next app publish.

#### Logged-in-user values in Source conditions

*The email token was verified on Softr Database in a production project: set in Studio's Source
tab and read back with `vibe_coding_block_get_settings` on 2026-09-01, then set over MCP and checked
against the records endpoint's totals as different users on 2026-09-18. The user-field token was
verified on HubSpot on 2026-10-05, the same way.* There are two forms, and **their braces differ**:

- **The email: `{USER:::EMAIL}`, with braces, only as the ENTIRE value** of an expression, e.g.
  `{ "subject": { "field": "<fieldId>", "type": "TEXT" }, "operator": "CONTAINS", "value": ["{USER:::EMAIL}"] }`.
  Softr substitutes it as a whole-value token, not by string interpolation. The embedded form
  `",{USER:::EMAIL},"` returned total 0 for every user, including users who should have matched.
- **A users-table field: `USER:::<user field id>`, with NO braces, as the entire value** (verified
  2026-10-05 on HubSpot). `associations.company IS_ONE_OF ["USER:::associations.company"]` on a
  deals connection gave each user only their own companies' deals. Studio stores a picked user
  field in this form (Leo set it in the Source tab, and it read back that way), and the same form
  works when written with `vibe_coding_block_set_data_source_record_filters`.
  **It fails closed:** a user whose field is empty, or who has no record in the users' data source,
  gets 0 rows, and a by-id request for a record outside the condition returns 404 (on HubSpot;
  Softr Database answers HTTP 200 with an empty body).
- **Do not confuse it with the user-group syntax.** A user group's condition names the user field
  as its **subject**, `USER:<field id>`: one colon, no braces (verified 2026-10-07, see
  [Condition-based user groups](#condition-based-user-groups)). A Source condition names it in the
  **value**, `USER:::<field id>`: three colons. The user-group form returned HTTP 400 in a Source
  condition (below); the Source-condition form has not been tried in a user group.
- **Use AND between rules.** With one rule OR and AND behave the same, but a second rule added
  under OR widens access (2026-10-05).
- **The braced user-field spellings fail.** On 2026-09-18, on Softr Database, eleven spellings were
  tried, including `{USER:::<fieldId>}`, `{USER:<fieldId>}` and `{USER:::FIELD:<fieldId>}`. Each
  silently matched nothing. All eleven had braces, so the braceless form is untested on Softr
  Database, not disproved. A subject of `USER:<fieldId>`, the syntax user-group rules use, returned
  HTTP 400 "Field not found": the user field goes in the value, never the subject. No token that
  tests whether the user is in a group has been found.
- Studio's conditional-filter UI offers the logged-in user's Email and Email-Domain, plus every
  users-table field once users sync from a data source (documented). For a value not listed here,
  pick it in a block's Source tab, save, and read `dataSources[].condition` back with
  `vibe_coding_block_get_settings`. That is how the user-field form was found.
- **CONTAINS against a list of emails has a substring trap:** `bob@x.com` matches a field holding
  `jbob@x.com`. Prefer IS against a single-email field, and remember that an EMAIL-typed field can still hold a list ([../datasources/softr-database.md](../datasources/softr-database.md#gotchas)). If a record must hold several emails, the
  delimiter trick the embedded form was meant to provide does not work, so accept the trap or
  split the data.
- When a row gate must follow something other than the user's email (a company, a team), compare
  the record's field with the user's own field through `USER:::<user field id>`. Where that form is
  untested (Softr Database so far), store an email on the record and compare it with
  `{USER:::EMAIL}`. Staff who need every row get a group-gated block with unfiltered connections
  ([above](#what-the-server-enforces-on-a-blocks-data-endpoints)), not a wider condition.
- **A Softr Database recipe for "everyone named on the record, plus staff"** (verified 2026-09-18
  in a production app):
  - `CONTAINS` is a case-insensitive **substring** test. It works against a FORMULA text field and
    against a LOOKUP of one (subject `type: "TEXT"`). So a formula that joins every email on the
    record (lower-cased, comma-delimited) gates rows with `<formula> CONTAINS {USER:::EMAIL}`,
    substring trap included (above).
  - Related tables follow the parent through a LOOKUP of that formula, with the same condition on
    the lookup.
  - A LOOKUP that brings an email over a link field works with `IS_ONE_OF {USER:::EMAIL}`.
  - There is no group token, so a **constant** formula listing the staff emails stands in for one:
    `<access formula> CONTAINS {USER:::EMAIL}` OR `<staff formula> CONTAINS {USER:::EMAIL}`. This is
    the OR widening warned about above, chosen on purpose. A staff-only connection carries the
    second rule alone. Adding a staff member then takes two edits: the user group and the formula.
  - The MCP cannot edit a formula after creation, so the staff list is changed in Studio.
  - `vibe_coding_block_set_data_source_record_filters` takes one flat level: the rules joined by a
    single AND or a single OR, no nested groups.

For HubSpot specifics (association-based scoping, owner fields), see
[../datasources/hubspot.md](../datasources/hubspot.md#row-scoping--who-sees-which-records).

## Adopting Studio-AI-generated code

When you pull a Studio-AI-generated block via `vibe_coding_block_get_code` to adopt into a project repo as source of truth: its output renders fine but ships with predictable defects. **Functional patterns in Studio output are platform-support evidence** (it surfaces undocumented capabilities before the docs do — see SKILL.md's "Platform truth sources"); **its code hygiene is not a pattern to imitate.** Cleanup pass before committing:

- **Run a formatter** — Studio output ships inconsistent indentation (observed: statements at column 0 inside a 4-space-indented component).
- **Hoist and consolidate brand hexes** into module-scope constants; flag near-duplicate hexes as probable unintended drift (observed: `#AE5E3D` vs `#B4603D` for one terracotta in a single block).
- **Fix React keys on settings-array loops** — Studio emits `key={item.label}`; use `key={index}` (see [anti-patterns.md](anti-patterns.md#editable-settings)).
- **Add the guards Studio omits** — conditional render for empty media settings, `whitespace-pre-line` on long-text settings, mobile nav for block-owned headers, `aria-hidden` on decorative glyphs.
- **Rewrite absolute self-domain URLs relative** (`https://<app>.softr.app/#x` → `/#x`) — observed as a configured setting value on a Studio-generated hero, 2026-08-31.

This is distinct from SKILL.md's no-churn rule: cleaning up a block you're ADOPTING into the repo is required; modernizing a deployed working block's syntax is still churn — don't do that.

## Vibe coding gotchas (official)

From the official MCP docs — these hold for MCP-driven and Studio-driven edits alike:

- **A broken block can't be saved.** Code is validated before storage; on failure the block keeps its last working state and nothing is lost.
- **A version is a snapshot of the whole block** — code, settings, visibility, AND data source connections. Setting-only changes don't create a version.
- **Rolling back reverts more than the code.** Restoring a version also restores settings, visibility, and data source connections as they were at that point. Action permissions are the exception: per Softr (2026-10-01) a restore recompiles, so the restored block's Actions come back at the default permissions, not as they were.
- **Changing the code resets action permissions.** Any code change rebuilds the block's record actions at default visibility — restrictions to user groups must be re-applied. (This is Hard Constraint 21 in SKILL.md, now officially documented: tighten Action permissions only after the LAST redeploy.) The defaults: ADD_RECORD follows the block's own visibility, while UPDATE_RECORD and DELETE_RECORD are reset to logged-in users (per Softr, 2026-10-01).
- **A block with an unconnected data source saves without complaint**, then errors when the page loads. If a freshly created block looks broken but the code seems right, check its data source connection first.

Ours, not from the docs: **Source conditions and Action permissions are not versioned.** The version
history cannot date a change to either (noted 2026-09-10). Whether restoring a version brings back an
older condition we have not tested. What a code push does and does not reset is in
[Verifying a push](#verifying-a-push--the-deployed-source-is-the-only-proof).

## Application management tools

The Applications area goes well beyond reads (roster as delivered 2026-10-01; behavior not individually exercised unless stated):

| Group | Tools |
|---|---|
| Apps | `application_list`, `application_get`, `application_create` (create a whole app via MCP), `application_set_name`, `application_set_subdomain`, `application_set_domain`, `application_set_login`, `application_configure_sign_up`, `application_configure_email_sender`, `application_configure_user_sessions` (login length and inactivity timeout; in the roster of 2026-10-23). `application_update_data_source` and `application_update_pwa_settings` (both in the roster of 2026-10-01) are not in the roster of 2026-10-23 |
| App users and groups | `application_list_users`, `application_add_user`, `application_remove_user`, `application_set_user_activation`, `application_list_user_groups`, `application_create_user_group`, `application_update_user_group`, `application_delete_user_group`, `application_create_user_connection`, `application_get_user_connection`, `application_remove_user_connection` |
| Pages / blocks / permissions | `application_page_list`, `application_page_get`, `application_page_create`, `application_page_get_block`, `application_page_get_permissions`, `application_page_set_permissions` (the page's VIEW only), `application_page_delete`, `application_get_access_overview` (user groups plus counts of redirections and data restrictions) |
| Navigation | `application_navigation_list`, `application_navigation_get`, `application_navigation_create`, `application_navigation_rename`, `application_navigation_delete`, `application_navigation_set_items`, `application_navigation_set_layout`, `application_navigation_update_settings`, `application_list_icons`, `application_page_set_navigation` (in the roster of 2026-10-23; see [Navigation](#navigation-menus-and-their-items)) |
| Data restrictions | `application_list_data_restrictions`, `application_set_data_restriction`, `application_delete_data_restriction` (in the roster of 2026-10-13; see [Data restrictions](#data-restrictions)) |
| Publish / preview | `application_preview`, `application_publish` |
| Workspace | `workspace_list`, `workspace_list_email_senders`, `workspace_verify_email_sender` (in the roster of 2026-10-23). `get_workspace_integrations` has been missing since the roster of 2026-10-06; `integration_list` covers it ([integrations drill-down](#browsing-integrations-external-data-sources) below) |
| Feedback to Softr | `send_feedback` (in the roster of 2026-10-23, in place of `report_missing_capability`; see [Sending feedback to Softr](#sending-feedback-to-softr)) |

**Email senders, as the MCP shows them** (read 2026-09-10 and 2026-09-18): `workspace_list_email_senders` lists each workspace sender with a `confirmed` flag, and an address that was added but never verified reads `confirmed: false`. `application_get` showed the app's own sender as `<subdomain>@softr.app`. In a workflow, a `SOFTR_SEND_EMAIL` node chooses its sender through the optional `emailSenderSignatureId` input. Before publishing a workflow that must send from a particular address, check that the address is in the list and confirmed. What a send costs, and where it fails, is under [Sending email from a workflow](#sending-email-from-a-workflow) (2026-12-14).

*Per the tools' descriptions (roster of 2026-10-23), not exercised:* a sender has two states. `confirmed` says whether the confirmation link sent to its mailbox was clicked; until it is, apps keep sending from the default Softr address. `domainVerified` says whether the sender domain's DKIM (TXT) and Return-Path (CNAME) records are in place; without them mail already goes out from the custom address, but receiving servers trust it less and may file it as spam or reject it. `workspace_list_email_senders`, `application_get` (its `emailSender`) and `application_configure_email_sender` report both, with the `dnsRecords` to add (type, host relative to `zone`, value, and `fqdn` for DNS providers that want the full name), but as last checked, so they can be out of date. `workspace_verify_email_sender` (`workspaceId` and the sender's `signatureId`) checks again with Softr's email provider. Call it only after the person says the records are added, and do not loop on it: DNS changes can take up to 24 hours, and a check made before a record existed can stay cached as failing for a while.

**Session length** (per the tool's description, roster of 2026-10-23, not exercised): `application_configure_user_sessions` sets `sessionExpiration` (`24_HOURS`, `7_DAYS`, `30_DAYS` or `90_DAYS`, the default) and `inactivityTimeout` (`5_MINUTES` to `3_HOURS`, or `NEVER`, the default). Pass at least one; the other keeps its value. `application_get` reads both under `userSessions` (null for an app without login). Values other than the defaults need a paid plan with advanced security, and on other plans the call fails with a payment-required error. Shorter values make users sign in more often, so agree them with the person first.

**Three setup facts from an app build** (2026-10-05 to 07):

- **A plan caps its custom user groups, so check the cap before designing roles.** The app's public config, `window.application_context` on its `/login` page, carried `numberOfCustomUserGroups` (3 on that plan) and `signUpSettings.policy`. It is a read-only check and needs no login. The cap forced a late redesign from four groups to three. On a plan with none, `application_create_user_group` was refused: "Custom user groups are not included in your plan. Upgrade to create them." (2026-10-13)
- **A new app comes with a default test user** (`testuser@example.com`, seen in the one app we created) in no group. Deactivate it before go-live, or keep it as the no-group test account. An app made with `application_create` on 2026-10-13 had none: `application_list_users` listed only the two users we added.
- **After a subdomain change, the old address returns 404 with no redirect**, so every old link is dead. Re-read `application_get` afterwards for the app's email sender, which showed the subdomain-based address before the change. Whether the sender follows the change was not checked.

**A row in the app's Softr Database Users table is an app user** (verified live 2026-12-11). A Users
row with an Email becomes an app user at once, with status `NOT_INVITED`, in the user group of its
Role, and nobody is emailed. Deleting the Users row does not remove the user: it only deactivates it
(status `DEACTIVATED`, groups removed). `application_remove_user` removes it. So a workflow or a block
that adds a Users row adds an app user, and a test row with an email leaves a deactivated user behind
until `application_remove_user` clears it ([qa-playbook.md](qa-playbook.md#live-write-pass-with-a-read-only-checker)).
Compare `application_add_user`, which makes a `NOT_INVITED` user in no group (in the Studio-only list
below).

Combined with the database tools (`database_create` / `database_create_table` / `database_create_field`) and `vibe_coding_block_create` + `application_publish`, the tool set for scaffolding a full app end to end now exists. (Existence-verified only — that pipeline hasn't been run live; treat the first full scaffold as an experiment, not a routine.)

**Etiquette from the server's own instructions:** after changing a block, link the page as `https://studio.softr.io/applications/{applicationId}/pages/{pageId}`; offer `application_preview` or `application_publish`, but **only publish when the user asks**.

> **application_preview links are auth tokens.** Per the server's own instructions, a preview link **signs its opener in as the user who requested it** and lasts about a day. Give it only to that user, and mint a fresh one with another `application_preview` call rather than re-sending an old link. Never paste a preview link into a shared channel.
>
> **The `&version=<n>` in a preview link is an app-level number, not a block version, and it does not prove which code is served.** By Softr's design a link keeps serving the version it was minted for, but in one app every freshly minted link read the same `&version=153` for about 16 hours, across dozens of block pushes and two app publishes, and each link served the newest block build (QA pass, 2026-10-07 to 08). Prove what is served by the script's build id, as in [the `versionId` note](#verifying-a-push--the-deployed-source-is-the-only-proof). After every push, still mint a new link (or press the preview's `#refresh-button`) before you check anything. Whether a link minted *before* a push keeps serving the old build was not re-tested.

**Reading pages and blocks:**

- `application_page_get` lists a page's blocks **in page order, with no `order` field**. That field
  was always `null` and was removed on 2026-10-01 (verified live that day; the tool's description
  still mentions it). For a block nested in a column or tab container, the container's slots set its
  position, not its place in the list. The list is not visual order where shared blocks are involved
  either: it showed the shared navigation header block after the page's content on every page except
  Home, in two apps (2026-10-05 to 08).
- **Where a block created over MCP lands is not predictable.** Earlier notes had a created block at
  the bottom of the page. On 2026-10-15 one create put the block first among the page's content
  blocks, above the existing one, and the tool's own description says it inserts the block right
  after any header or navigation blocks. Do not assume either: state the wanted position in the
  task, and read the page back with `application_page_get` after the create. No tool places or
  reorders blocks yet (Softr has said placement will come later), so a human drags a misplaced
  block into place in Studio. Say so when you hand the block over.
- **Studio-only jobs, with no MCP tool** (checked against the roster of 2026-10-23):
  - setting a page's EDIT permission (`application_page_set_permissions` sets the VIEW permission
    only, see [Pages: permissions and deleting](#pages-permissions-and-deleting)). A page made with
    `application_page_create` starts at VIEW = logged-in users, the app's default (seen 2026-10-05,
    2026-10-09 and 2026-10-22 to 23), and EDIT = all users (seen 2026-10-15 and 2026-10-22 to 23).
    Since 2026-10-23 the VIEW half is an MCP call: a public page is
    `application_page_set_permissions` with `ALL_USERS` (or `NON_LOGGED_IN_USERS`), read back with
    `application_page_get_permissions`; keep the block's own Visibility on the same group, and do not
    call a public form live-tested until it has been reached logged out;
  - setting a page's title: `application_page_create` takes a name and a path,
    `application_page_list` reads the title, and no tool sets it (2026-10-23);
  - the Pages panel's folders and nesting (a page deleted with `application_page_delete` moves its subpages up one level, but no tool nests or moves a page): per `application_page_create`'s description a new page
    lands at the top level and the tool does not control nesting or order, and no other tool in the
    roster places a page;
  - Page Rules, which are not readable either (`application_get_access_overview` gives only counts of redirections);
  - inviting an app user: `application_add_user` creates the user with status `NOT_INVITED`, in no
    group, and sends nothing (read back on four users, verified live 2026-10-19). No tool in the
    roster of that day is named for inviting, and neither user tool's description mentions it;
    `application_set_user_activation` only activates or deactivates. Its `active: true` means "not deactivated", not "able to sign in" (per the tool's
    description): NOT_INVITED, INVITED and PENDING_VERIFICATION all read `active: true` and none has
    signed in, so go by `status` and never tell the person an added user can sign in. The invite
    itself is a Studio step (Users); that was not exercised;
  - renaming a block (a block deployed into a new page's placeholder keeps the title "Vibe coding block");
  - the app's Custom Code and theme (the navigation bars' colour variant, size and roundness are
    navigation settings, set with `application_navigation_update_settings`).

  Navigation used to be on this list. Since the roster of 2026-10-23 a nav item for a new page, the
  items of any menu, the menu's layout and which menu a page shows all go over MCP:
  [Navigation](#navigation-menus-and-their-items). What a nav button can open, and how to open a
  block from one: [modal-pages.md](modal-pages.md).
- **Before a human deletes a user group, prove it unused.** First by id over MCP: block visibility,
  action permissions, page permissions, data restrictions (`application_list_data_restrictions`;
  per its description, a restriction whose group was deleted keeps the id, reads with a `null` group
  name and applies to nobody) and nav item visibility (`application_navigation_get` on every
  navigation in `application_navigation_list`, items inside categories included, plus the buttons
  and the user menu). Then in Studio, where the MCP cannot see: Page Rules rows. A group that came
  back clean on both was deleted by hand (2026-10-07, when nav item visibility was still read in
  Studio).
- **Timestamps are UTC with a `Z`.** Since 2026-10-01, timestamps such as `publishedAt` or a
  version's `createdAt` are ISO-8601 UTC with millisecond precision, studio-side and tables-side
  alike (per Softr; verified on `vibe_coding_block_list_versions` that day). Before then, studio-side timestamps came back with
  no zone designator and nine fractional digits (`2026-09-09T22:34:11.157881061`). They were UTC, so
  read any older logged value as UTC, never as local time.

### Pages: permissions and deleting

`application_page_set_permissions` and `application_page_delete` joined the roster on 2026-10-23
(Softr announced them the same day). Both were exercised that day on a throwaway app in Leo's own
workspace; what was seen is marked, the rest is from the tools' descriptions.

**`application_page_set_permissions`** sets a page's VIEW permission ("Who can view" in Studio) and
nothing else.

- Arguments: `applicationId`, `pageId`, and two optional ones, each left as it is when omitted:
  `predefinedUserGroup` (`ALL_USERS`, `LOGGED_IN_USERS` or `NON_LOGGED_IN_USERS`) and
  `customUserGroupIds` (CUSTOM groups only, valid only with `LOGGED_IN_USERS`; the list replaces the
  current one and `[]` removes the restriction).
- Seen: `ALL_USERS` and `NON_LOGGED_IN_USERS` were set on two new pages and read back by
  `application_page_get_permissions` (an array with an EDIT row and a VIEW row). The result is
  `{ permission: "VIEW", userGroups: { predefinedUserGroupType, customUserGroupIds, ... } }`. EDIT stayed
  at `ALL_USERS`: the tool has no EDIT, ADD or DELETE.
- Seen, refused with `BAD_REQUEST` and a message that names the fix: a custom group id on a page that
  is not `LOGGED_IN_USERS` ("Set predefinedUserGroup to LOGGED_IN_USERS in the same request"), an
  unknown value (`EVERYONE`; the message lists the three valid ones), a call with neither argument,
  an unknown group id ("No custom user groups are defined for this application"), and a utility page
  (`LOG_IN`: "Only regular pages have a view permission that can be changed").
- Not exercised: setting a real custom group. `application_create_user_group` is refused on that
  workspace's plan ("Custom user groups are not included in your plan"), so the group path is from the
  description only.
- Seen: a nav item added with `application_navigation_set_items` for a page set to
  `NON_LOGGED_IN_USERS` came back with the same visibility, so an item takes its page's VIEW group when
  it is created. Whether it follows later changes was not checked; read the item back and set its
  visibility yourself.
- Turning end-user login off (`application_set_login`) does not touch this setting: a page left at
  `LOGGED_IN_USERS` then opens for nobody, so set `ALL_USERS` on every page of a public app (per the
  description).
- Like every page change, it goes live on `application_publish`; a Studio tab that is already open
  shows the old setting until it is reloaded.

**`application_page_delete`** deletes a page for good. No MCP tool restores it, so confirm with the
person unless they already named this page.

- Arguments: `applicationId`, `pageId`, and `deleteSubpages` (default `false`: nested pages are kept
  and move up one level). Result: `{ applicationId, page, deletedSubpageIds, keptSubpageIds }`.
- Seen: two new pages deleted; `application_page_get` then answers `NOT_FOUND`, and a second delete
  also answers `NOT_FOUND`. The home page (`/`) and the `LOG_IN` page were refused with `BAD_REQUEST`
  ("which cannot be deleted"). The same holds for the other utility pages, per the description
  (a copy can be deleted).
- Seen: **a nav item for the deleted page is left behind as a dead link.** After the delete the
  navigation still held the item; its `pageId` was gone and it carried `destination: "/pd-probe-b"` (the
  old path), and the page had dropped out of the navigation's `pageIds`. Read the navigation with
  `application_navigation_get` after every delete and remove such items with
  `application_navigation_set_items`, sending the items to keep as `{ id }` (the dead one left out). Do
  the same for a link inside a block that points at the path.
- Not exercised: `deleteSubpages` and a page with subpages (no MCP tool can nest a page), and what a
  live app serves before and after a publish. Per the description, the deletion does not go live until
  `application_publish`.
- A deleted page's blocks go with it ("no tool brings the page or its blocks back"); a table the blocks
  read is not touched (not checked).

### Navigation (menus and their items)

*`application_navigation_set_items` exercised on 2026-10-23 on a client app. The other lines are
per the tools' descriptions (roster of 2026-10-23) and were not exercised.*

**The model.** An app can have several navigations (menus), and each page shows at most one of
them, or none. `application_navigation_list` comes first: it gives each navigation's id, title,
desktop and mobile layout, and the `pageIds` showing it. A page in no list shows no navigation.
Which entries a user sees is set per item, so one navigation can serve every group. Only apps on
Softr's current page builder have this navigation; per its description, `application_navigation_create`
refuses a legacy app with 400.

**Reading a menu.** `application_navigation_get` returns the two slots, `primary` and `secondary`
(trees), the action `buttons`, the `userMenu` (the avatar menu), the display `settings` and a
`version`. Each item has an id, a type and a title:

- a **LINK** has an action: `OPEN_PAGE` with a `pageId`, `OPEN_URL` with a `url`, or `SIGN_OUT`
  (Softr-managed, cannot be removed). It reports `openIn` (`SELF`, `TAB` or `MODAL`, with
  `modalSize` and `modalType`). The descriptions name no Scroll to action; how a Scroll to item made
  in Studio reads back was not seen;
- a **CATEGORY** is a sub-menu holding `children`, with its `subMenuStyle` and `showIcons`;
- every item carries its `visibility` (user groups and devices);
- a page link that shows a `destination` instead of a `pageId` points at a path no page has any
  more: re-point it with `application_navigation_set_items`.

`version` identifies this state of the navigation, a hash such as `c2689b36b0245861`, and
`application_navigation_set_items` needs it. It is not the navigation block's package version
(5.0.x) that [modal-pages.md](modal-pages.md#what-softr-renders) talks about.

**Where the slots show** depends on the layout. Desktop `top` puts both slots in the top bar, `side`
both in the sidebar, and only `top_and_side` splits them (primary in the top bar, secondary in the
sidebar). Mobile `top` puts both in the top bar's menu, `bottom` both in a bottom tab bar (4-5
items, the rest under More), and `top_and_bottom` splits them the same way. `hasSecondarySlot: false`
means nothing can go in the secondary slot. `application_navigation_set_layout` changes the layout
for the devices given.

**Adding or changing items: `application_navigation_set_items`** (verified live 2026-10-23). Two
new page links went into the secondary slot of a navigation: "Requests" (icon `inbox-01`, visible
to Administrator and Office Manager) and "Fundraising" (icon `coins-stacked-01`, visible to
Administrator). The 12 existing items were sent as `{ id }` only, and on read-back each kept its
icon, label, target and user-group visibility (navigation version `c2689b36b0245861`). The rules,
from the description:

- **Each list you send replaces that list, and an item left out of every list you send is
  removed**, a category with everything in it. So read the menu with `application_navigation_get`
  first and send every item you keep. A list you leave out (`buttons`, say) is not touched.
- **An existing item needs only its id**, plus any field to change; it is moved to where it sits in
  the list and keeps everything else. That is how the 12 items above kept their icons and
  visibility.
- **A new item has no id**, for example
  `{ "type": "LINK", "action": "OPEN_PAGE", "pageId": "<page id>", "title": "Orders", "icon": "receipt" }`.
  An `OPEN_URL` link's `url` takes `http(s)`, `mailto`, `tel`, `sms`, a domain, or a path starting
  with `/` or `#`. A category is `{ "type": "CATEGORY", "title": "Admin", "children": [ … ] }`;
  categories nest at most 3 levels deep, and links one level deeper.
- **Pass `expectedVersion`**, the `version` you read. If the menu changed since, the call is refused
  with 409: read it again and resend.
- **Icons come from `application_list_icons`** (kebab-case Untitled UI names such as `home-01`). Any
  other name becomes `link-01`, or `folder` on a category. Call it once and reuse the list.
- **Visibility:** `{ "predefinedUserGroup": "LOGGED_IN_USERS", "customUserGroupIds": ["<group id>"], "devices": ["laptop", "mobile"] }`.
  Custom group ids (from `application_list_user_groups`) apply only with `LOGGED_IN_USERS`, and `[]`
  clears them; only the visibility fields given change. A new page link starts out visible to the
  same groups as its page, and re-pointing a link resets that, so set the groups on the item
  yourself when they matter.
- **An item's type and action cannot change.** To turn a page link into a URL link, or a link into
  a category, leave it out and add the replacement without an id.
- **Sign-out links and items marked `deletable: false` stay** even when left out, at the end of
  their list.
- **Any invalid item fails the whole call** and changes nothing; the error says what to fix. The
  call returns the whole navigation and the ids of the items created.

After the call, read the navigation back with `application_navigation_get` and compare every
item's title, icon, target and visibility with the copy you read first, as for a block push.

**Hiding an item is not access control.** Visibility only hides the menu entry: who may open the
page is the page's own VIEW permission, set with `application_page_set_permissions`
([Pages: permissions and deleting](#pages-permissions-and-deleting)). A page left out of every menu is still
reachable by its URL.

**The other navigation tools** (per their descriptions, not exercised):

- `application_navigation_create` adds a navigation beside the others. Its `primary`, `secondary`,
  `buttons` and `userMenu` take items without ids, shaped as for `set_items`. With `pageIds`, those
  pages move to it (a page shows one); without them it is on no page, except an app's first
  navigation, which goes on every page. Either way it becomes the navigation that new blank pages
  get. `title` names it in Studio's navigation picker only.
- `application_page_set_navigation` chooses which navigation a page shows, replacing the one it had;
  with no `navigationId` the page shows none. The onboarding page cannot show one.
- `application_navigation_rename` renames it (builders see the title, app users never do).
- `application_navigation_update_settings` changes display settings: slot section titles, the user
  menu on or off, the logo variant and position, how links and buttons show, where the in-app
  notification inbox sits, and the bars' colour variant, size and roundness per device. Each setting
  given replaces its value, and one the navigation does not list in `settings` is refused. Do not
  set the mobile notifications variant to `STANDALONE_ICON` while the mobile layout is `bottom`: the
  inbox would not show on mobile.
- `application_navigation_delete` deletes a navigation and all its items, leaves every page that
  showed it with none, and cannot be undone. Confirm with the person first; to move pages to another
  navigation, use `application_page_set_navigation` instead.

### Sending feedback to Softr

*Per the tool's description (roster of 2026-10-23); not exercised.* `send_feedback` records a short
note for Softr's product team. It replaced `report_missing_capability` (roster of 2026-10-13), which
covered only the first of its four types:

- `MISSING_CAPABILITY` (the default): the user asked for something no tool can do (a missing tool,
  a missing option on a tool, or information no tool returns), whether or not Studio offers it.
  Check the available tools first. Unlike the old tool's description, this one does not rule out
  what the user can do in Studio.
- `BUG_REPORT`: a tool did something other than its description says, or failed in a way that
  changing the arguments could not fix. Not for an error you can correct and retry, or a missing
  permission. Pass `toolName`.
- `UNCLEAR_DOCS`: a tool did what its description says, but the description (or a docs tool's
  output) left out or contradicted what you needed, so you had to guess or retry. Pass `toolName`.
- `OTHER`: anything else the user asks to pass on. Show the person the exact text first and send
  only the text they approved.

It takes `description` (required, at most 500 characters), `type`, `attemptedTask` (at most 500),
`toolName`, and the `workspaceId` or `applicationId` when known. It grants nothing and fixes
nothing in the conversation. Write the note in your own words and leave out personal data and record
contents. Every call goes to Softr, so treat it like a message sent for the user, whatever the type:
offer it, and send it only when they agree.

### Condition-based user groups

*Verified 2026-10-07 on Softr Database, with users synced from a Softr Database table and the user
connection's field reference key set to `id`. The HubSpot version (2026-10-05) is in
[../datasources/hubspot.md](../datasources/hubspot.md#user-sync).*

- **`application_update_user_group` sets a group's condition.** It returned the condition exactly as
  sent. This one, on a "Volunteer" group, tests two single-line text fields of the users table:

  ```json
  {
    "logicalOperator": "AND",
    "expressions": [
      { "subject": { "field": "USER:YB2ot", "type": "TEXT" }, "operator": "IS_NOT_EMPTY", "value": [] },
      { "subject": { "field": "USER:uo0TW", "type": "TEXT" }, "operator": "IS", "value": ["Active"] }
    ]
  }
  ```

- **The subject is `USER:<field id>`: one colon, no braces.** A block's Source condition uses a
  different form, `USER:::<field id>` with three colons, and puts it in the value
  ([Logged-in-user values in Source conditions](#logged-in-user-values-in-source-conditions)). Do not
  copy one into the other.
- **`application_list_users` does not show condition-based membership.** Right after the update, the
  one user whose record matched (login email set, status Active) still listed `userGroups: []`. The
  tool shows only manual memberships, such as a user added to Administrator through `userEmails`.
  Softr evaluates conditions at runtime, so an empty `userGroups` there is not evidence that a
  condition fails. HubSpot behaved the same way.
- **Check membership by running the app as that user** and reading the groups the app gives them
  ([how](#testing-as-any-app-user-without-logins--the-preview-as-switcher), below).
- **After any group change, in Studio or over MCP, read the groups back with
  `application_list_user_groups`.** A group left in condition mode with nothing filled in reads back as
  a condition holding one blank rule (no field, no operator). What that rule matches is unverified, so
  switch the group to a manual list before anyone relies on it. A read-back found this on a group
  that was meant to be manual (2026-10-07).
- **Keep the top administrator group a manual list.** A condition on users-table fields hands
  membership to anyone who can edit those fields in the table, so they could promote themselves.

### Testing as any app user without logins — the "Preview as" switcher

*Verified live 2026-09-18.* The `application_preview` link does not open the app directly: it opens a
**toolbar shell** with a **"Preview as" user switcher**, and runs the draft app in an **iframe**
whose URL carries `?autoUser=true`. That is a complete role-testing rig — every user group, no
passwords, no test accounts to create:

- The switcher is a **Choices.js** select listing the app's users. Picking one raises a
  confirmation modal ("Ok, I understand"); after confirming, the app runs as that user, and the
  choice persists per browser.
- **With the Browser pane visible**, click through it like a person would.
- **With the pane hidden, drive it by script** in the shell page: dispatch `mouseover` then
  `mousedown` on `.choices__item--choice[data-value="<email>"]` (Choices.js acts on
  `mousedown`, not `click`), then click
  `#userConfirmationModal button.submit-btn`.
- **To see what a block really sends and receives**, set `iframe.src` to the page under test and
  wrap `iframe.contentWindow.fetch` immediately afterwards, recording each request body and
  response. This is how the union-of-selects, `pageContext: null` and `enabled: false` findings in
  [../datasources/](../datasources/) were established — read the wire, not the rendered UI.
- Blocks render in shadow roots inside that iframe: read the DOM through
  `iframe.contentDocument` and each block host's `shadowRoot`, not `document.querySelector`.
- **Switch user without the switcher** (verified 2026-10-05): on the preview link's origin,
  `fetch('/studio/impersonate/<softrUserId>')` makes the preview run as that user. The id is the
  user's Softr id from `application_list_users`. It works from a fresh preview link, so it needs no
  Studio session in the browser.
- **Read a user's groups from the app itself** (verified 2026-10-07, read-only). Mint a fresh
  `application_preview` link and open it, run the impersonate call above, reload the app iframe,
  then read `iframe.contentWindow.__softr_current_user.userGroups`.
  - The link carries `?show-toolbar=true`, so the top document is the toolbar shell and the app runs
    in `document.querySelector('iframe')` (the `#preview-iframe` of
    [browser-checks.md](browser-checks.md)). In the shell, `window.__softr_current_user` exists only
    in that iframe's `contentWindow`; the shell itself has no user globals.
  - **On a page URL opened directly on the preview origin, the app is the top window**, and
    `window.__softr_current_user` (email and groups) is readable there (verified 2026-10-08, for an
    administrator and a volunteer). That is the flow [browser-checks.md](browser-checks.md) uses.
  - To reload, set the iframe's `src` again with a fresh `t=<timestamp>` query parameter, after the
    impersonate call. On a direct page URL, reopen the page instead.
  - **Read the email and groups after every switch, before any role check.** The impersonate fetch
    returns 200 while the already-open page keeps the old user, until the page is reopened. A mistyped
    id returns 400 and the preview silently stays as the previous user, so a role check can run as
    the wrong person without any error (2026-10-08).
  - Observed group names: a user who matched the Volunteer condition above read
    `["Logged in users", "All users", "Volunteer"]`; a user with no login email read
    `["Logged in users", "All users"]`.
- **`window.__softr_current_user` carries only `name`, `email`, `avatar` and `userGroups`**
  (verified 2026-10-07). None of the users-table record's other fields were there, on a users table
  with notes, phone and emergency-contact fields. For a privacy review: syncing a users table does
  not by itself expose the record's other fields through this global. A block can still ask for
  them with `useCurrentUser({ properties })`
  ([../datasources/reading.md](../datasources/reading.md#current-user)).
- **Press the preview's own `#refresh-button` after a push.** An open preview kept serving the old
  block version until it was pressed (verified 2026-10-05). Minting a fresh link does too (see the
  version note above).

> **The preview is wired to the LIVE datasource.** Anything clicked there — a Save, a status
> change, a form submit — writes real records, as the previewed user. Keep preview sessions to
> read-only checks unless the record is a marked test record, and never run a write path "just to
> see" against client data.

Limits: a page gated to a user group nobody belongs to cannot be previewed until someone is in the
group, and these selectors are Softr's shell internals — observed, not documented, so re-inspect
the shell if a selector stops matching rather than assuming the feature is gone.

### Data restrictions

*Exercised 2026-10-13 on a throwaway app and Softr database (ours), on a plan that allows VIEW rules
only. Lines marked "per the tool's description" were not tested.*

A data restriction binds user groups to ONE table and says, per operation (VIEW, EDIT, DELETE, ADD),
what they may do with its records. Studio shows them under Users → Data Restrictions
([writing.md](../datasources/writing.md#how-actions-work-studios-actions-tab) lists them among the
causes of a mutation hook's `enabled: false`). They apply on top of whatever a page, a block or its
code does, so a record missing from an app that looks correctly built may be explained here. Three
tools manage them:

| Tool | What it does |
|---|---|
| `application_list_data_restrictions` | Every restriction: its id, the groups it binds (id and name), the table, the rules. A fresh app returns `[]` |
| `application_set_data_restriction` | Creates one, or replaces one when you pass its `dataRestrictionId`. Takes `userGroupIds`, `integrationId`, `databaseId`, `tableId`, `tableName` and `rules`; for a Softr Database table the integration is the workspace's `SOFTR_TABLES` entry from `integration_list`, and the ids are the database tools' own |
| `application_delete_data_restriction` | Deletes a whole restriction (not exercised, see below) |

A rule is `{ operation, effect, records, condition }`: `effect` is `RESTRICT` (they can't) or
`ALLOW_ONLY` (they can, and nothing else), and `records` is `ALL` or `MATCHING` with a condition. An
operation with no rule is unrestricted. This one gave each signed-in user only the records that carry
their email:

```json
{
  "operation": "VIEW", "effect": "ALLOW_ONLY", "records": "MATCHING",
  "condition": {
    "logicalOperator": "AND",
    "expressions": [
      { "subject": { "field": "<Owner email field id>", "type": "TEXT" }, "operator": "IS", "value": ["{USER:::EMAIL}"] }
    ]
  }
}
```

**What the probes showed (ours, 2026-10-13):**

- **It is enforced on the block's records endpoint.** Bound to Logged in users, that rule gave an
  unfiltered vibe coding block one row for each of two users, their own (`total` 1), and a by-id
  request for another user's record returned HTTP 200 with an empty body, as a Source condition does
  on Softr Database. Re-bound to Non Logged in users, the same signed-in user got all 8 rows, so the
  rule was what filtered them. Checked on one block; that it covers every block reading the table is
  per the tool's description. It sits in [the gates table](#what-the-server-enforces-on-a-blocks-data-endpoints)
  as the second row gate.
- **The preview picks up a change only after a fresh `application_preview`.** An open preview kept the
  old rule for at least 27 seconds after a change. Right after the next `application_preview` call
  the same session had the new one (each call rebuilds the preview, per that tool's description).
  Mint a new preview after every restriction change before you check anything.
- **Check a restriction in the preview, not with the database tools.** They run as the builder:
  `database_list_records` still returned every row.
- **`application_set_data_restriction` replaces, it does not merge.** With `dataRestrictionId` it
  kept the id and replaced the groups and the rules wholesale; the old rule was gone. To add a rule,
  read the restriction and send its rules back with the new one.
- **A regular app holds one restriction per table and group, and one on Logged in users blocks the
  rest.** A second create for the same table and group was refused, and so was a create for Non
  Logged in users on that table: "You can't add a restriction to this data source because you already
  have one restriction on it that affects all logged-in users."
- **The plan decides which operations can be restricted, and the refusal says which.** An EDIT rule
  sent with the VIEW rule was refused: "Restricting editing is not included in this workspace's plan.
  Upgrade to apply it, or leave that rule out. This plan supports: VIEW." Per the tool's description,
  a refused call changes nothing.
- **Shape errors come back with the fix.** Each of these was refused with a message that names it:
  `MATCHING` with no condition, `ALL` with a condition, `ALLOW_ONLY` over all records with no fields
  ("restricts nothing"), a field given by name on an id-keyed table ("use 'wrjot' in place of 'Owner
  email'"), a field id the table does not have, a `USER:EMAIL` subject (the signed-in user goes in the
  value, never the subject), and a date in prose: `"TODAY"` was refused, and the message lists
  `PREDEFINED:TODAY|YESTERDAY|TOMORROW`, `FIXED_DATE:DAYS_AGO:<n>`, `FIXED_DATE:DAYS_FROM_NOW:<n>`
  and an exact `YYYY-MM-DD`.
- **The flat `condition` spells operators its own way.** `GREATER_THAN` was refused, and the refusal
  listed the accepted set: `IS`, `IS_NOT`, `IS_EXACTLY`, `EQUAL`, `NOT_EQUAL`, `IS_EMPTY`,
  `IS_NOT_EMPTY`, `IS_ONE_OF`, `IS_NONE_OF`, `HAS_ALL_OF`, `HAS_ONE_OF`, `HAS_NONE_OF`, `CONTAINS`,
  `INLINE_CONTAINS`, `IS_WITHIN`, `IS_NOT_WITHIN`, `GT`, `LT`, `GTE`, `LTE`, `RANGE`, `BETWEEN`,
  `BETWEEN_DATE`, `IS_NOT_BETWEEN`, `DOES_NOT_CONTAINS`, `STARTS_WITH`, `ENDS_WITH`. `GT` worked.
  The tree form below uses `GREATER_THAN`, `IS_NOT_ONE_OF`, `HAS_ANY_OF` and `DOES_NOT_CONTAIN`
  instead, so never copy a rule from one form to the other.
- **The table is named by id only.** In the list, and in the set call's response,
  `datasource.table.name` and `datasource.database.name` read `null`, though `tableName` was sent.
  Resolve the id with `integration_list_tables` before telling a person which table a rule covers.
- **`application_get_access_overview` counts them** (`dataRestrictionsCount`).
- **A restriction covers only the groups it binds.** One on Logged in users says nothing about
  visitors. Untested here: the new app sent visitors to `/login`, so their side could not be read.

**Regular apps and vibe-coded apps take different rules** (per the tool's description; we had no
vibe-coded app to test). Ours, made with `application_create`, reported
`applicationType: "REGULAR_APPLICATION"`, and its refusals called it an app whose "runtime evaluates
condition". On a vibe-coded app:

- a rule may carry `conditionV2`, a tree of `{ "operator": "AND" | "OR", "conditions": [...] }` groups
  and `{ "operator", "leftSide", "rightSide" }` leaves that can nest. A flat `condition` sent there is
  stored converted to `conditionV2`, and a rule read with both enforces `conditionV2`. Ours refused
  `conditionV2` ("only supported on vibe-coded applications").
- `fields` narrows a rule to some fields: `RESTRICT` hides them, `ALLOW_ONLY` shows only them, and on
  EDIT they stay readable but cannot change. A rule with fields never removes a record, so "own
  records, without the Salary" takes two restrictions: VIEW `ALLOW_ONLY` own records, and VIEW
  `RESTRICT` `ALL` with `fields: [<Salary>]`. Ours refused `fields`, warning that there it "would stop
  hiding the records the rule matches and would not hide the fields either".
- several restrictions may cover one table and group, and they combine: `ALLOW_ONLY` rules widen
  access (OR) and `RESTRICT` rules narrow it (AND). A duplicate create succeeds, and an extra
  `ALLOW_ONLY` widens access, so list first and update the existing restriction.
- a tree's date tokens are stored unchecked, while the flat condition validates them, so send a date
  rule as a flat `condition` unless it needs a nested group.

**More from the description (not tested):** an ADD rule must cover `ALL` records, and ADD and DELETE
rules take no fields. The signed-in user goes in the value as `{USER:::EMAIL}`, `{USER:::EMAIL_DOMAIN}`
or `USER:::<field name>` of the app's users table, and only the first two take braces. A block's
Source condition takes `USER:::<field id>` ([above](#logged-in-user-values-in-source-conditions));
which one a restriction needs on an id-keyed users table is untested. A restriction whose group was
deleted reads with a `null` group name, still binds the id and applies to nobody. The tool reads the
table's live schema before it writes, so it is slower than the other access tools and fails when the
data source is unreachable.

**`application_delete_data_restriction`** (per the tool's description; not exercised, because agents
delete nothing). It removes the whole restriction, every rule in it, and whatever it kept back
becomes visible and editable again for its groups on every page, so confirm with the user first. To
drop one rule, send the restriction back through `application_set_data_restriction` without it. It
is idempotent: an id the app does not hold returns `deleted: false` rather than failing.

**Before relying on a restriction, test it as a member of each group** with the
[Preview-as rig](#testing-as-any-app-user-without-logins--the-preview-as-switcher): mint a fresh
preview, read the block's list `total`, and try a by-id request for a record the rule should hide.

### Code apps: server reads stop at 100 rows

A code app (`application_get` returns `applicationType: "APP"`) keeps its pages as route files and
reads data in server functions (`createServerFn`) through the `ds` client of `@softr/sdk/server`.
Seen 2026-12-10 on a live code app with 755 projects, 950 users and about 3,000 billing periods:

- **One `ds.list(query)` read returns 100 rows at most, whatever `.limit()` asks.** `.limit(200)`
  returned 100, with no error. Pickers and lists simply stop at row 100 of their sort order.
  `ds.options` has the same cap.
- **`ds.chart` does not stop at 100.** A grouped chart read returned 236 groups.
- **Read every page with `.offset()`.** A result carries `records` and `total`. Step by the number
  of rows the first read returned, not by the limit you asked for. Keep the same `where` and
  `orderBy` on every page. The helper below reads the first page, then the rest 8 at a time, in order:

```ts
// src/lib/read-all.ts
const PARALLEL = 8

export async function readAll<R>(
  page: (offset: number | null) => PromiseLike<{ records: Array<R>; total: number }>,
): Promise<Array<R>> {
  const first = await page(null)
  const step = first.records.length
  if (step === 0 || step >= first.total) return first.records
  const offsets: Array<number> = []
  for (let at = step; at < first.total; at += step) offsets.push(at)
  const rows = [...first.records]
  for (let start = 0; start < offsets.length; start += PARALLEL) {
    const batch = await Promise.all(
      offsets.slice(start, start + PARALLEL).map((at) => page(at)),
    )
    for (const result of batch) rows.push(...result.records)
  }
  return rows
}

// In a server function:
const projects = await readAll((offset) =>
  ds.list(projectsQuery).orderBy((q) => q['name'].asc).limit(100).offset(offset),
)
```

- **Wrap a module-level helper that calls `ds` in `createServerOnlyFn`** (from
  `@tanstack/react-start`). Without it the helper stays in the browser bundle with its server-only
  import, and the build refuses the page. A helper declared inside a handler needs no wrapper.
- **Read only what the screen needs.** Each page is one more request. Load a list of thousands
  only for the users and screens that use it, and fetch known records with `ds.get(query, { id })`
  per id instead of reading the whole table.
- **Find the reads to check:** search the app for `.limit(` and `ds.options` with
  `application_search`, and compare each read with its table's row count
  (`database_aggregate_records`, COUNT). A read scoped to one record (one project, one person)
  usually stays under 100.
- **Test the fix against live data** with `application_call_server_function` and `asUserEmail`, as
  one user of each group (for example an admin, a staff member and a client). It runs the
  unpublished code as that user, with that user's data restrictions. Compare the row counts with
  the database. A call to a function that writes changes live data.

## Browsing integrations (external data sources)

An integration is anything connected once per workspace. **A data source is one kind of integration**: one that holds records, such as Softr's own databases (`SOFTR_TABLES`), Airtable, Google Sheets, Notion or a SQL database. A proxy-only integration (Gmail, Slack, OpenAI, …) has no records and nothing to browse. Each entry from `integration_list` carries `capabilities` (`DATA`, `PROXY`, or both) that says which kind it is, so read that rather than guessing from the type. Five read-only tools drill down from workspace to fields; each level needs an ID from the level above:

```
integration_list                     the workspace's integrations: id, name, type, capabilities
└── integration_list_databases       the top level of one data source: an Airtable base, a spreadsheet,
    │                                an Excel workbook, a Notion database, a Coda doc, a SQL database, …
    └── integration_list_schemas     only for SUPABASE, POSTGRESQL, SQL_SERVER, SNOWFLAKE (a SQL schema),
        │                            GOOGLE_BIGQUERY (a dataset), SMARTSUITE (a solution), CLICKUP (a space)
        └── integration_list_tables          tables or sheets
            └── integration_list_table_fields   fields, types, options, primary field
                integration_get_sample_records  a sample of real records (roster of 2026-10-23)
```

**Reading real values: `integration_get_sample_records`** (per the tool's description, roster of
2026-10-23, not exercised). It reads up to `limit` records (default 20, at most 100) from an
external table, after `integration_list_table_fields` and before any code, filter, user-group
condition or status mapping that names one of the table's values. Values are case- and
whitespace-sensitive at runtime, so use them exactly as returned (`sold`, not `Sold`).

- **What comes back:** `records` (id plus `fields`, keyed by the table's `fieldReferenceKey`; long
  text cut at 500 characters), a `valueSummary` per field (up to 20 distinct values in first-seen
  order, `truncated`, `distinctCount`, `emptyCount`, and `complex` for object values such as
  attachments and links, which are read from `records`), the table's `fields`, and `totalCount` when
  the source reports it. It is the quickest way to learn a status or role column's real options
  where the field metadata has none (Google Sheets, SQL text columns). Everything is derived from the
  sample, so a value missing from it may still be in the table; call again with `fields` set to that
  column and a higher `limit`.
- **It needs an app:** pass the `applicationId` of the vibe-coding app being built (create it first),
  plus the same ids as `integration_list_table_fields` (with `schema` for the types that have one).
- **The first read of a table no Softr app has used** starts its sync. A large Airtable base or sheet
  may not finish within the call and answers `CONFLICT`: retry after about 10 seconds, once or
  twice. The read is reused once the app connects the table.
- **Not for Softr tables:** for `SOFTR_TABLES` use `database_list_records` or
  `database_search_records`.
- **It puts real client records into the conversation.** Ask for the fields you need with `fields`,
  and keep values that identify people out of notes and commits.

**Which types can be browsed and connected through MCP.** Per the tools' own descriptions
(2026-10-01): `SOFTR_TABLES`, `AIRTABLE`, `GOOGLE_SHEET`, `MICROSOFT_EXCEL`, `NOTION`, `MONDAY`,
`SMARTSUITE`, `CLICKUP`, `CODA`, `HUBSPOT`, `SALESFORCE`, `ZOHO_CRM`, `REST_API`, `GOOGLE_BIGQUERY`, and
the SQL vendors `SUPABASE`, `POSTGRESQL`, `MYSQL`, `MARIADB`, `SQL_SERVER`, `SNOWFLAKE` and `XANO_SQL`.
Anything else `integration_list` returns is proxy-only. This replaces the five types (Softr Databases,
Airtable, Google Sheets, Notion, Supabase) this file listed on 2026-08-31. Only the Softr Databases path
has been exercised end to end by us. For the flat sources (HubSpot, Salesforce, Zoho CRM, REST API)
the "database" and the "table" are the same object, so `integration_list_tables` echoes back what you
picked. For Softr's own databases these tools only resolve IDs for
`vibe_coding_block_connect_data_source`; for records, fields and aggregates use the
[database tools](#softr-database-tools).

**How fields must be referenced in `q.select()`.** Once a source is wired to a block, the
authoritative answer is that block's own `dataSources[].fieldReferenceKey` (`id` or `name`) in
`vibe_coding_block_get_code`. Before that, `integration_list_table_fields` tells you, and this is what
we verified earlier:

| Integration | Reference fields by |
|---|---|
| Airtable, Google Sheets, Notion | Name |
| Softr Databases, Supabase | ID (for Supabase, the SQL column name) |

For the types added since, read `fieldReferenceKey` rather than guessing. Getting this wrong **fails silently** — the code compiles, saves, and looks right in the builder, then returns nothing at page load. If a block renders but its data is empty, check this first.

## Softr Database tools

For Softr's native databases the MCP goes far beyond browsing: `database_get_field_reference` (authoritative field-type + filter-operator reference — call it before creating/updating tables, fields, or filters; the server's own instructions say "do not guess field types, options, or operators"), database/table/field CRUD **including deletes** (`database_delete`, `database_delete_table`, `database_delete_field`), `database_set_primary_field` (see [Choosing a table's primary field](#choosing-a-tables-primary-field)), `database_list_views` and `database_create_view` (see [Saved views](#saved-views)), record reads (`database_list_records`, `database_search_records`, `database_get_record`), record writes (`database_create_record`, `database_create_records` batch, `database_update_record`, `database_delete_record`, `database_delete_records` batch), files into ATTACHMENT fields (`database_create_attachment_upload_link` for a file on the assistant's machine, `database_attach_file_from_url` for one on the web; see [Putting files into ATTACHMENT fields](#putting-files-into-attachment-fields)), `database_aggregate_records` for grouped summaries, and `database_search` to find a database by name when the account has many.

**Call economy (from the server's own instructions):** `database_get_table` returns a table's metadata AND all its field definitions in one call; `database_list_fields` returns the fields alone. Call ONE of them once per table and reuse the result — never both — and re-fetch only after you changed the table's fields yourself.

**`database_get_field_reference` (was `get_schema`).** It describes the whole product, not one table: it takes no table ID and returns the same content every time. Live-confirmed 2026-08-31 (and in reads of 2026-08-26 and 2026-09-09): `readOnlyFieldTypes` = AUTONUMBER, COUNT, CREATED_AT, CREATED_BY, FORMULA, LOOKUP, RECORD_ID, ROLLUP, UPDATED_AT, UPDATED_BY. On 2026-10-01 the list was the same without COUNT, which no longer appears in either the read-only list or the field types. The `LINKED_RECORD` value example is `["record-id-1", "record-id-2"]` — independently corroborating the verified string-array write shape in [../datasources/softr-database.md](../datasources/softr-database.md). On 2026-10-01 it listed `allowMultipleEntries` among the available options of SELECT and LINKED_RECORD. Operator families include relative-date `IS_WITHIN` / `IS_NOT_WITHIN` ("last 7 days"), ternary `IS_BETWEEN` / `IS_NOT_BETWEEN`, and `AND`/`OR` composites. **Schema-drift caution:** this reference and the [per-application servers'](#per-application-mcp-servers) `get_schema` have drifted. The per-app catalog lists creatable types the workspace one omits: ADDRESS, PROGRESS, TIME, DATE_RANGE and BUTTON were still absent from the workspace reference on 2026-10-01, although, per Softr, the workspace server returns fields of those types. The operator NAMES differed too (workspace `GREATER_THAN` / `DOES_NOT_CONTAIN` vs per-app `GT` / `DOES_NOT_CONTAINS`, observed 2026-08-31); per Softr the per-app names were realigned on 2026-09-09, which we have not re-checked. Do not assume a filter payload is portable between the two kinds: call the reference of the server you are actually using.

Known limits and behaviors (per official docs):

- Record field keys are **field IDs**, not labels — `database_list_fields` maps between them.
- Computed fields (formula, lookup, rollup, count) and system fields (created/updated time and by, autonumber, record ID) are read-only; a field's type cannot be changed after creation.
- **Deletion now exists** (supersedes the earlier "nothing can be deleted through the MCP yet" finding): `database_delete_record`, `database_delete_records` (batch), `database_delete_field`, `database_delete_table`, and `database_delete` are all in the roster (verified 2026-08-31 under their old names), and per-app servers add `delete_record` + `batch_delete_records`. Roster-verified only — no destructive call was made, so which Databases permission level gates them and how cascades behave (e.g. deleting a table with linked records) are untested. Treat every delete as irreversible; no soft-delete is documented.
- **Attachment writes take a URL and copy the file.** `database_create_record` / `database_update_record` accept
  `{ filename, url }` on an ATTACHMENT field with any publicly reachable URL; Softr fetches it, stores its
  own copy and generates thumbnails, so backfilling images from another system is one write per record
  with no upload step. Verified 2026-08-26 — see [../datasources/writing.md](../datasources/writing.md#attachment).
  Two dedicated tools now do this too, one of them for a file on the assistant's own machine:
  [Putting files into ATTACHMENT fields](#putting-files-into-attachment-fields).
- **Before 2026-10-01, every `update_field` call damaged the field it touched.** Per Softr, the
  handler ignored the `options` it was sent and wrote `allowMultipleEntries: false` on every call, so
  a multi-select became a single-select and a multi-link a single-link. It also cleared the field's
  default value, and blanked its description whenever none was sent. This file used to say the tool
  "silently ignores `allowMultipleEntries`" (2026-08-26) and "silently drops added SELECT choices"
  (2026-09-01); both were the visible half of that. If the old tool was ever run against a table you
  care about, read those fields back and check them.
- **Since 2026-10-01, `database_update_field` applies `options` on top of the current field** (per
  Softr). Each key you pass replaces that key's stored value. Keys you leave
  out are kept, `allowMultipleEntries` and the default value included. Unknown keys are rejected,
  `allowMultipleEntries` now goes **inside `options`**, and an omitted description is left alone. A key
  you pass still replaces its whole value: sending `choices` replaces the choice list, and the tool's
  own description warns that narrowing it can orphan choices already held in records.
- **Adding a SELECT choice over MCP works** (verified 2026-11-13, ours): `database_update_field` with
  `options.choices` set to the **full** list, every existing choice included, added four choices to
  SELECT fields in two tables of a production database, and on the read-back every existing choice kept
  its id. Send the
  whole list: a list with only the new choices would replace the old ones.
- **The Tables API route, from before that** (verified
  2026-09-09): `PUT /api/v1/databases/{db}/tables/{t}/fields/{f}` with
  `{ name, type, options: { choices: [...], allowToAddNewChoice } }`, every existing choice carrying
  its own `id` and the new one none (the server assigns it). A partial body returned 400 then. The
  array order is kept, so a new choice can be slotted where it belongs rather than appended. Two other
  routes: add it in Studio, or, when the field has `allowToAddNewChoice` enabled, the first record write
  with an unknown label creates the choice.
- **Flipping a LINKED_RECORD between single and multi through the Tables API** (verified
  2026-08-26): `PUT` the field with `allowMultipleEntries` at top level, and always echo
  `options.inverseLinkFieldId` in that PUT, because omitting it severs the inverse pairing. Full
  write-up, including the silent on-write clobbering of single-valued link pairs and the truthy-`[]`
  empty-link read shape:
  [../datasources/writing.md](../datasources/writing.md#linked-record-write-traps-verified-live-2026-08-26).
  Read any field back after changing it, whichever route you used.
- **`database_update_table` sends only what you pass, since 2026-10-01.** Before then, per Softr,
  `update_table` wrote an empty value over whichever of name and description it was not given, so a
  plain rename blanked the description. Now a blank name is ignored and a blank description clears it.
  A table's `updatedAt` also advances on every write now. It never did before, so an older `updatedAt`
  is no evidence that nothing changed.
- **Field descriptions are readable** since 2026-10-01 (per Softr). Before then a description
  could be written but no read returned it.
- **`database_create_field` for a DATETIME takes `options: {"includeTime": true}`** (ours, verified
  2026-09-18). The options shape `database_list_fields` returns for an existing DATETIME field is
  rejected, so do not copy a field definition from a read into a create.
- **A formula cannot be changed after creation.** `database_update_field` with a new `formula` is
  refused: `BAD_REQUEST` "[formula] can only be set when the field is created; delete the field and
  create it again to change it" (seen 2026-09-18, under the old name `update_field`). Edit the formula
  in Studio instead.
- **SINGLE_LINE_TEXT fields carry a 1,024-character `maxLength`** (ours: two fields of a production
  table, found in a 2026-09-10 schema audit and confirmed live 2026-09-18, recorded in a block's code
  comment). A block that appends to such a field has to keep the total under it; what a longer write
  does on a 1,024 field was not tested. Use LONG_TEXT for anything that grows. The limit is per
  field, so read its `options.maxLength`: on 2026-10-13 a starter table's Name carried 1,024, two
  fields made by `database_create_table` carried 2,147,483,647, and the field reference says 255
  (ours).
  **A declared `maxLength` is not the enforced limit** (verified live 2026-10-19). One POST that
  carried a 1,565-character value and a 1,774-character value, in two fields declaring 2,147,483,647,
  was refused: `400` "The value entered for 'SINGLE_LINE_TEXT' is invalid. Please enter a valid
  value." Which of the two values caused it was not separated. A 307-character value had been
  accepted earlier. Softr's field-types page gives Short text as 1,024 characters (read
  2026-10-22; the 255 in the field reference is older text), so 1,024 is documented but nothing
  between 307 and 1,565 was tried. The refused POST created nothing. See [softr-database.md → Gotchas](../datasources/softr-database.md#gotchas).
- Limits: 100 records per `database_create_records` call, 200 records per read (silently capped, not an error), 2 group-by fields in `database_aggregate_records`. For big tables prefer a filter or aggregate over paging. The read cap is per call, not a ceiling: `database_list_records` takes `offset`, and on 2026-09-01 `limit` 200 with `offset` 0 to 2,400 read a 2,549-row table in 13 calls, every record id unique, no gap or overlap (ours).
- **`database_aggregate_records`: one metric per call, and prove every filter narrows** (ours,
  2026-10-08, both rounds of a QA pass). Two metrics in one call were refused more often than not.
  A metric is `{ field, aggregation }` inside `metrics`: the key is `aggregation`, not `function`
  (an easy slip). In the first round, two metrics on different fields returned `BAD_REQUEST` every
  time, and a SUM and a COUNT of the same field worked once; one metric per call worked with a DAY,
  MONTH or YEAR grouping, a text group-by and a filter. In the second round a SUM and a COUNT of one
  field returned `BAD_REQUEST`, with and without `displayFormat`, and so did a COUNT added to a
  grouped SUM call; yet a SUM grouped by MONTH alone (no `displayFormat`) or by one field worked, and
  so did one call with a COUNT of a second field, the date, beside the SUM. Group-by
  acceptance was inconsistent across agents on the same day too: SELECT and CHECKBOX were refused,
  while text, LINKED_RECORD, DATETIME by MONTH and DISTINCT on a link each worked in one run and
  returned `BAD_REQUEST` in another. So prefer filter-only, single-metric calls (one per value or range), and
  check that the parts add up to the unfiltered total. A filter in a shape the tool does not expect
  (`{logicalOperator, conditions}`) was ignored with no error, and the count came back as the whole
  table. The tool expects `{ condition: { operator: "AND"|"OR", conditions: [...] } }`, with field ids
  in `leftSide`. Compare every filtered count with the unfiltered one. To leave out rows flagged by
  a checkbox, filter `IS_NOT true` instead of grouping by it.
- **`database_search_records`:** filters name fields by id in `leftSide`. A sort on `updatedAt` was
  silently ignored, and a filter on `id` was rejected.
- **`database_create_field` on a LINKED_RECORD always creates a single-valued inverse** on the target
  table, named after the source table. Links defined inside `database_create_table` got none (on
  2026-10-05). Make the inverse multi-valued (`database_update_field`, `options.allowMultipleEntries:
  true`) unless one-to-one is meant. Otherwise a second link silently overwrites the first, as in
  [the single-valued pair trap](../datasources/writing.md#linked-record-write-traps-verified-live-2026-08-26).
- **On the workspace server, a new database starts with a starter table, "Table 1"** (Name, Description
  and Status fields; on 2026-10-13 also an "AI Summary" LONG_TEXT field, ours). Per the `database_create` tool's own description (checked 2026-10-08), the vibe
  coding application endpoints create it empty instead. Reshape the starter table with
  `database_update_table`, `database_create_field` and `database_update_field` rather than adding a
  table beside it. A database holding it is not empty, so `database_delete` refuses it without `force`.
- **`database_create` rejected a description with `BAD_REQUEST` once** (2026-10-05). If it does,
  create the database without one.

Typical Vibe Coding uses: "list every field on `Wigs` with id, name, type, and dropdown options", "what's the option id for `Payment status` = 'Partially paid'?", "show 3 sample records so we know value shapes", "verify the field id in my `q.select()` exists". This eliminates the field-id-typo / wrong-option-uuid class of bugs entirely.

### Putting files into ATTACHMENT fields

Two tools put a file into a record's ATTACHMENT field. Both are in the roster of 2026-10-13, and both
were exercised that day on a throwaway database (ours). Inside a block, a user's own file goes through
`useUpload` instead ([../datasources/writing.md](../datasources/writing.md#file-uploads)). These tools
are for files the assistant holds at build time: seeding a demo, backfilling a client's photos from a
folder, attaching a generated PDF.

| The file is | Tool | How it arrives |
|---|---|---|
| on the assistant's machine | `database_create_attachment_upload_link` | The tool returns a short-lived upload link, and the file is sent to it in an HTTP POST |
| on the public web | `database_attach_file_from_url` | Softr downloads it, stores its own copy and returns the updated record |

**A local file, step by step:**

1. Create the record first. A link belongs to one record and one field.
2. Call `database_create_attachment_upload_link` with `databaseId`, `tableId`, `recordId` and
   `fieldId`. It returns `{ uploadUrl, method: "POST", filePartName: "file", curlExample, expiresAt }`.
3. Send the file: `curl -sS -o /dev/null -w '%{http_code}\n' -F "file=@/path/to/photo.jpg" "<uploadUrl>"`.
   Success is HTTP 204 with an empty body.
4. Read the record back with `database_get_record` and compare `filename`, `type` and `size` with the
   local file.

**What the probes showed (2026-10-13):**

- **The MCP call never carries the file.** The bytes go in a plain HTTP POST to
  `https://tables-api.softr.io/attachment-upload/<id>`, outside the MCP, so whoever uploads needs a
  shell or another way to send HTTP. A subagent with no Bash tool cannot do it. Without a shell, the
  tool's description says to give the link to the user, who opens it in a browser and drops the file
  there (not tried).
- **A link expires about 5 minutes after it is made.** On four links, `expiresAt` was 5 minutes after
  creation. A POST after that returns HTTP 404
  `{"message":"This upload link has expired or does not exist","errorCode":"RESOURCE_NOT_FOUND"}`.
  Make the link right before the upload.
- **A link takes several POSTs until it expires.** Three POSTs to one link each returned 204 and each
  landed. Per the tool's description, one link takes at most 10 files of at most 25 MB each (not
  tested).
- **One file per POST.** A POST with two `file` parts stored only the first one and still returned
  204, twice. Send each file in its own POST.
- **On a single-file field, an upload replaces the file already there.** There is no warning, and the
  POST still returns 204 (seen twice). The tool's description says the files already in the field
  stay; that held only on a multi-file field.
- **On a multi-file field, files are added.** Each POST appended one file, and
  `database_attach_file_from_url` kept the existing files too. Do not rely on the order: the URL
  tool's file came back first, the uploaded files last.
- **The link is a credential.** Anyone who has it can upload into that record's field until it
  expires. Share it only with the person doing the upload, and keep it out of logs, docs and commits.

**New ATTACHMENT fields made over MCP hold one file, and the MCP cannot change that.**
`database_create_field` returned `allowMultipleEntries: false`, and both it and
`database_update_field` refused the key with `BAD_REQUEST` "ATTACHMENT fields take no options, got
[allowMultipleEntries]". The Tables API can do it: a
`PUT /api/v1/databases/{db}/tables/{t}/fields/{f}` with the full field (`name`, `description`,
`type`, the current `options`) and `allowMultipleEntries: true` at the top level returned 200, and
later uploads appended. Decide single or multi before a backfill, because each upload into a
single-file field replaces the one before.

**Read shape.** `database_get_record` returns a single-file field as one object and a multi-file field
as an array. Each file is `{ id, url, filename, type, size }`, and images add `thumbnails` (small,
medium and large, 200, 600 and 1,200 px wide); a text file had none. `url` is a pre-signed S3 link
valid for 2 hours (the field's default `fileLinkExpirationValue: 2`, `HOURS`), and it is signed again
on every read, so compare files by `id`, `filename` and `size`, never by `url`.

**`database_update_record` replaces a field's whole value** (per its own description; not re-tested
on attachments). Writing `{ filename, url }` through it, as in the bullet above, therefore swaps out
the files the field holds. To add a file to a multi-file field, use one of the two tools.

**The Tables API.** Per Softr (2026-10-13), the same upload is coming to the public Tables API, with
documentation to follow. Not tested here.

### Choosing a table's primary field

*Exercised 2026-10-13 on a throwaway database (ours).* The primary field is the record's name. A
LINKED_RECORD value carries it as each link's `label` (`[{ "id": "…", "label": "Apollo" }]`), and per
the tool's description Softr shows it in record pickers and in the cells of other tables that link
here. Choosing it used to be a Studio job. `database_set_primary_field` (`databaseId`, `tableId`,
`fieldId`) now does it over MCP and returns the table with its new `primaryFieldId`. The old primary
stays in the table as an ordinary field, and the new one moves to the top of the field list.

- **Allowed types**, per the tool's description: SINGLE_LINE_TEXT, LONG_TEXT, EMAIL, PHONE, URL,
  NUMBER, DATETIME, CREATED_AT, FORMULA, AUTONUMBER, RECORD_ID. SELECT, CHECKBOX, CURRENCY and
  LINKED_RECORD were refused with `BAD_REQUEST` "Provided field type does not match primary field
  type", which names neither the field nor the allowed types. A field id from another table returned
  `NOT_FOUND`. A FORMULA worked: `"PRJ-" & {Number}` over an AUTONUMBER, the tool's own recipe for a
  key such as "BUG-12".
- **`database_create_table` makes the first field in `fields` the primary, whatever its type.** A table
  created with a SELECT first got the SELECT as its primary, a type this tool refuses. List the title
  first, or move the primary with this tool afterwards.
- **Every record that links to the table is rewritten, even by a call that changes nothing.** Each
  linking record's `label` switched to the new primary's value, and its `updatedAt` moved to the
  moment of the call. Re-setting the field that was already primary did the same. Records with no
  link, and the table's own records, kept their `updatedAt`. So a "record updated" trigger on a linking
  table may fire for every linked row (not tested; see the re-firing note under [Workflows](#workflows)),
  and anything that tracks changes by `updatedAt` sees them all as changed.
- **The label is stored on the linking record, and it can go stale.** Where the linked record's new
  primary value was blank, the label was not rewritten: two links kept their old labels after the
  primary moved to a Name that was empty on those records.
- **A LINKED_RECORD write that passes a string which is not a record id is matched against the primary
  field** (the tool's description says so; confirmed through `database_create_record`):
  - the match is exact and case-sensitive: "Borealis" linked the Borealis record, "apollo" did not
    match "Apollo";
  - **a string that matches nothing creates a new record in the linked table**, with no warning. So
    did a well-formed record id that does not exist: it created a record named after the id. A stale
    id in a backfill (from a copy of the database, say) therefore makes junk records instead of
    failing. Check that every id exists before you write it;
  - when two records shared the value, one of them was linked with no warning (the newer, in one test);
  - with a read-only primary (a FORMULA here), the new record was blank, and the link's label showed
    the string sent, which the record does not hold. Such a label did not correct itself (one was
    unchanged 10 minutes later); a primary-field call rewrote another.

  Block writes (`useRecordCreate` / `useRecordUpdate`) were not tested for any of this.

### Saved views

*Exercised 2026-10-13, the day Softr released it to production, on a throwaway database (ours).*
`database_create_view` (`databaseId`, `tableId`, `name`, plus optional `hiddenFields`, `sorting`,
`grouping`, `filter`) makes a saved view on a table in one call, with its settings already in place.
Softr's release note says the settings can be described in the prompt (which columns to hide, the
sorting, the grouping); the tool itself takes field **ids**, so resolve names first with
`database_get_table` (once per table).

- **Shapes** (from the tool's description, and the first one confirmed by a call that made a view
  with all four settings):
  - `hiddenFields`: `["fieldId", ...]`
  - `sorting`: `[{ "fieldId": "…", "direction": "ASC"|"DESC" }]` (`sortingField` / `sortType` are
    accepted as synonyms)
  - `grouping`: same shape, at most 3 levels, each field distinct
  - `filter`: the `database_search_records` format, `{ "condition": { "operator": "AND", "conditions": [ { "leftSide": "<fieldId>", "operator": "IS_NOT_EMPTY" } ] } }`.
    Read `database_get_field_reference` for each field type's operators first: the filter is
    **saved on the view**, so a wrong operator would misfilter every later read.
    **Prove the filter narrows before you save it** (done 2026-11-13 on a production table, ours):
    run `database_aggregate_records` with the same filter and with its opposite, and check that the two
    counts add up to the unfiltered total (there a yes/no formula gave `IS "no"` 2,549 rows and
    `IS "yes"` 0). A filter in a shape a tool does
    not expect is ignored with no error ([aggregate bullet above](#softr-database-tools)), and the view's
    settings cannot be read back afterwards (below).
  - Anything left out keeps the default: every field visible, no sort, no grouping, no filter.
- **An unknown field id fails the whole call** with `BAD_REQUEST` ("Unknown field id(s) in the view
  configuration: [nope]. Use field IDs (not field names) …"), and nothing is created.
- **The name is required and not unique.** The same name twice makes two views. Check
  `database_list_views` before creating, or re-running a setup script duplicates every view.
- **It returns only `{ id, name }`.** `database_list_views` returns `{ id, name }` too, despite its
  description ("with id, name, and configuration"): the settings cannot be read back over MCP, so
  keep the call you made as the record of what the view holds, and check it in Studio.
- **A view is a Studio and `database_list_records` thing, not a block thing.** `database_list_records`
  takes a `viewId`; that call returned the view's rows, but the hidden fields still came back in
  each record, so hiding is display-only. A Vibe Coding block's connection does not use the view
  (not tested; a block picks its fields with `select` and its rows with `where`), so build the block's
  own sort and filter in code or with `vibe_coding_block_set_data_source_sort` and
  `vibe_coding_block_set_data_source_record_filters`.
- **Not tested:** editing or deleting a view (no tool for either; do it in Studio), sorting or
  grouping by a LINKED_RECORD or LOOKUP field, and whether a filter condition saved on a view is
  enforced anywhere but in the view itself.

## Workflows

Softr Workflows are automations built from trigger + action nodes, and the MCP can build, wire, test, and publish them — a **36-tool suite** in the roster of 2026-11-13 (28 until the 2026-10-06 check: 26 roster-verified 2026-08-31, plus `test_workflow` and `update_node_retry` in the 2026-10-01 roster; the full build → wire → test → publish loop **exercised end to end 2026-09-01** — 10 production workflows built live through MCP; see the build-loop findings below):

| Group | Tools |
|---|---|
| Workflow lifecycle | `workflow_create`, `workflow_get`, `workflow_get_url`, `workflow_list`, `workflow_rename`, `workflow_update_configuration`, `workflow_validate`, `workflow_publish`, `workflow_unpublish`, `workflow_test` |
| Node management | `workflow_add_node`, `workflow_add_branch_node`, `workflow_create_branch`, `workflow_reorder_branches`, `workflow_delete_node`, `workflow_duplicate_node`, `workflow_rename_node`, `workflow_reorder_node`, `workflow_reorder_multiple_nodes`, `workflow_replace_node`, `workflow_replace_trigger_node`, `workflow_update_node_inputs`, `workflow_update_filter_node_condition`, `workflow_update_custom_code`, `workflow_update_node_note`, `workflow_update_node_continue_on_error`, `workflow_update_node_retry` |
| Discovery / testing | `workflow_guide`, `workflow_list_node_types`, `workflow_get_node_specifications`, `workflow_get_dynamic_input_options`, `workflow_test_node`, `workflow_get_node_output` |
| Run history | `workflow_list_runs`, `workflow_get_run`, `workflow_get_run_step` |

These are the current names (live roster, 2026-11-13). Until 2026-10-01 they had no `workflow_`
prefix (`create_workflow` → `workflow_create`), and older notes, including project docs, still use
those; see [the rename note](#tool-names--the-2026-10-01-rename).

**Eight tools are new since the 2026-10-06 check** (first noticed 2026-11-13; when each arrived is not
known): `workflow_update_filter_node_condition`, `workflow_validate`, `workflow_list_runs`,
`workflow_get_run`, `workflow_get_run_step`, `workflow_update_custom_code`, `workflow_reorder_branches`
and `workflow_guide`. The first four were exercised on a production client workspace on 2026-11-13 (ours);
the other four are known from their descriptions only. `workflow_update_custom_code` describes itself as
the only tool that now writes a `CUSTOM_CODE` step's `code`, `language`, `inputData` and `integrations`,
which `workflow_update_node_inputs` refuses; the `CUSTOM_CODE` contract bullet in the build-loop findings
below was written before it existed.

**The node catalog is huge** — live-enumerated 2026-08-31: **418 node types (58 triggers + 360 actions) across 56 applications.** The parts that matter most for this skill:

- **Softr-native triggers:** one-time + recurring schedules, `WEBHOOK` (inbound webhook; see [Webhook workflows](#webhook-workflows)), `SOFTR_EMAIL_RECEIVED` (inbound email! — delivery mechanism not captured), Softr Databases record events (added / updated / deleted / meets-conditions / enters-view / "run custom workflow on selected records"), Softr Apps events (Add Record form submitted, Edit Record form submitted, form submitted, user added, comment added) — and **"Run custom workflow"** (`SOFTR_APPS_TRIGGER_WORKFLOW`; this file called it "Run Custom Workflow action triggered" until 2026-10-05, and the live label is "Run custom workflow"). This is the receiving end of the vibe block's `TRIGGER_CUSTOM_WORKFLOW` action.
  - **From the block:** the live developer guide documents `navigate(setting, { recordId, datasourceId })` on a `TRIGGER_CUSTOM_WORKFLOW` setting, callable for example from `useRecordCreate`'s `onSuccess`, and says "the builder picks which action it points at" (documented, checked 2026-10-05). We have not yet run it end to end ourselves.
  - **The trigger and its payload:** its only input is `corsAllowedOrigins`. Saved payloads look like `{ body: { ... }, query: {} }`, with `body` holding whatever the triggering action mapped. Native buttons can map form or record fields; the vibe path documents only `recordId` and `datasourceId`.
  - **Who can call it:** the endpoint is browser-callable (per its spec, an empty `corsAllowedOrigins` allows any origin), so re-read the record server-side rather than trusting the body.
  - **Wait screen:** `workflow_create` scaffolds the Show Wait Screen and End User Interactions steps for this trigger. Whether a vibe `navigate()` call shows the wait screen is undocumented; the docs describe the toggle only on native app actions.

  See SKILL.md's NavigationAction action-types list.
- **Softr-native actions:** `BRANCH`, `FILTER`, `WAIT`, `LOOP_ACTION_GROUP` (run each list item through the same steps), `SOFTR_SEND_EMAIL`, `CALL_API` (REST), `WEBPAGE_SCRAPPER`, `PDF_TO_TEXT`, `COMPRESS_FILES` (zip + download link), `TRANSFORM_DATA`, `RESPONDED_TO_WEBHOOK` (custom HTTP response to the webhook caller; over MCP only its status code sticks, see [Webhook workflows](#webhook-workflows)); Softr DB record CRUD incl. bulk update/delete and find; Softr Apps user management (find / create / delete / deactivate / activate / invite user, send push notification).
- **`CUSTOM_CODE`:** runs custom **JavaScript or Python** inside a workflow. Its input and output contract (an object `inputData`, the result under `$.body`) is the `CUSTOM_CODE` bullet in the build-loop findings below.
- **AI actions:** Softr AI, OpenAI, Anthropic, Gemini, and Mistral each ship Write / Summarize / Categorize / Custom-prompt nodes; OpenAI adds gpt-image-2 image generation. Pinecone, Firecrawl, Replicate, and Linkup nodes exist too.
- **Integration apps (top of 56):** Stripe (36 nodes), QuickBooks (24), ActiveCampaign (23), SharePoint (22), Asana (18), Gmail/Attio/Brevo/Resend (12 each), ClickUp/Zendesk (10), Airtable/Notion/Cal.com/HubSpot/Xero/DocuSign/Apollo (9 each), Sheets/Excel (8), monday/SQL/Jira (7), Slack/Telegram (6), plus Salesforce, Coda, Calendly, Twilio, Zoom, Linear, Trello, form tools (Typeform/Tally/Jotform/Fillout), and more.

**Mechanics from the server's own instructions:**

- Node inputs can embed **references to another node's runtime output**, a loop's current item, or named date/time tokens.
- **Test-first is mandated:** every testable node needs a test run before its outputs become referenceable by downstream nodes. Each node carries a `testRunMode` — `REAL_ONLY`, `MOCK_ONLY`, or `MOCK_AND_REAL` — so some nodes can only be tested against real side effects while others mock. See the test-safety rules under build-loop findings below before testing anything against a production workspace.
- **Workflows are owned by a workspace, and can now be pinned to an app** (verified 2026-10-05 from the tool definitions). `workflow_create` still requires a `workspaceId`; its optional `applicationId` "pins the workflow to it, so it is listed on that app's Workflows tab", and `workflow_list({ applicationId })` lists the workflows pinned to an app. Leave `applicationId` out for a workflow that belongs to the workspace as a whole. Pinning or not, `application_preview` / `application_publish` do not apply to workflows. Link a workflow as `https://studio.softr.io/workflow/{workflowId}`.

**Build-loop findings (verified live 2026-09-01, first end-to-end production build — 10 workflows; bullets dated later come from a second production build, 2026-09-18/19, its filter pass of 2026-11-13, and a webhook build of 2026-12-11):**

- **`workflow_create` instantiates an OLD version of the trigger node.** Immediately call `workflow_replace_trigger_node` with the **same trigger type** — the replacement lands at the current version with the current inputs. Example: `updateField` on `SOFTR_TABLES_RECORD_UPDATED` (fire only when a watched field changes; it takes an UPDATED_AT-type field, see "Trigger scope" below) only exists at v1.2.0; the version `workflow_create` instantiates doesn't have it. Do it before anything references the trigger: the replacement gets a **new node id** (see the `workflow_replace_node` bullet below).
- **Write a Workflow FILTER node's condition with `workflow_update_filter_node_condition`** (verified live 2026-11-13: 12 filter paths on a production client workspace written this way and read back). The engine evaluates a FILTER's condition on its **outgoing path** (the `paths` entry whose `fromActionId` is the filter), and this tool writes it there. Arguments: `workflowId`, `nodeId` (the FILTER node) and `condition`. Omitting `condition` clears it, and a FILTER without a condition passes every run. A given `condition` replaces the whole stored one.
  - **Still inert: `workflow_update_node_inputs` with inputName `"condition"`.** It accepts an `{operator, conditions: [...]}` object and stores it in the node's `inputs.condition`, a field the engine does not read, so a filter written that way passes every run. The tool's own description now says so too: a `filter` or `condition` input on a FILTER node is ignored (and the FILTER spec declares `inputs: {}`, checked 2026-10-05). A 2026-09-19 audit showed it three ways: the one workflow actually running had empty `inputs` and its whole condition on the path; two others, edited in Studio afterwards, held one condition in `inputs.condition` and a different one on the path, so Studio reads and writes only the path. **Never trust `inputs.condition`** as a record of what a filter does: an old MCP write can leave one behind that disagrees with the path.
  - **Superseded on 2026-11-13:** from 2026-10-06 until then this bullet said "a Workflow FILTER node's condition written over MCP is inert — set it in Studio", and the official docs agreed ("Branch and filter conditions can't be set through MCP yet", docs.softr.io/mcp/workflows, checked 2026-10-05). That was true while `workflow_update_node_inputs` was the only route. Studio is now the fallback for one case only, the blank-sample refusal below.
  - **Not to be confused with a block's Source condition.** A condition written with `vibe_coding_block_set_data_source_record_filters` **is** enforced (verified 2026-09-18, 2026-10-05 and 2026-10-15, [above](#what-the-server-enforces-on-a-blocks-data-endpoints)). A project agent once applied the old FILTER rule to a block's Source filter and routed it to Studio for nothing.
  - **Shape.** `condition` is always a group, `{ "operator": "AND"|"OR", "conditions": [...] }`, even for one rule, and groups nest. A rule is `{ leftSide, operator, rightSide }`, `{ leftSide, operator }` for `IS_EMPTY` / `IS_NOT_EMPTY`, or `{ leftSide, operator, lowerBound, upperBound }` for `IS_BETWEEN`, `IS_NOT_BETWEEN`, `IS_WITHIN` and `IS_NOT_WITHIN`. Per the tool's description, each side is exactly one `{outputs.<nodeId>:::$.<path>}` token or one literal (a token mixed with other text is compared as literal text), a token may only point at a step that runs before the filter, and dates take ISO strings or `{dateTime:::<TOKEN>}` tokens.
  - **`caseSensitive` cannot be set.** The schema rejects the key, and the server stored `caseSensitive: false` on every `IS`, `IS_ONE_OF` and `HAS_ANY_OF` rule anyway (read back 2026-11-13). A case-sensitive match cannot be asked for over MCP.
  - **Pick the operator by the left side's type.** The tool's description gives the table: text, single select, number, boolean (`IS true` / `IS false`), date, and list. **A `[*]` path is a List**, for example `$.records[*].fields.<fieldId>.label` over a find-records (`GET_RECORDS`) step: use `HAS_ANY_OF`, `HAS_ALL_OF` or `HAS_NONE_OF`, because `IS` on a list means an exact match of the whole list. Verified 2026-11-13: `HAS_ANY_OF ["Served"]` on a one-record find is true exactly when that record is Served, and an empty list (nothing found) fails closed.
  - **Tokens are checked against the saved sample**, as with `workflow_update_node_inputs` (the "Reference validation" bullet below): every `{outputs.<nodeId>:::$.path}` must resolve in the referenced node's saved test sample. If the sample record has the value blank (a blank SELECT has no `.label`), the write is refused (2026-11-13, a record trigger whose sample had an empty status). Two ways out: give the trigger a sample that has the value, or set that filter in Studio, whose variable picker offers the path regardless of the sample. `workflow_test_node` takes no record id, and re-testing a record trigger returned the same record every time, so a re-test helps only once that record has the value.
  - **Branches** (per the tool's description, not exercised by us): a BRANCH node's conditions live on one FILTER per branch, so they are written with this tool too. Target the FILTER ids that `workflow_add_branch_node` (`newFilterNodeIds`) and `workflow_create_branch` (`newFilterNodeId`) return, never the BRANCH node. There is no else-branch: every branch whose condition is true runs, so an "otherwise" branch needs the negation of the others.
  - **How to check one:** read the workflow back with `workflow_get`, find the `paths` entry whose `fromActionId` is the filter, and read its `condition`. FILTER nodes cannot be run with `workflow_test_node`, so this read-back is the only check before a real run.
  - **`workflow_validate` is not a safety check for filters.** It returned `READY_TO_PUBLISH` for workflows whose FILTER had no condition at all (2026-11-13). It reports empty required inputs, unconnected integrations, broken references and failed tests, not conditions, so a bare filter that lets every run through passes it.
- **`LOOP_ACTION_GROUP`'s `loopVariables.items` must reference a plain array**, e.g. `$.records` — a `[*]` projection (e.g. `$.records[*].fields.X`) is rejected by the validator. Per-item references **inside** the loop use `{loopActionGroup.<id>:::loopVariables.items.fields.<fieldId>}` (use the bracket form for ids that start with a digit).
  - **Over a plain array of strings** (a `CUSTOM_CODE` node's `$.body.<key>`, say), the item *is* the value: reference it as bare `{loopActionGroup.<id>:::loopVariables.items}`, nothing after `items` (2026-09-19; accepted by the validator, not yet exercised by a run).
  - **References into the loop are rejected until the source node's saved sample holds at least one item** (the validator says so). Test the source node on a record that yields a non-empty array before wiring the steps inside the loop. The same check comes back at publish time: if a later test of the source node saves an empty array, `workflow_validate` and `workflow_publish` refuse ([Sending email from a workflow](#sending-email-from-a-workflow), 2026-12-14).
  - **To put a step inside the loop**, call `workflow_add_node` with `compositeNodeId: <loopNodeId>`. The step lands in the loop's own `actions` / `paths`, not the workflow's.
  - **The loop has a `loopCounter` input**, `{ start, end, step, maxIterations }`. `maxIterations` can be set over MCP and reads back (2026-09-19). We have not run a loop long enough to reach the cap.
  - **An empty loop does not stop the run** (recorded 2026-09-19). Zero items means zero iterations and a normal completion, and the steps after the loop still run. A guard stamp placed after a loop therefore fires even when nobody was emailed, and consumes the notice. A gate on the item count has to cover the loop and the stamp together; gating only the stamp leaves the guard unset, and the next edit sends again. Confirmed in a published run on 2026-12-14: 0 items, the loop ran 0 times, the run finished without error.
- **`workflow_update_node_inputs` batches validate against the STORED node state**, not the batch-in-progress — an update that depends on another update in the same batch fails validation. Split dependent updates into sequential calls.
- **`CUSTOM_CODE` contract** (2026-09-18/19; found by testing, documented nowhere we know of):
  - `inputData` must be a JSON **object**, name → value. The `[{key, value}]` shape other `KEY_VALUE_MAP` inputs take fails the run with `script_args must be an object.`
  - The code reads `inputData.<name>` and ends with a top-level `return { … }`; the body runs wrapped in a function.
  - **The engine wraps what you return:** the node's output is `{ body: <returned object>, statusCode: 200 }`, so downstream references read **`$.body.<key>`**, never `$.<key>`.
  - **The order of `inputData` keys is not kept.** The stored map came back reordered (2026-09-19). If the code must read some inputs after others, order them in the code (by key name, say), and assert on sets and counts in tests, not on order.
  - **There is no native split / list / array-from-text step.** `workflow_list_node_types` has none, and `TRANSFORM_DATA` takes per-field formulas rather than producing a list. Turning a text field of comma-separated addresses into an array a loop can walk takes a `CUSTOM_CODE` node.
  - Testing it: see the test-safety rules below.
- **Reference validation runs against saved samples** (2026-09-18/19). `workflow_update_node_inputs` checks every `{outputs.<nodeId>:::$.path}` reference against the referenced node's **saved test sample** and rejects a path that does not resolve there: `path "$.fields.<fieldId>.label" does not resolve against node "…"'s sample output`. A record trigger's sample is not yours to choose: re-running `workflow_test_node` on the trigger returns the same record every time. If that record has the field empty (a blank SELECT has no `.label`), the reference cannot be written over MCP at all. Studio's variable picker offers the path regardless of the sample, so add such a reference in Studio. `workflow_update_filter_node_condition` runs the same check on a filter's tokens (2026-11-13; see the FILTER bullet above).
- **Pass link fields bare.** A `[*].label` projection on a link field (`$.fields.<linkId>[*].label`) does not resolve when the link is empty, and kills the node. Pass the bare field (`$.fields.<linkId>`) into a `CUSTOM_CODE` node and read the labels in code (2026-09-19).
- **`workflow_replace_node` swaps a node's type in place and gives it a new node id** (2026-09-19). The node keeps its place in the graph, which is how a step can be rebuilt as a different type without deleting anything, but every `{outputs.<old id>:::…}` reference to it now points at nothing. Before replacing a node, read the workflow with `workflow_get` and search every input for its id: a node whose output is interpolated into an email body would leave those values blank. `workflow_replace_trigger_node` does the same to the trigger (2026-09-18): new id, so every reference to the trigger has to be re-pointed and the trigger re-tested, which is why it belongs right after `workflow_create`. Both leave the discarded node's sample behind in `nodeSamples`. Nothing references it and it changes nothing, no tool removes it, and it is not evidence that the current node was ever tested.
- **A workflow's own record write re-fires its record-updated trigger** (seen on a production workflow, 2026-09-01). When the trigger watches the table's last-modified field, the workflow's final write is itself an edit. Two guard patterns, both used in our builds:
  - **A send-once stamp:** a "…Sent" date field that the filter requires to be empty, written once at the end, outside any loop. It is the dedupe and the loop guard in one.
  - **Clear the request in the same write:** when the trigger reacts to a request field, the write that acts on it also empties it (`CLEAR_VALUE`), so the re-fire finds nothing to do.

  Never remove the guard, and never relax the filter to something that stays true after the write. Write the filter with `workflow_update_filter_node_condition` and read its path back (see the FILTER bullet above; until 2026-11-13 this said the filter had to be set in Studio).
- **Trigger scope** (2026-09-18):
  - `SOFTR_TABLES_RECORD_UPDATED`'s optional `updateField` takes a field of type **UPDATED_AT** (a last-modified field), not any field. A table without one cannot set it, and the trigger then fires on every edit of every record. It is a plain select input: `workflow_get_dynamic_input_options` rejects it.
  - **A trigger's view is a dynamic input.** `workflow_get_dynamic_input_options` listed a table's saved views for a "Record enters view" trigger, and the returned value re-pointed the trigger at a new view (2026-11-13). Make the view first with `database_create_view` ([Saved views](#saved-views)).
  - **A workflow has exactly one trigger**, and "Record added" (`SOFTR_TABLES_NEW_RECORD`) and "Record updated" (`SOFTR_TABLES_RECORD_UPDATED`) are separate trigger types, so reacting to both takes two workflows. Whether creating a record also emits an "updated" event is unknown; make the pair idempotent so it does not matter.
- **Record-write field modes** (written over MCP 2026-09-18). Each field in a Softr Database record write carries a `modificationType`. `ADD_VALUE` adds to a multi-value field (multi-select, multi-link) and keeps what is there; `REPLACE_VALUE` overwrites the whole value, so on a multi-link it drops every earlier link; `CLEAR_VALUE` empties the field (sent with `value: ""`). Use `ADD_VALUE` to give a record one more link or option. These write steps have not run yet (testing one performs the real write), so how `ADD_VALUE` treats a value that is already present is unverified.
- **A record write to the app's Softr Database Users table adds an app user** (2026-12-11): a row with an Email becomes a `NOT_INVITED` user in its Role's group at once, and deleting the row only deactivates that user. Details under [Application management tools](#application-management-tools).
- **`serialExecution: true`** in a workflow's configuration (set with `workflow_update_configuration`, confirmed by read-back, 2026-09-18) makes runs queue instead of overlapping. We set it on a workflow that appends to a multi-link field: two runs at the same moment would each read-modify-write the same array, and one append could be lost.
- **`continueOnError` is stored on the path, not on the node** (2026-09-19). Turned on with `workflow_update_node_continue_on_error`, it shows up as a `SUCCEEDED OR FAILED` condition on the node's outgoing `paths` entry. Without it a failed step ends the run, so a guard stamp after it never happens and the whole notice goes out again on the next edit. On the **last step inside a loop** the entry has the condition but **no `toActionId`**, and whether the engine reads that as "carry on with the next item" is unproven. Test it with one deliberately bad item mid-list and check that the items after it still ran.
- **Time-based sends** (a proof of concept, 2026-09-01): a formula field flips (to `"yes"`, say) on the target day, a filtered view picks up the records where it has flipped, and a "Record enters view" trigger fires when one enters.
- **Each workflow has its own `configuration.timeZone`.** In one workspace every MCP-built workflow read `UTC` and an older one `Europe/Athens` (2026-09-19). Read it with `workflow_get` before relying on dates, times or a time-of-day window inside a workflow.
- **Read publication state from `workflow_get`.** A workflow that was never published reads `enabled: false` and `enabledVersion: null` (2026-09-01); the one running workflow in the same workspace read `enabledVersion: 0` (2026-09-19).
- **Run history is readable over MCP** (exercised 2026-11-13). `workflow_list_runs` lists a workflow's runs, newest first, 20 per page (`offset` from `nextOffset`), and `workflow_get_run` returns one run with each step's input, output and error. On a published production workflow it showed 2 runs and the step where each stopped (the filter, both times), which is how to see what a live filter actually let through. Per the descriptions: only the published workflow records runs (tests from `workflow_test_node` / `workflow_test` are not runs), `FINISHED` does not mean every step succeeded (check `stepCountFailed`), runs older than the plan's log retention (7 to 90 days) are left out, and `workflow_get_run_step` reads one loop iteration (not exercised).
- **Test-safety rules** (which `testRunMode` means what in practice):
  - Record-**write** nodes (`SOFTR_TABLES_UPDATE_RECORD` etc.) are `REAL_ONLY` — **never test them against a production workspace**; the test performs the real write.
  - `SOFTR_SEND_EMAIL` is `MOCK_AND_REAL` — **always pass `mode: "mock"`**. Inside a loop even a mock test answers `BLOCKED` (2026-12-14); how to test a send there is under [Sending email from a workflow](#sending-email-from-a-workflow).
  - Triggers and `GET_RECORDS` are `REAL_ONLY` but read-only-safe; a record-updated / enters-view trigger test just samples an existing record.
  - `CUSTOM_CODE` is `REAL_ONLY` too, but a node whose code calls no integration and writes nothing is safe to test, and testing it is how you get the non-empty sample later references need (2026-09-19).

**Why this matters to block work:** Softr Workflows are now the Softr-native answer to the "block writes to its own table, backend cascades the rest" pattern — for **Softr Database backends** what [airtable-automations.md](airtable-automations.md) is for Airtable backends. See the cross-table alternatives in [../datasources/writing.md](../datasources/writing.md#cross-table-operations).

### Webhook workflows

Verified live 2026-12-11, on two production workflows with a `WEBHOOK` trigger, a `CUSTOM_CODE` step and a
`RESPONDED_TO_WEBHOOK` ("Respond to Webhook") step, called from a Zap.

- **The webhook URL is the only key to the workflow.** Anyone who has it can run the workflow, so keep
  it out of files, task notes and chat, and never write it, or the trigger's id, into a skill.
- **The trigger's output holds `body`, `query`, `files` and `header`.** Reference the caller's fields as
  `$.body.<key>`.
- **Test events are recorded only while the workflow is unpublished.** A test event sent with
  `workflow_test`'s `triggerSamples` gives the trigger the sample that later references are checked
  against ([Reference validation](#workflows) above), so send it before the first publish.
- **The MCP does not save the Response body of "Respond to Webhook".** `workflow_update_node_inputs`
  accepts the step's `body` input and reports it in `updatedInputs`, but does not store it. A bare
  `{outputs...}` token, a JSON template with tokens inside and a plain JSON literal were each tried:
  `workflow_get` showed no `body`, the run log's step input had no `body`, and the live HTTP reply had
  0 bytes. A node test of the step always shows `body: null`, so a test cannot show the problem either.
- **The Status code input does work.** It takes a token such as `{outputs.<code step>:::$.body.status}`,
  and live calls returned 200, 400, 404 and 409 from it. Response type Text answers with
  `content-type: text/plain`.
- **Design the caller around the status code.** The workaround used: the caller needs only the status,
  and a later workflow gets the keys the caller already has (an email, a name) instead of an id from
  the reply. The other way out is to type the body by hand in Studio; a later MCP edit of that step may
  drop it again (not tested). The caller then sees only a status, so the reason for a 400 or 404 is in
  the workflow's run log ([run history](#workflows) above).
- **Cost and speed.** A webhook run of one code step plus the reply cost 2 credits. Replies took 0.7 s
  (a 400 from the code step) to 1.8 s (a run that wrote records).

### Sending email from a workflow

Verified live 2026-12-14, on one production workflow of ours: a weekly schedule, a `CUSTOM_CODE` step
that builds the list of emails, and a `LOOP_ACTION_GROUP` over that list with one send step inside.
Credits are the run's `creditsConsumption` as `workflow_get_run` reports it.

- **Softr's own "Send email" costs 5 credits per email; Gmail's costs 1.** A run of the code step and
  one email through `SOFTR_SEND_EMAIL` used 6 credits. The same run with Gmail's "Send email"
  (`GMAIL_SEND_EMAIL`, through a workspace Gmail connection) used 2. The code step costs 1; the
  trigger and the loop step cost nothing, and a send that failed cost nothing too (a run whose only
  send failed used 1 credit). For bulk sends, use Gmail or another provider's send step: at 45 emails
  a week that is about 46 credits instead of about 226.
- **`SOFTR_SEND_EMAIL` does not send to example.com.** Postmark delivers Softr's emails, and every send
  to an `@example.com` address failed with "Unexpected error while sending Postmark email": in a
  published run, and in a real node test (`mode: "real"`) of the step from two different sender
  addresses. A real send test needs a real mailbox. Postmark's sink address,
  `test@blackhole.postmarkapp.com`, may work (not tested).
- **A send step inside a loop cannot be tested with `workflow_test_node`.** It answered `BLOCKED`, even
  with `mode: "mock"`: the loop "has no stored test iterations yet", and per-iteration samples come
  only from testing the loop in the workflow builder (the tool's message; not tried). Two ways that
  worked:
  - **A published run.** Point the send at a mailbox you own, set the schedule a few minutes ahead,
    publish, read the run with `workflow_get_run` (`workflow_get_run_step` with the loop's
    `iterationContext` gives one item's error), then unpublish and put the live inputs and schedule
    back.
  - **A temporary copy of the step outside the loop.** A step there can be node-tested with
    `mode: "real"`; that is how the example.com failure above was confirmed. Delete it afterwards.
- **An empty list at run time is fine.** A published run whose code step returned no emails ran the
  loop 0 times and finished without error, for 1 credit (the code step).
- **An empty list in the saved sample blocks publishing.** After a node test of the code step that
  returned 0 emails, `workflow_validate` answered `BLOCKED` with "The referenced bulk actions input
  list has no items" on each input of the send step that reads the loop item (`to`, `subject` and so
  on). `workflow_publish` runs the same check (its description says so). The check reads the saved
  sample, not the live data. Fix: test the step that feeds the loop with inputs that give at least one
  item (a test mode that sends only to you, say), then change its inputs to the live ones without a
  new test. For a `CUSTOM_CODE` step that is `workflow_update_custom_code` with the same code and the
  live `inputData`. The saved sample keeps its item, and `workflow_validate` then answered
  `READY_TO_PUBLISH`.
- **Look for a stray send step before publishing.** An extra Gmail "Send email" step, empty except for
  the Gmail account, stayed in the workflow, most likely from connecting the account in the builder.
  `workflow_publish` answered `BLOCKED` with "Required input 'to' is missing" (and `subject`, `body`)
  on that step's id, not the real send step's. Find it with `workflow_get` and delete it with
  `workflow_delete_node`.

## Per-application MCP servers

A separate product class from the workspace server (live-observed 2026-08-31 on two connected app servers): **one MCP server per published Softr app**, exposing that app's data to MCP clients. How these servers are provisioned/connected was not captured — check the app's settings in Studio or the official docs when setting one up.

**Tools (12):** `list_tables`, `describe_table`, `get_schema`, `get_records`, `get_record`, `get_linked_records`, `get_current_user`, `create_record`, `update_record`, `delete_record`, `batch_update_records`, `batch_delete_records`. These are this server's own names, last enumerated by us in late August 2026; the 2026-10-01 rename of the workspace server did not touch them.

**If the tool definitions arrive empty, do not conclude the server sent them that way.** Every definition of these tools our client ever recorded had a name-only description and an `{"type":"object"}` schema, the same signature as the stubs described [above](#the-array-argument-rejection-and-why-it-is-a-security-issue). Unlike the workspace stubs, these were stubs even at times when the same client held real workspace definitions, so their cause is not settled. Per Softr, these servers publish full schemas and descriptions. A tool with no arguments (`list_tables`, `get_schema`, `get_current_user`) works either way; before relying on one that takes arguments, start a fresh top-level session and check the loaded definition again.

**Live-observed semantics:**

- **The table catalog is derived from the app itself.** `list_tables` returns only tables a block on one of the app's pages is bound to, so an empty list means nothing is bound yet, not that the app has no data. Each entry's `tableId` and `tableName` came back as the same long `key=value` resource string (reported to Softr in September 2026; not among its 2026-10-01 fixes). Every table it does return comes with an `operations` array (`read` / `create` / `update` / `delete`) mirroring the app's configured actions — read-only tables genuinely appear read-only. Each table also carries `context.pages` (which app pages use it) and `operationLabels` (the app's actual button labels: "Add record", "Edit", "Delete").
- An app may connect **multiple distinct data sources**; always call `list_tables` first for the full catalog before concluding data doesn't exist.
- `get_current_user` exists, and combined with the action-scoped catalog this implies the server operates in an **app-user context** rather than the builder identity the workspace server uses (inferred — not confirmed by a live `get_current_user` call).
- **Field keys in records are field IDs, not labels** — same rule as everywhere in Softr DB land; on these servers the mapping tool is `describe_table` (not `database_list_fields`).
- Its `get_schema` returns a **richer field-type catalog than the workspace server's**: creatable types add ADDRESS, PROGRESS, TIME, DATE_RANGE, BUTTON; SELECT documents `choices: array<{id, label, color}>` + `allowToAddNewChoice`; LONG_TEXT documents TEXT|HTML|MARKDOWN formats; ATTACHMENT documents `fileType` + `showAs PREVIEW|BADGE`; PERCENT documents `showAs NUMBER|PROGRESS_BAR|PROGRESS_RING`. Read-only list matches the workspace server.
- **Documented conventions** (unlike the workspace server's silent caps): pagination is `page` (1-based) + `pageSize` (max 100) with `total` and `hasMore` in the response; timestamps are UTC `yyyy-MM-dd'T'HH:mm:ss.SSS'Z'` for reads AND writes (the workspace server has used the same format since 2026-10-01); errors return `{code, error, suggestion}` with machine-readable codes (NOT_FOUND, VALIDATION_ERROR, PERMISSION_DENIED, INVALID_REQUEST, INTERNAL_ERROR). Do not assume the workspace server's limits (200-record silent read cap, etc.) transfer here, or vice versa.
- Filter operators, as observed 2026-08-31, used the per-app naming (`GT`/`LT`/`GTE`/`LTE`, `DOES_NOT_CONTAINS`, `IS_WITHIN` relative dates, `IS_ONE_OF`/`IS_NONE_OF`, `HAS_ALL_OF`/`HAS_NONE_OF` (the latter flagged legacy in the schema), `INLINE_CONTAINS`) with per-operator supported-type lists. Per Softr the per-app operator names were realigned on 2026-09-09, so call this server's `get_schema` before building a filter rather than trusting either list — see the schema-drift caution in [Softr Database tools](#softr-database-tools).

**What they are NOT:** a delivery path for blocks. Per-app servers serve a published app's **data** at runtime; they cannot create, edit, or deploy vibe coding blocks — that stays on the workspace server.

## Two delivery paths for this skill

When generating a block, pick the delivery path by what's connected:

1. **WORKSPACE MCP server connected with Applications & Forms full access** (a per-application server does not count — it cannot create or deploy blocks; see the section above) — write the `.tsx` file locally first (it remains the source of truth and the reviewable artifact), then offer to deploy it directly: `vibe_coding_block_create` (or `vibe_coding_block_update_code` for edits), then `vibe_coding_block_connect_data_source` to wire up the data. Verify every push by its `sourceSha256` ([protocol](#verifying-a-push--the-deployed-source-is-the-only-proof)), and remember the action-permissions reset after every code push. Where a new block lands is not guaranteed ([Application management tools](#application-management-tools)): read the page back with `application_page_get`, and tell the user to drag a misplaced block into place in Studio. After deploying, link the Studio page (`https://studio.softr.io/applications/{applicationId}/pages/{pageId}`) and offer `application_preview` / `application_publish` — publish only when asked, and mind the [preview-link auth warning](#application-management-tools).
2. **No workspace MCP (or read-only access)** — classic path: write the `.tsx` file and have the user paste it into Studio's Vibe Coding editor, then connect the data source in the **Source** tab themselves.

Either way, never deliver code inline in chat (JSX character corruption — see SKILL.md workflow step 5).

## When the MCP is not installed

If the user hasn't installed the MCP (and doesn't want to right now), fall back to the schema-discovery methods documented per source:

- **Softr Database:** bundled CLI script — see [../datasources/softr-database.md](../datasources/softr-database.md#bundled-cli-script-get-softr-database); or the `tablespace-with-tables` network paste — see [../datasources/fields.md](../datasources/fields.md#field-inspector-block).
- **Airtable:** bundled `get-airtable-base` script — see [../datasources/airtable.md](../datasources/airtable.md#bundled-cli-script-get-airtable-base).
- **Other sources:** Field Inspector block and vendor workflows in [../datasources/fields.md](../datasources/fields.md#field-inspector-block).
