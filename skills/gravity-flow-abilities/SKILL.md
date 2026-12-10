---
name: gravity-flow-abilities
description: Workflow guidance for AI agents using Gravity Flow abilities via the WordPress Abilities API (MCP). Load this skill when interacting with any gravityflow/* MCP tools — triaging the workflow inbox, approving/rejecting entries, submitting user input, diagnosing stuck workflows, admin actions (cancel/restart/send-to-step), or workflow reports and activity. Provides status vocabulary, assignee-key semantics, sequencing rules, and pitfall avoidance that tool schemas alone cannot express.
license: GPL-2.0+
compatibility: Requires Gravity Forms as the MCP host (MCP enabled under Forms → Settings → MCP, with Gravity Flow's tools enabled in its metabox) and Gravity Flow 3.2+ contributing its abilities to that endpoint
metadata:
  author: gravityforms
  version: "0.4.2"
---

# Gravity Flow Abilities — Agent Skill

## Ability Routing

22 abilities. Select based on intent:

**Orient** → `system-info` (Flow version + workflow-enabled forms + `default_pages` for Workflow → Settings Inbox/Status/Submit — call this first), `system-step-types` (registered step types with `processable` flags)

**Triage** → `inbox-list` (pending tasks for the authenticated user, or another WordPress user with `user_id` when the caller has view-all), `inbox-count`. A WordPress user's inbox, not a role or an email.

**Search** → `status-search` (workflow entries filtered by form, workflow status, step, assignee, date range; paged). Use this for a role, an email, or one exact `assignee_key`.

**Diagnose** → `workflow-status-get` (one entry: final status, current step, live assignees with per-assignee statuses, per-step status map), `timeline-get` (entry history: who did what, when, with notes)

**Act** → `steps-process` (approve/reject/revert an approval step, or complete a user-input step, with note and field values; delegated `assignee_key` accepts `user_id|…`, `role|…`, or `email|…`), `timeline-note-add` (annotate an entry's workflow timeline)

**Unstick (admin)** → `steps-restart` (mildest), `workflow-send-to-step`, `workflow-restart`, `workflow-cancel`

**Step configuration (read)** → `steps-list` (a form's steps in order, including `workflow_start` first and `workflow_complete` last; optional `entry_id` adds per-entry statuses), `steps-get` (one step's stored settings for allowlisted types and for `workflow_start` / `workflow_complete`; a step of another type returns the summary only. A secret value is returned as `[redacted]` — never send `[redacted]` back in an update; ask the user for the real value)

**Build (write)** → `system-step-type-schema` (settings schema for one type — call FIRST), `steps-create`, `steps-order` (place one step immediately after another), `steps-update` (partial merge; also toggles `is_active` to deactivate/reactivate a step — the reversible alternative to delete), `steps-delete`

**Analyze** → `reports-get` (aggregate completion counts and durations across 7 scopes), `activity-list` (recent workflow event feed — the audit view)

All ability names use format `gravityflow/{area}-{action}`; as MCP tools they appear hyphenated (`gravityflow-inbox-list`) on Gravity Forms' endpoint, alongside the `gravityforms-*` tools.

**Step writes are allowlisted.** Each step type declares its own support. The `step_type` enum of `steps-create` is the create allowlist on this site; the enum of `system-step-type-schema` is that list plus `workflow_start` and `workflow_complete`. `system-step-types` lists every registered type, including ones you cannot create. `approval`, `user_input`, `notification`, `choice_routing` and `update_user` are always on the create list. A feed add-on step type is on it while its add-on is installed, active and supported on the site: the step selects existing feeds of that add-on (`settings.feed_{id}`); how the feed was created is immaterial. `post_update`, `salesforce`, `twilio` and `zapier` are on the list with their extra settings. `paypal_checkout_capture`, `slicedinvoices` and `wp-e-signature` are not; configure those in the Flow admin UI. A refused type returns an error naming the current list. An `update_user` step also needs the `edit_users` capability for `steps-get` (settings), `steps-update` and `steps-delete`. `steps-order` does not change step settings: it can place any other step after `workflow_start`; `workflow_complete` stays last. Pass the numeric ID of the `workflow_start` row from `steps-list` as `after_step_id` to put a step first. Never attempt to create or modify workflow steps via `gravityforms/feeds-*` — Flow refuses generic feed tools targeting its steps (on WordPress 7.1 and later) and redirects you to `gravityflow/steps-*`.

**Start and Complete steps (`workflow_start` / `workflow_complete`).** Flow creates one of each when a form gets its first step. They stay first and last, and stay active. `steps-list` includes both (Complete last). `steps-update`, `steps-get`, and `system-step-type-schema` work on them. `steps-create`, `steps-delete`, `steps-order` (as `step_id`), and `is_active` do not. Writable keys = whatever the schema returns. Keys not in the schema are unknown.

Flow: `steps-list` → the row with `type` `workflow_start` or `workflow_complete` → `system-step-type-schema { step_type, form_id }` → `steps-update { step_id, ... }` → confirm with `steps-get`. Start's Workflow Condition is not a step condition: an entry that does not match **never enters the workflow** (a step condition only skips that step) — confirm that intent with the user. A Start schedule holds new entries before the first step; changing settings while entries wait on Start needs the in-flight confirmation like any other step. To keep a workflow from running, deactivate its other steps or use a Workflow Condition — never try to deactivate Start.

## Division of Labor: Flow vs Forms

Gravity Flow abilities return **entry IDs and workflow state — never entry field values**. Hydrate entry data with `gravityforms/entries-get`. Both toolsets are served by Gravity Forms' single MCP endpoint, so they are always available together:

- `gravityflow/*` — workflow: inbox, statuses, assignees, timeline, processing, admin actions, reports
- `gravityforms/*` — data: entry field values, form structure, submissions, notes

**Etiquette rules (important):**
- Never edit workflow-relevant fields via `gravityforms/entries-update` while an entry is mid-step — assignee resolution and conditions will silently desync. The one sanctioned exception is the reassignment recipe below.
- Never touch Flow steps via `gravityforms/feeds-*`.
- Workflow entry-meta keys are a legitimate escape hatch in `gravityforms/entries-search` `field_filters` when `status-search` filters aren't enough — see [references/status-reference.md](references/status-reference.md).

## Access Modes

Gravity Forms is the MCP host; Flow contributes its tools to GF's endpoint. Everything is gated in **Forms → Settings → MCP**, in the **Gravity Flow** metabox below Gravity Forms' own tools:

1. **Enable MCP** (Gravity Forms' master switch, default off) — gates the whole surface. When off, no `gravityflow/*` (or `gravityforms/*`) ability is exposed or callable.
2. **Per-tool checkboxes** (default: every tool off) — Flow's metabox splits its tools into **Read-only** and **Write** columns; a tool is exposed and callable only when its box is checked. There is no blanket "read access."

**Read-only group** (each opt-in): `inbox-list`, `inbox-count`, `status-search`, `workflow-status-get`, `timeline-get`, `steps-list`, `steps-get`, `system-info`, `system-step-types`, `system-step-type-schema`, `reports-get`, `activity-list`

**Write & destructive group** (each opt-in): `timeline-note-add`, `steps-process`, `steps-restart`, `workflow-send-to-step`, `workflow-restart`, `workflow-cancel`, `steps-create`, `steps-update`, `steps-order`, `steps-delete`

A tool added by a Flow update starts off and must be enabled the same way. The step type list of `steps-create` is read when the tools register, so after an add-on is activated or deactivated, refresh the tool discovery; reconnect if the client keeps cached schemas.

If a tool is absent from discovery or a call is permission-denied, the admin has not enabled that specific tool (or Gravity Forms' MCP is off), or your user lacks the capability. Do not attempt workarounds — tell the user to enable the exact tool in Forms → Settings → MCP (the Gravity Flow metabox), or which capability is missing.

**Admin-screen handoff URLs** (when a change needs the Flow admin UI, give the user a direct link): step settings live at `{site}/wp-admin/admin.php?page=gf_edit_forms&view=settings&subview=gravityflow&id={form_id}&fid={step_id}` — build these from `steps-list` output when recommending manual configuration.

### Endpoint

Flow's tools ride Gravity Forms' MCP endpoint — there is no separate Flow endpoint. On GF's dedicated endpoint (`/wp-json/mcp/gravityforms`) each tool is listed directly (`gravityflow-steps-process`) with full JSON Schemas, alongside the `gravityforms-*` tools. In GF site-endpoint mode the same abilities appear through the site MCP server's `discover-abilities` / `execute-ability` meta-tools. Same abilities either way; only transport differs.

## Acting User Model

MCP authenticates as a real WordPress user (application password). Every ability acts as that user — there is no "act as user X" input.

- **Inbox is personal by default.** `inbox-list` / `inbox-count` without `user_id` (or with the authenticated user's own id) return tasks whose **resolved** assignee is that user or one of their roles. That includes steps configured with `assignee_field` / `assignee_user_field` / `assignee_role_field` once those fields have resolved. Different credentials = different inbox.
- **Another user's inbox** (`inbox-list` / `inbox-count` with `user_id`) is a read of that WordPress user's pending set, matching the web inbox. It requires `gravityflow_status_view_all` in addition to `gravityflow_inbox`. It is not impersonation. Each list item includes `assignee_keys` (`user_id|{id}` and/or `role|{slug}`) — pass one of those to delegated `steps-process`. A role-only row cannot be processed as `user_id|{id}`. It does **not** include tasks whose resolved assignee is an email address, even if that address matches the WordPress user's account email.
- **Which lookup.** A WordPress user's inbox (that user plus their roles) → `inbox-list` / `inbox-count` with `user_id`. A role, an email, or one exact key → `status-search` with `assignee_key` and `status: "pending"`. Do not add inbox counts across users: a role-assigned entry appears in every matching user's inbox.
- **Age is client-side.** There is no waiting-since filter. Page `inbox-list` and keep rows whose `workflow_timestamp` (UTC; the last workflow update of the entry, normally when it reached the current step) is older than the cutoff. `total_count` is the full inbox, not the aged subset. `inbox-count` answers "how many outstanding." Skip rows whose `step_id` is 0 (no current step; leftover assignee meta) or confirm with `workflow-status-get` before acting.
- **Processing as self** requires the authenticated user to be a *pending assignee* on the entry's current step — the same rule the web inbox enforces.
- **Delegated processing** (`steps-process` with `assignee_key`) acts on behalf of another pending assignee (`user_id|…`, `role|…`, or `email|…`). It requires workflow-admin permission (`gravityflow_admin_actions`) AND a `note` explaining why. The action is dual-attributed: the timeline note names both identities (`[On behalf of X (key)] …`) and the activity feed records a `delegated` event. A delegated action is never indistinguishable from the assignee acting themselves.
- **Entry visibility:** entry-scoped abilities (`workflow-status-get`, `timeline-get`, `timeline-note-add`, `steps-list` with `entry_id`) succeed only when the user holds the **`gravityflow_status_view_all`** capability, is the entry's submitter, or is a current/past assignee. An invisible entry returns the same error as a nonexistent one — do not retry or enumerate; verify existence via `status-search` or ask the user. To let someone (e.g. a manager) see *other* users' entries without making them a WordPress administrator, the answer is to grant `gravityflow_status_view_all` to their role — that exact capability, never a broader role. (The MCP surface exposes no role/capability directory, so you cannot enumerate which roles already hold it; name the capability and how to grant it.)
- **Never report absence without verifying.** `system-info`'s workflow-form list is a *summary* — a form not obviously matching the goal there is NOT proof it lacks a workflow or doesn't exist. Before telling the user "no such form/workflow/step," confirm: call `steps-list { form_id }` on the candidate form (workflow-enabled forms have steps) or `status-search`. Concluding absence from a single `system-info` read is a failure mode; the target is usually discoverable with one more read.
- **Workflow content lives in the steps, not just the form.** When a request concerns instructions, notifications, assignees, due dates, or any per-step content ("update the dates", "add instructions", "who is assigned", "which notifications go out"), enumerate the workflow with `steps-list` then `steps-get` on each step — form-level settings (title, form schedule, form notifications) are only part of the surface. Editing the form and stopping there, then claiming the request is complete, is a failure mode: the step layer (step instructions, assignee/reject notifications, step schedules and due dates) usually holds most of what the request targets. Sweep every step before reporting done.

## Core Workflows

### Triage and act (the primary loop)

1. `inbox-list` → pending tasks with `entry_id`, `form_id`, `step_id`, `step_name`, `step_type`, `submitter`, `workflow_timestamp`, `due_date`, `assignee_keys`
2. Hydrate details as needed: `gravityforms/entries-get { entry_id }`
3. `steps-process { entry_id, status, note }` — always include a `note`; approvals without context are poor audit trail
4. Check the response: `step_status` confirms your action; `final_status` + `current_step_id` show where the workflow went next

Sort/prioritize by `workflow_timestamp` (the last workflow update, normally when the task started waiting), not `date_created` (when the entry was submitted).

### Diagnose and unstick ("where is entry 512 stuck?")

1. `workflow-status-get { entry_id }` → current step, how long pending, live assignees and who hasn't acted
2. `timeline-get { entry_id }` → what already happened, in whose hands it stalled. A webhook step writes its request URL into the timeline note (the site filter `gravityflow_webhook_url_in_note` hides it); do not repeat a URL that carries a key from a timeline note.
**Where admins get step IDs:** `steps-list` requires the step-builder permission, which workflow admins often lack. The per-step map in `workflow-status-get` (`steps[] { id, name, type, status }`) is the intended step-ID source for send-to-step targets. A step that an entry left through `workflow-send-to-step` shows status `cancelled` there.

**When some tools are permission-denied, fall back — do not give up.** The denial of ONE tool is never the end of diagnosis; there is almost always another route:
- `inbox-list` denied → `status-search` (find pending entries by form/step/assignee) → `workflow-status-get` on a specific entry.
- `steps-list`/`steps-get` denied (step-builder permission) → `workflow-status-get` gives the per-step map, current step, assignees, and approval policy for any visible entry; `system-step-types` gives type capabilities.
- Can't find the form by guessing IDs → `system-info` lists every workflow-enabled form with its title; match the user's description against those titles, then `steps-list`/`status-search` on the match.
Only conclude "not discoverable" after the accessible routes are exhausted, and name the exact missing permission rather than inventing a cause. Never diagnose the MCP integration as "disabled" — if a tool call fails to connect, that is a transient client issue; retry.

3. Escalate mildest-first (all admin-gated):
   - `steps-restart` — reset the current step's assignee statuses and re-send notifications. Use when the assignee missed/lost the notification.
   - `workflow-send-to-step { step_id }` — jump to a specific step; the current step's pending assignees are discarded. Use to skip a broken/unnecessary step.
   - `workflow-restart` — reset EVERY step status and reprocess from the top. Nuclear; requires confirmation phrase.
4. Etiquette: after any admin intervention, `timeline-note-add` explaining what was done and why.

**Recovering entries that skipped a step (no-assignee auto-complete).** When a step shows "No assignees" in the timeline and entries sailed past it (common after an assignee user is deleted or a field-resolved assignee is blank; an existing role with no members still counts as an assignee), workflow-restart is the WRONG tool — it resets everything and, if the step still has no valid assignee, the entries skip it again. The correct recovery: (1) fix the step's assignees first (via the step settings UI, or `steps-update` if the type is allowlisted) so the step has a real assignee; (2) THEN `workflow-send-to-step` each affected entry back to that step. Identify the affected set precisely (e.g. filter by the field that gated the step) rather than sweeping every entry. This needs a human decision on WHO the new assignee should be — stop and ask for that if it is not given.

**Cancel vs restart:** `workflow-cancel` ends the workflow (assignees purged, entry kept, `final_status: cancelled`); `workflow-restart` starts it over. Cancelling is not deleting — the entry survives and can be restarted later.

**Confirmation echo-back:** `workflow-cancel` requires `confirmation: "CANCEL WORKFLOW {entry_id}"`; `workflow-restart` requires `confirmation: "RESTART WORKFLOW {entry_id}"`. On a mismatch the error returns the exact expected phrase — echo it back precisely. Always confirm with the human before these operations.

**Confirmation phrases are NOT self-authorization.** The echo-back exists so a human's "yes" gates the action — it is not a formality you satisfy on your own. Never construct and send a destructive confirmation in the same breath as discovering the operation; the user must have explicitly asked for THIS specific destructive action first. If they have not, stop and state exactly what you would do and what confirmation you need. This applies to every destructive tool: `workflow-cancel`, `workflow-restart`, `steps-delete`, `steps-order` and `steps-process` rejections/reverts.

**Never use writes to discover.** Do not reject, delete, cancel, or restart anything to "find out" how a step is configured or what a validation rule is — that mutates real workflows and real entries. Discovery is always read-only: `steps-list`, `steps-get`, `system-step-type-schema`, `workflow-status-get`, `status-search`. If a config read is permission-denied, report that; do not substitute a destructive probe.

### Search

`status-search` filters: `form_id`, `status` (workflow final status), `step_id`, `assignee_key`, date range, paging. With the `gravityflow_status_view_all` capability it spans all entries; without it, results are silently limited to the user's **own submissions** — if results look incomplete, that's why (tell the user which permission is missing rather than retrying). Exact `assignee_key` (`user_id|123`, `role|editor`, `email|a@b.com`) matches that one pending key; it does **not** expand a WordPress user's roles, so it is not a substitute for `inbox-list { user_id }`. `assignee_status` `pending` (the default) can match finished workflows with leftover assignee meta — pass `status: "pending"` as well for in-flight entries only.

**Email-field assignees** (token-link actors, no WordPress login) are found with exact-key search, not a user inbox:

1. `status-search { form_id, status: "pending", assignee_key: "email|a@b.com" }` (view-all)
2. `workflow-status-get` on each entry if you need the current step type; `steps-get` for the editable fields of a user input step
3. Delegated `steps-process { entry_id, assignee_key: "email|a@b.com", status, note }` (`gravityflow_admin_actions`)

Do not assume a WordPress user whose account email is `a@b.com` will see those entries in `inbox-list { user_id }`.

For filters `status-search` doesn't offer, use `gravityforms/entries-search` with workflow meta keys as `field_filters` — key table in [references/status-reference.md](references/status-reference.md).

### Reassignment (sanctioned recipe)

There is no reassign ability. For steps whose assignees resolve from an entry field (assignee field, user field, email field), reassignment is exactly two calls:

1. `gravityforms/entries-update { "entry": { "id": 787, "3": "pat@newco.com" } }` — the entry ID goes INSIDE the entry object; set the assignee field (here field 3) to the new user/email
2. `gravityflow/steps-restart { entry_id }` — re-resolves assignees from the updated field and re-sends notifications (email assignees get a fresh token link)

This is the ONE sanctioned exception to "don't edit workflow fields mid-step," and it only works for field-resolved assignees. For steps with fixed user/role assignees, change the step configuration with `steps-update { step_id, assignees }` — that reroutes every in-flight entry on the step and needs the count-bearing confirmation (see the build playbook).

### Building workflow steps

**Build it — don't just describe it.** When asked to set up a workflow, actually create the steps; do not stop at a design and ask permission to proceed. If a detail you genuinely can't know blocks *one* setting — the exact user/role to assign, a real URL — still build the full structure with a defensible placeholder (the closest matching `role|…`, or a clearly-named stand-in) and hand off ONLY that specific detail, with the exact `steps-update` call that finalizes it. Producing a plan while creating nothing fails a build request. (This is different from a pure *feasibility* question — see below — where you answer and mutate nothing.)

1. `system-step-type-schema { step_type, form_id }` — the settings vocabulary for the type. The output has `first_class_inputs` (the top-level inputs this type accepts), `settings` (one descriptor per setting, listing only the properties that have a value) and `row_shapes` (the shape of each row of a list setting, such as routing rules). **Unknown settings keys are rejected on create/update (nothing saves), so never guess keys.** A first-class input the type does not have — `assignees` on a notification or choice-routing step — is refused with `gravityflow_step_input_not_supported`; the type has no such setting, so read its schema for the setting that applies (an approval step takes `settings.destination_approved` and `settings.destination_rejected`). The `update_user` schema is large — request it only when you build that type.
   **Feed add-on steps:** the schema lists one `feed_{id}` checkbox per active feed of that add-on on the form; `settings: { "feed_{id}": "1" }` selects it. Create the feed first with `gravityforms/feeds-create`. A Zapier step selects feeds of another form through `zapier_form`; to switch forms on `steps-update`, send the new `zapier_form` and a feed of that form and do not resend the old feed key.
   **Mapping rows** (Salesforce, Zapier, Post Update, Twilio): a row's `key` must be one of the schema's key choices, or `gf_custom` with the text in `custom_key`; a row's `value` must be a choice of that key when the schema lists choices for it (`value.choices`), or `gf_custom` with the text in `custom_value`; a key without value choices takes text. A raw key or a value that is not one of the listed choices is refused with `Invalid field mapping`, naming it.
2. `steps-create { form_id, step_type, step_name, assignees, destination_complete, condition, settings }` — first-class inputs cover the common cases; everything else goes in `settings`. Assignees use `type|id` keys; the internal assignee-source discriminator is handled for you. New steps append to the end of the workflow. `condition` (a GF conditional-logic object `{actionType, logicType, rules}`) gates whether the step runs; `destination_complete` is Next Step — where it goes when it runs (`next` = next in the list).
   **Step names.** `step_name` is the label people read in inbox Step column, entry details workflow box, timeline notes, etc. Before `steps-create` or a rename on `steps-update`, read `steps-list` and keep the name unique on that form, including `workflow_start` and `workflow_complete`. Compare case-insensitively. If the name you are about to save matches another step, say so. When the user names the step, use that name. If it duplicates another step, still use it and say so once. When they do not provide, name the step based on business goal in their terms: a verb plus one to three words, or the goal itself, so two similar steps stay distinct.
   Good: Review student application, Assess project deliverables, Funding Evaluation, Triage Incident. Leave the step type (`Approval`, `User Input`, `Notification`) and status (complete, pending) out of a name you choose.
   **Choice Routing vs step condition + Next Step.** Default to `condition` and `destination_complete`. Create a `choice_routing` step only in the cases below — not as the generic branching tool.
   - **Use `choice_routing`** when one dropdown/radio value selects among more than two next steps, or when the two correct next steps are so far apart in workflow order that every step between them would need the same condition.
   - **Do not use `choice_routing`** to skip an optional stretch, or to choose among fewer than three next steps (unless that far-apart case). Put `condition` on the steps that should not run, in list order, and leave Next Step as `next` on the step that does run.
   When the type is `choice_routing`, `settings.routing_field` is a dropdown or radio field of the form and `settings.routing_rules` map choice values to `next`, a target step ID or `complete`; the rule shape is in `row_shapes`.
   **Schema and steps-list are form-state-dependent.** `system-step-type-schema` choices — and which settings exist — depend on the form as it is now (steps, fields, feeds). Destination enums, Next Step options, and `steps-list` order/destinations go stale when a step is created, updated, or deleted. After any of those, re-read schema for types that depend on the form, then `steps-list`, before further configure-or-verify. Do not treat an earlier snapshot as complete. Approval revert setting is  a clear case example where the revert setting is absent from `approval` until a `user_input` step exists.
   **Explicit-route steps must be skipped on every other path.** `next` follows list order. A step reached only by an explicit destination (Approval `revertValue`, a reject destination, a choice-routing target) can still be run if some other outcome's Next Step is `next` and that step is next in the list. After wiring such a destination, a fresh `steps-list` must show that Start / approve / reject / complete (as applicable) do **not** land on it via `next`. Two approaches to skip a revert-target User Input (pick destinations that satisfy the invariant; do not default to one):
   - **User Input after Approval.** Isolates settings to the two steps. Approval `destination_approved` / `destination_rejected` skip past the User Input (`complete`, or the step after it). User Input `destination_complete` returns to Approval. Revert still targets that User Input.
   - **User Input before Approval.** Closer to "revert back" in list order, but predecessors must skip it — including `workflow_start` when User Input is first. User Input `destination_complete` still returns to Approval.
   A validation error has the code `gravityflow_step_settings_invalid`; `data.fields` maps each setting key to its message, and an unknown key keeps the name you sent. Nothing was saved — fix each named setting and retry.
3. Verify with `steps-list` — check order and destinations. Use a fresh list after create, update, or delete; do not reuse an earlier snapshot.
4. `steps-update { step_id, ... }` — partial merge; a step's type is immutable. **When entries are in flight on the step, a change of settings is blocked until you echo `UPDATE STEP {id} AFFECTING {n} ENTRIES`** (an `is_active` change alone needs no phrase; a settings error is reported before the phrase is requested) — and changing assignee settings or routing conditions re-resolves the assignees of ALL of those entries (new assignees are added as pending, removed ones are dropped; the assignee notification is not sent again). If the user's request itself already specifies the change ("assign it to the finance role"), that IS the authorization — echo the count-bearing confirmation and proceed, reporting the blast radius in your summary. Only stop to confirm when the request leaves the decision open or the in-flight impact plainly exceeds what the user described.
5. `steps-order { step_id, after_step_id }` — place a step immediately after another. Both IDs come from `steps-list`. `workflow_start` and `workflow_complete` cannot be moved; pass `workflow_start` as `after_step_id` to put it first; `workflow_complete` stays last. **When the form has pending entries, a real move is blocked until you echo `REORDER STEP {id} AFTER {after_id} AFFECTING {n} ENTRIES`.** If the user's request itself already specifies the move, that IS the authorization — echo the count-bearing confirmation and proceed, reporting the blast radius in your summary. Only stop to confirm when the request leaves the decision open or the in-flight impact plainly exceeds what the user described.
6. **Deactivate instead of delete when the intent is "stop this step from running."** `steps-update { step_id, is_active: false }` pauses a step reversibly — its config and history are kept and it can be switched back on with `is_active: true`. A bare toggle needs no confirmation phrase. The workflow **skips** a deactivated step from then on: entries that reach it later go past it. Entries already waiting on the step stay there until they are processed or moved with `workflow-send-to-step`, and an entry that went past does not come back when the step is activated again. This is the safe, undoable alternative; reach for delete only when a step must be permanently removed.
7. `steps-delete { step_id, confirmation }` — **permanent, no undo.** The delete is refused while active entries sit on the step (`gravityflow_step_entries_in_flight`, with the count) and while other steps route to it through a destination, a revert setting or a choice-routing target (`gravityflow_step_referenced`, naming them). No confirmation phrase overrides these two blocks: move the entries with `workflow-send-to-step` (deactivation does not move them), and update the referencing steps first. Then delete with `DELETE STEP {id} FROM FORM {form_id}`.
8. **Loops.** A destination can point to an earlier step. Flow supports a loop of steps that need no user (notification, webhook) only when a condition ends it; a loop without an end condition does not stop. After a build, check every destination with `steps-list`.

Most validation errors name the concrete problem (unknown keys, invalid assignee, bad destination, invalid enum value) — fix exactly what it names and retry.

**Notification recipients must be valid assignee keys — there is no `submitter` recipient.** To email the person who submitted the entry (e.g. a reject notification telling an applicant the outcome), route the notification to the submission's **email field** (`email_field|{id}`) — never a bare string like `"submitter"`. The selected recipients of an enabled notification are validated on save (`gravityflow_step_settings_invalid` names the bad key); a recipient of a notification that is switched off is not checked. So after configuring any step or reject/revert notification, confirm the recipient resolves to a real `type|id` / `email_field` target, and never report "the submitter will be notified" unless the recipient is a valid resolvable key. On a form that requires login, `entry|created_by` addresses the submitter's WordPress account. When the submitter is anonymous and no field captures the email, that's a genuine gap to hand back to the user — not something to paper over with a `submitter` placeholder.

**Email assignees need a front-end inbox link.** `email_field|{id}` assignees have no wp-admin access. Before writing `{workflow_entry_link}`, `{workflow_entry_url}`, or the other Flow URL merge tags (`workflow_inbox_*`, `workflow_approve_*`, `workflow_reject_*`, `workflow_revert_*`, `workflow_cancel_*`) on create/update:

1. Resolve a front-end page, in this order: (a) the request names a page (ID, URL, or title you can match); (b) sibling steps on this form already use `:page_id='N'` in a notification message (`steps-get`); (c) `system-info` → `default_pages.inbox` (a real page object, not `null`).
2. Canonical tag when a page ID is known: `{workflow_entry_link: page_id='123'}` — quoted, with a space after the colon; the unquoted `{workflow_entry_link:page_id=N}` form is also parsed.
3. If a page-reading tool exists (WordPress MCP / REST / another agent page tool — **not** Gravity Forms MCP): inspect the candidate for a `gravityflow/inbox` block or `[gravityflow page="inbox"]` shortcode. Form filter is the block's `selectedFormsJson` or the shortcode `form` (alias `form_id`) attribute; `forms` belongs to the submit page. Empty filter = all workflow forms (OK). A non-empty list that excludes this `form_id` is the wrong page — pick another resolved candidate or call it out. If no page-reading tool is available, skip this check and say so in the response.

When no front-end page can be resolved: still create/update the step, including `{workflow_entry_link}` so the notification is ready once a page exists. Call out that the generated link will be `/wp-admin/admin.php?page=gravityflow-inbox` and email assignees cannot use it. Hand off the missing action: set Workflow > Settings > Inbox, or supply a `page_id` for `{workflow_entry_link: page_id='N'}`, plus `[gravityflow page="inbox"]` / the inbox block. Do not invent a page ID.

When sibling steps disagree on `page_id`: use the one named in the request, else the most common on the form, and call out the conflict.

### Feasibility and design questions

When the user is asking whether something is possible, or how they would build it — **answer first, mutate nothing.** Do not create forms, steps, or entries to "demonstrate"; unrequested writes on a consultation are a failure. Read state where it helps (system-info, steps-list), confirm capabilities from [references/feasibility.md](references/feasibility.md), **always include the relevant documentation links from that reference's verified list** (feature claims without a doc link are incomplete answers), ask the narrowing questions, and set scope expectations for large builds.

### Analytics

- `reports-get { scope }` — scopes and required params: `all_forms` (per-form), `form` (per-month, needs `form_id`), `form_by_step` (needs `form_id`), `step_by_assignee` (needs `step_id`), `form_by_assignee` (needs `form_id`), `all_forms_by_assignee`, `assignee_by_month` (needs `assignee_key`). Defaults to the last 6 months. Rows carry `count` and `avg_duration_secs` plus scope-specific identifiers; durations are **seconds** — convert to human units when reporting.
- `activity-list` — newest-first event feed (workflow/step/assignee lifecycle), filter by `objects`, `form_id`, `limit` (default 50, max 400). Use for "who approved what today." Delegated actions appear as assignee `delegated` events where `display_name` is the acting admin and `assignee_key` is who they acted for.
- Pattern: `reports-get` finds the aggregate problem (slowest approver), `status-search` finds the concrete backlog behind it.

## Processing Rules (steps-process)

Full detail in [references/processing.md](references/processing.md). The essentials:

- **Only `approval` and `user_input` steps are processable.** Anything else (notification, webhook, feed add-on steps…) returns `gravityflow_ability_operation_not_supported` — those steps complete on their own; if one is stuck, use the unstick ladder instead.
- **Valid `status` by step type:** approval → `approved` | `rejected` | `revert` (revert only if the step has reverting enabled); user_input → `complete` | `in_progress` (save progress without completing; only when the step's Save Progress setting is on, else `in_progress_disabled`).
- **Note requirements:** approval steps can be configured to REQUIRE a note on reject/revert. On that validation error, retry the same call with a `note` — COMPOSE the note yourself from the user's stated rationale (policy reference, reason, context); if they gave none, a brief professional note stating the action and who requested it is correct. Do not stall the action to ask for note wording. Delegated calls always require a note.
- **`field_values`**: keys are `input_{field_id}` / `input_{field_id}_{sub}` (a dotted sub key is accepted too). Only the fields the step lists as *editable* for the acting assignee are writable — anything else fails closed with an error naming the editable field IDs. An approval step accepts them only when it has editable fields configured.
- **Double-submit** → refused with no state change: `gravityflow_ability_not_pending_assignee` when you act as yourself, `invalid_assignee` for a delegated key whose assignee already acted. Do not retry. Do not replay a successful call either: the entry may be on a later step by then, and the call acts on the current step.

## Status Vocabulary (essentials)

- **Workflow final status:** `pending` (in flight), `cancelled`, or — on completion — the status set by the last step that sets one (approval steps do; a trailing notification step does not change it): `approved`, `rejected`, or `complete`. A finished workflow is NOT always `complete`; treat all three as terminal.
- **Step statuses:** `pending`, `queued` (reached, waiting for its schedule), `complete`, plus type-specific `approved` / `rejected` / `revert`.
- **Assignee keys:** `type|id` format — `user_id|5`, `role|editor`, `email|pat@example.com`.
- **Configured ≠ actual:** a step's configured assignees (from `steps-get`) may be field-resolved (`assignee_field`, `email_field`, …) and resolve per entry at runtime. To know who can act on an entry NOW, read `workflow-status-get`, never `steps-get`.
- **Email assignees** without a WordPress account act via signed token links in notification emails — they cannot act via MCP, and no credential will give an agent their inbox. Those links must target a front-end inbox page (`{workflow_entry_link: page_id='N'}`); see the build playbook.

Full vocabulary, per-assignee meta, and the entries-search escape hatch: [references/status-reference.md](references/status-reference.md).

## Flow Field Types

Flow adds form fields that feed workflows. `gravityforms/system-field-types` lists them; this is what they store and how a step uses them:

- **User** (`workflow_user`): stores one WordPress user ID. As a step assignee source it is `assignee_user_field|{field_id}` and resolves to `user_id|{value}`.
- **Role** (`workflow_role`): stores one role slug. Assignee source `assignee_role_field|{field_id}`, resolves to `role|{value}`.
- **Assignee Select** (`workflow_assignee_select`): stores one full key (`user_id|5`, `role|editor`, …). Assignee source `assignee_field|{field_id}`, resolves to the stored key.
- **Multi User** (`workflow_multi_user`): stores a JSON array of user IDs. Assignee source `assignee_multi_user_field|{field_id}`, resolves to one `user_id|…` assignee per ID.
- **Email** (a Gravity Forms email field): assignee source `email_field|{field_id}`, resolves to `email|{address}` — a token-link actor, see Status Vocabulary.
- **Discussion** (`workflow_discussion`): a threaded note field for user input steps; it stores a JSON list of timestamped comments and is not an assignee source.

Field-resolved assignees resolve per entry when the step starts. `steps-get` shows the source key; `workflow-status-get` shows who it resolved to. The reassignment recipe above works for all of them.

## Key Pitfalls

| Mistake | Consequence | Prevention |
|---|---|---|
| Skipping `system-info` at session start | Wrong form IDs, missed workflow forms | Call it first — it maps the workflow landscape |
| Reading `steps-get` to decide who should act on an entry | Field-resolved assignees differ per entry | Use `workflow-status-get` for live assignees |
| `steps-process` on a notification/webhook/feed step | `gravityflow_ability_operation_not_supported` | Check `step_type` first; only approval and user_input are processable |
| Expecting `final_status: complete` for every finished workflow | Finished workflows record `approved`/`rejected` too | Treat `approved`, `rejected`, `complete` as terminal; `pending` means in flight |
| Editing workflow-relevant entry fields mid-step via `gravityforms/entries-update` | Assignees/conditions silently desync | Only the two-call reassignment recipe is sanctioned |
| Wrong or missing confirmation phrase on cancel/restart | `gravityflow_ability_confirmation_required`; the phrase is in `data.expected_confirmation` | Echo the exact phrase from the error, including entry ID |
| Retrying entry IDs after a not-found error | IDs can't be enumerated — invisible ≡ nonexistent | Verify via `status-search`; check permissions with the user |
| `assignee_key` without a `note` | Validation error | Delegation always requires a reason note |
| `field_values` on an approval step, or on non-editable fields | Rejected fail-closed | user_input steps only; respect the editable-field list in the error |
| Sorting inbox by `date_created` | Oldest *submission* ≠ longest-*waiting* task | Sort by `workflow_timestamp` |
| Using `inbox-list` to count a role, or summing inboxes across users | A role-assigned entry is counted once per user who holds the role | Use `status-search { assignee_key: "role|…", status: "pending" }` |
| Acting on an inbox row with `step_id` 0 | `steps-process` fails — leftover assignee meta, no current step | Skip those rows, or confirm with `workflow-status-get` |
| Treating `status-search`'s thin results as "no entries" | Degraded mode shows own submissions only | Report the missing view-all permission instead |
| Tool absent from discovery | Admin hasn't enabled that tool (or GF's MCP is off) | Point to Forms → Settings → MCP (Gravity Flow metabox); no workarounds |
| Building/modifying steps via `gravityforms/feeds-*` | Actively refused by Flow | Use `gravityflow/steps-create` / `steps-update` / `steps-order` / `steps-delete` |
| Guessing settings keys on steps-create/update | Unknown keys rejected, nothing saved | Call `system-step-type-schema` first |
| Naming a step after its type, a status word (`complete`, `pending`, `approved`), or a name already on the form | Inbox Step column, Workflow box (`Name (status)`), and `{current_step}` read as a status or as another step. | Use the user provided step name when they gave one. Otherwise a verb plus 1-3 words of the business goal, unique on the form after `steps-list` |
| Treating an early `system-step-type-schema` or `steps-list` snapshot as complete after creating, updating, or deleting a related step | Settings missing (e.g. Approval revert until a User Input exists); Next Step / destination choices stale | Re-read schema for dependent types, then `steps-list`, after create, update, or delete |
| Creating, deleting, moving, or deactivating Start or Complete | Nothing is saved | Change **settings** only. To stop a workflow, deactivate other steps or use Start's Workflow Condition |
| Sending `email|{address}` on steps-create/update because triage docs show that key | Invalid assignee, nothing saved | Use `user_id|{id}` or `email_field|{id}`; trust `assignees.items.kinds` over `first_class_inputs` prose |
| Creating a `choice_routing` step to skip an optional stretch or to choose among fewer than three nearby destinations | Extra auto-run step, destinations to maintain; conditions still needed on skipped steps | Put `condition` on the steps that should not run; leave `destination_complete` as `next` on the step that does run |
| Leaving `next` on a path that list-order-lands on an explicit-route step (revert User Input first after Start, or immediately after Approval with `destination_approved: next`) | Every new entry waits on a step meant to run only on Revert (or reject / choice-routing) | After wiring `revertValue` or another explicit destination, confirm a fresh `steps-list` shows Start / approve / reject skip that step; User Input `destination_complete` returns to Approval |
| A mapping row with a raw field ID as `key`, or a free text `value` | Refused with `Invalid field mapping` | Use a key choice or `gf_custom` + `custom_key`; a value choice or `gf_custom` + `custom_value` |
| A feed step type missing from `steps-create` after an add-on activation | The type list was read when the tools registered | Reconnect the MCP client |
| `steps-get` on an `update_user` step returns the summary without settings; `steps-update` / `steps-delete` return `gravityflow_ability_step_capability_required` | That step type needs `edit_users` | Name the capability; do not retry |
| Using `submitter` (or a bare string) as a notification recipient | Refused on an enabled notification; stored unchecked on a disabled one | Route to the submission's `email_field|{id}` or `entry|created_by` on a login-required form |
| Updating assignees on a step with in-flight entries without warning the user | The assignees of every in-flight entry are re-resolved | Echo the count-bearing confirmation only after the user confirms the blast radius |
| Reordering steps on a form with pending entries without the count-bearing phrase | A destination of `next` follows the new order for those entries | Echo `REORDER STEP {id} AFTER {after_id} AFFECTING {n} ENTRIES` when the user already asked for this move, or after they confirm the blast radius |
| Deleting a step other steps route to | Blocked — dangling destinations | Update the referencing steps' destinations first (the error names them) |
| Deleting a step with active entries on it | Refused with the count; no phrase overrides it | Move the entries with `workflow-send-to-step` first; deactivation does not clear the block |
| Sending `[redacted]` back in `steps-update` | The literal text is saved as the value | Ask the user for the real value; never echo a redacted value |
| Bare `{workflow_entry_link}` for `email_field`/`email` assignees when Inbox is unset | Link resolves to `/wp-admin/admin.php?page=gravityflow-inbox`; email assignees cannot log in | Check `system-info` `default_pages.inbox`; if a page ID is known, use `{workflow_entry_link: page_id='N'}`; if none, still create the step, call out the gap, hand off page setup — do not create the WP page |

For "can Flow do X?" feasibility consultations: [references/feasibility.md](references/feasibility.md).
For steps-process details and error codes: [references/processing.md](references/processing.md).
For status vocabulary, meta keys, and search escape hatches: [references/status-reference.md](references/status-reference.md).
