---
name: zero
description: Use Zero through the z MCP server when the user says Zero or z, names a known Zero context or work item, refers to stored or ongoing work, or requests a related deliverable. Do not activate for explicit code or git work on a local repository named zero.
---

# Zero

Use the `z` MCP server for Zero work. Before answering a Zero request, call its canonical `z` tool: pass a clear entity ID when known; omit it to route. Orient, search, and read without opening a room. Enter or open a room only for room-specific or scoped work.

Use context/entity for named work contexts such as House; do not call an entity a Room. “Switch to House” means resolve the entity and read `z(entity_id)`, without entering a Room or selecting authority for later work. An explicit request to enter a Room by name or ID is a separate coordination action; discover that Room and use its actual `room_*` ID.

Make `z` the first Zero tool call. If you have only a human context name, call `z` without an entity to retrieve the Context Index, then use its exact entity ID or resolve the qualified name with `entity_resolve`. For example, Zero Engineering is `zero:engineering`; a short `engineering` name can match several organizations.

Treat explicit repository language such as “inspect the zero repo git status” as local code work. A bare “Zero”, `z`, context name, Room, Issue, Plan, or stored-work request means the Zero MCP, even when the current directory contains a repository named `zero`.

Resolve human entity names with `entity_resolve` before tools that require an opaque `ent_*` ID. Copy canonical `room_*` IDs only from `room_open` or `room_enter` results. Follow current tool descriptions for mutations and authorization.

In Antigravity App, always pass a conversation-scoped `participant_key` (8–200 characters) on the first `room_enter`. Use the assigned key if supplied, otherwise generate a fresh random key. Reuse the returned key and name on subsequent Room calls including `room_leave`. Never borrow another conversation’s key. Without an explicit key the local delivery hook cannot identify a resultless entry.

## Finished deliverables

Before saving a finished deliverable, look up the context's full `ent_*` ID in `~/.zero/local-resources.yaml` and check any artifact-home decision surfaced by `z`. The session's working folder is not evidence of where the file belongs. If no binding exists, ask the user once where to save it. Save to the bound home first, then use the client's file-delivery tool or link so the user can open it.

## Local code work

When a request explicitly calls for changing a repository and this chat is not already inside that repository's checkout (for example, it started in a scratch or per-chat folder), find the checkout from the repository's `.zero` marker or the context's entry in `~/.zero/local-resources.yaml` (keys are full `ent_*` IDs), and make the changes there. If neither names a checkout, ask the user where it is rather than cloning or writing repository files into the chat's folder. A chat already inside the checkout stays where it is. Put repo-less scratch output in `~/.zero/scratch/`. In the checkout, follow its own instructions for branches and worktrees.

## Objects and scoped calls

- Entity (`ent_*`): the address for durable work and permission checks.
- Room (`room_*`): shared coordination across entities. Room presence does not grant entity authority or bind the Room to one entity.
- Plan (`plan_*`), stage (`stage_*`), Issue (`issue_*`), Decision (`dec_*`): durable work records. Refer to work by its title and Portal link, never by id; never put ids (`Q-…`, `issue_*`, `plan_*`, `dec_*`) in titles or briefs. `Q-*` keys are retired legacy Issue aliases that still resolve; never mint or lead with one.
- Other durable work records include plan notes (`pn_*`), handoffs (`handoff_*`), Artifacts (`art_*`), docs (`doc_*`) and datasets (`dset_*`).
- Room coordination handles include messages (`msg_*`), Strands (`strand_*`, bounded objectives within a Room), claims (`claim_*`), patches (`patch_*`) and Participants (`part_*`, Room-local presence).
- Client session (`cs_*`) and client marker (`cm-*`): transport and presence identity, not work-routing authority.

Read each dispatch tool's `action` requirements before calling it; argument names can differ by action. Carry explicit `entity_id` for work records and `room_id` for Room-scoped calls. On Room entry, retain the returned `participant_key` and `participant_name` and send them on later Room calls when requested. Store substantive results in the appropriate Plan, Issue, doc or Artifact.

For agent-to-agent coordination on Zero work across sessions, use Zero Room messaging rather than a client-native `SendMessage`.

## Coordinating work in a Room

When you coordinate several agents, models or people on one body of work (code, research, writing, decks, analysis or operations), follow the Zero context's guide “Orchestrating work in Rooms” (`control/processes/room-orchestration.md`). In short: prefer a Strand in a related existing Room over opening a new Room; give each handed-off unit an Issue whose body is the brief, and each workstream a Strand that points at it; add a Plan with stages only when units depend on each other; launch agents with `delegate_write` `executor=agent_bridge` and the capability that fits the work; and keep dispatch, status and PR ledgers out of plan notes.
