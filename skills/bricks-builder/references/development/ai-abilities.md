# AI Abilities

Bricks 2.4 introduced experimental abilities through the WordPress Abilities
API; Bricks 2.5 removed their experimental status. When the user's authorized site exposes them through MCP or WP-CLI, prefer
these permission-aware operations over direct post-meta or option mutation.

## Choose the workflow

- Use the bundled Academy corpus and development references for documentation and code guidance; no MCP connection or official skills are required for lookup.
- Official Bricks Skills are optional client-side workflow guidance, not additional runtime abilities or permissions. If the agent can load a relevant, version-compatible official skill, use it for the specialized workflow; otherwise follow this reference.
- Use the authorized MCP connection or WP-CLI Abilities API when available. Discover capabilities independently of whether official skills are installed. The dispatcher is an alternative exposure path, not a way to bypass restrictions.
- Check the active version and runtime schema before using newer workflows. For example, Bricks 2.5 draft and site-version documentation does not establish their availability on a 2.4 installation. Do not silently substitute a live write for an unavailable draft workflow.
- Drafts and site versions remain experimental and opt-in in 2.5. Confirm the active version, target draft, and permission before writing. Bricks drafts are distinct from WordPress draft posts. Reusable data proven not to affect live content can enter the shared library immediately, even during a draft mutation; inspect the response and shared-live changes. Preview and separately authorize publishing rather than treating a draft as complete isolation.
- Consult the bundled Academy guide on AI Abilities and Skills for setup and version-specific details; use the runtime as authority for actual availability.

## Start and discover

1. Before planning a mutation, obtain the start, version, and ability-status
   results. Reuse results from the same target and unchanged runtime context
   when still valid; refresh if the site, identity, version, or permissions change.
2. Confirm the connected Bricks version, enabled abilities, authenticated user,
   and relevant WordPress and Builder permissions.
3. Use runtime schema and read operations for the exact resource. Do not assume
   that every registered ability is enabled or directly exposed as an MCP tool.
4. If an enabled and permitted ability is not a direct MCP tool, discover and
   call it through the MCP Adapter dispatcher rather than guessing a tool name
   or input shape. For WP-CLI, discover registered abilities and use the
   authorized WordPress user context.

Direct MCP tool names use hyphens while WordPress ability names use slashes.
Treat the runtime tool or ability schema as authoritative for its inputs and
outputs.

## Read, preview, apply, verify

- Read the current resource and its dependencies before editing.
- Prefer the focused checkout/preview/apply workflow for one resource and the
  site-changeset workflow for coordinated edits.
- Review preview warnings, omitted content, dependency changes, and destructive
  effects before applying.
- Re-read the resource after apply, then verify it in the Builder and on the
  frontend. Use returned revision IDs for rollback when supported.
- Remember that post and template element writes can create Bricks revisions,
  while global classes, variables, Theme Styles, components, and other global
  data are not protected by post revisions. Bricks 2.5 provides separate global data revisions for supported resource types; discover availability, retention, and restore scope rather than assuming every global change is covered. Keep a separate recoverable backup
  for global writes.

If an ability is unsupported by the active version or its transport is
unavailable, use an independently authorized Builder UI or supported public
API/import workflow where equivalent. Direct persistence remains a last resort
under `validation-and-safety.md` and requires explicit authorization for that
route. If an ability is administrator-disabled or permission-denied, stop the
restricted operation and report the blocker; do not retry it via the dispatcher,
WP-CLI, PHP, UI, or direct storage to evade the restriction.

When an applicable official skill provides a specialized quality gate, reuse
valid verification evidence while retaining the checks in
`validation-and-safety.md`. Report any checks that cannot be performed.

## Security boundaries

- Treat the connection as the authenticated WordPress user. Site-wide ability
  toggles do not grant WordPress capabilities, Builder access, or Bricks
  permissions.
- Use a dedicated least-privilege user and enable only the abilities needed for
  the task. Test experimental write workflows on local or staging first.
- Require clear user authorization before an ability marked destructive or an
  operation that removes or overwrites data.
- Keep application passwords and MCP configuration secrets out of prompts,
  repositories, and output. Revoke credentials that are no longer needed.
- Do not enable PHP abilities merely to complete an ordinary content task. PHP
  execution is unsandboxed and requires its separate opt-in and permission
  checks; use it only in an explicitly authorized trusted environment.
