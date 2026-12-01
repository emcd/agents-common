.. vim: set fileencoding=utf-8:
.. -*- coding: utf-8 -*-
.. +--------------------------------------------------------------------------+
   |                                                                          |
   | Licensed under the Apache License, Version 2.0 (the "License");          |
   | you may not use this file except in compliance with the License.         |
   | You may obtain a copy of the License at                                  |
   |                                                                          |
   |     http://www.apache.org/licenses/LICENSE-2.0                           |
   |                                                                          |
   | Unless required by applicable law or agreed to in writing, software      |
   | distributed under the License is distributed on an "AS IS" BASIS,        |
   | WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied. |
   | See the License for the specific language governing permissions and      |
   | limitations under the License.                                           |
   |                                                                          |
   +--------------------------------------------------------------------------+


*******************************************************************************
Configuration and Copier Template Release Notes
*******************************************************************************

These notes cover **Copier template** and **configuration content** changes
(``template/``, ``components/`` / ``distribution/``, and related harness base
settings). They are versioned with the shared ``v*`` release tags;
downstream populate pins and Copier template refs (``_commit``) all
follow ``v*``.

They are **not** the emcd-agents / agentsmgr **Python package** changelog.
Package release notes live in :doc:`changelog` and are managed with Towncrier.

Workflow (manual; no Towncrier for this file):

* Authors add bullets under **Unreleased** with template or content changes
  (``template/``, ``components/`` / ``distribution/``, harness base settings).
* Cutting a ``v*`` release tag renames **Unreleased** to that tag and date
  (single tag line shared with the Python package; downstream Copier
  ``_commit`` refs and populate pins all follow ``v*``).
* Do not file package Towncrier fragments for template-only work.
* Pattern follows python-project-common ``template-changelog.rst`` (manual
  sections).


v1.0a21 (2026-12-01)
====================

Curated consumer-facing summary of material configuration and template
changes since ``v1.0a20``. Not a full commit history. Package code
changes in this release are limited to Antigravity population support
(see :doc:`changelog`).

Enhancements
------------

- Update runbook tracks the template at HEAD by default; releases
  are curation checkpoints, not sync points (pin ``--vcs-ref`` only
  to reproduce an exact run).
- Opt-in Antigravity coder: new ``coders`` choice rendering
  ``mcp_config.json`` plus a namespace note; with no Antigravity
  entry the templated exclusion renders nothing.
- Delegated-review restructure: per-role procedures for Author,
  Reviewer, and Integrator; Rules of Engagement (bounded review
  rounds, approval persistence); Notifications and Packets;
  Tier-2 and Operator escalation; Commit and Rebase Guidance.
  Packet handoff renamed to Merge Request Packet throughout.
- History classification before synchronizing, with a refreshed
  handoff procedure and a held-handoff route for shared history
  that must never be rewritten.
- Review-evidence contract with Tier-1 coverage ledger, and an
  explicit Tier-2 engagement trigger (Tier-1 approval final by
  default, one-line justification to engage).
- Push-gate rules: never push commits under review to protected
  branches or any shared or review-visible ref; autosquash only
  after final approval (with ``rebase --abort`` recovery if a
  preview leaves a rebase in progress).


v1.0a20 (2026-11-14)
====================

Curated consumer-facing summary of material configuration and template
changes since ``v1.0a19``. Not a full commit history. No package code
changes in this release (see :doc:`changelog`).

Enhancements
------------

- Implementation-only task lists in the OpenSpec workflow: tasks.md
  carries implementation work, not review routing or publish steps;
  guardrail lines in the opsx-propose and opsx-apply skills.
- Prerelease tag eligibility note in the runbook: a bare update
  resolves to HEAD while only alpha tags exist — use ``--prereleases``
  or pin ``--vcs-ref`` explicitly.
- Update runbook moved out of the template tree to project
  documentation (read on GitHub, Sphinx-excluded); banners and the
  data-file header point at its URL instead of a tree path.
- Session-reload rule: request operator reload of affected seats
  after coder-config changes take effect on disk.
- Tracked vs populate-managed vs retired guidance for
  ``coders/`` trees: commit template-rendered config, never stage
  managed trees or their exclusions, delete retired subtrees after
  rescuing unique content.
- Re-staged instructions from documentation-common (importlib
  stdlib retarget, Hatch-env delegation paragraph, neutral
  multi-template Copier section, ``type`` statements).
- Dogfood render of the template into this project (Clone Setup,
  bilateral reviews, uv formatter disable, env passthroughs).


v1.0a19 (2026-11-07)
====================

Curated consumer-facing summary of material configuration and template
changes since ``v1.0a18``. Not a full commit history.

Enhancements
------------

- Durable downstream update runbook: new
  ``template/documentation/applying-template-updates.md`` plus
  after-copy and after-update Copier banners pointing at it; the
  data file carries renamed answers only. Track the latest release
  by default; pin ``--vcs-ref`` only on explicit request. Copier
  9.19.1 requires the data file as a local download (URL form no
  longer accepted); the runbook shows the download-first form.
- ``Clone Setup`` section in the OpenSpec procedure: populate must
  run after any copy or update (creates the ``openspec`` symlink,
  harness symlinks, and MCP discovery links); warns that validate
  without the symlink exits 0 validating nothing.
- Bilateral reviews clause in the review procedure: author and
  active reviewer only, no Cc beyond the pair; integrator enters
  only at the merge request.
- Agentmux environment passthroughs (``AGENTMUX_BUNDLE``,
  ``AGENTMUX_SESSION``, ``AGENTMUX_CONFIGURATION_DIRECTORY``,
  ``AGENTMUX_STATE_DIRECTORY`` as ``${VAR:-}`` empty defaults) on
  the template agentmux MCP entry; no ``--bundle`` flag — bundle
  identity comes from the stamped server environment.
- Disable the uv formatter alongside ruff and prettier in the
  generated OpenCode settings (style-frozen repos were reformatted
  on every edit by the shared uv backend).
- Hook install guidance prescribes the standalone uv-tool runner
  (per-user ``pre-commit`` outside any Hatch environment); hooks
  keep delegating via Hatch.
- Retired distributed content is delete-on-sight: ``project-triage``
  in per-coder ``skills/`` trees and ``pyright`` / ``librovore``
  MCP server entries lingering in old configurations.


Unreleased (historical accumulation)
====================================

Curated consumer-facing summary of material configuration and template
changes since ``agents-1.0``. Not a full commit history.

Removals
--------

- Drop Gemini CLI and Qwen Code as supported template/distribution coders.
- Stop shipping shared ``architecture.rst`` instruction and retire
  ADR-centric ``cs-architect``-style commands from distribution content.
- Remove default blocking agent hooks from generated coder configuration.
- Stop hiding managed coder resource directories behind ignore rules that
  blocked normal inspection of agentsmgr-managed trees.
- Remove Claude ``miscellany/bash-tool-bypass`` and
  ``miscellany/command-template.md`` from the Copier template.
- Retire distribution commands ``cs-create-command`` and
  ``cs-update-command``.
- Remove obsolete Claude Code Web session setup notes
  (``documentation/miscellany/ccw-setup.md``).
- Drop Copier answer ``project_bundle_name`` and stop passing
  Agentmux ``--bundle`` in generated MCP configs; Agentmux ≥0.9
  injects ``AGENTMUX_BUNDLE`` into MCP children (lazy upgrade).

Enhancements
------------

- Hybrid layout: ``components/`` sources render to ``distribution/`` via
  ``agentsmgr generate`` (render and optional ``--check`` staleness).
  Copier template validation is separate and uses copiertv profiles.
- Populate installs Agent Skills packages (full directories with
  ``SKILL.md`` / scripts / references / assets, plus legacy flat
  ``*.md``) under canonical ``.auxiliary/agents/skills/``, links root
  ``.agents`` → ``.auxiliary/agents``, and links each coder ``skills/``
  directory to that tree (destructive cutover of legacy dual-copy skill
  dirs only; pre-existing real root ``.agents`` is preserved).
- Rehome LM-facing operational guidance under ``.auxiliary/agents/``
  (entrypoint ``agents.md``, procedures, standards target). Root
  ``AGENTS.md`` / ``CLAUDE.md`` remain thin memory symlinks into that tree.
- Split project-owned guidance into ``.auxiliary/agents/project.md``
  (Purpose / Tech Stack / Notes) with Copier ``_skip_if_exists`` so
  ``copier update`` does not clobber local project knowledge. Generated
  entrypoint stays pointer-only.
- Retire distribution commands that restate staged standards or
  encode stale runbooks: ``cs-code-python``, ``cs-design-python``,
  ``cs-conform-python``, ``cs-excise-python``, ``cs-conform-toml``,
  ``cs-inquire``, ``cs-plan-pytests``, ``cs-develop-pytests``,
  ``cs-copier-update``, ``cs-document-examples-rst``,
  ``cs-update-readme-rst``, ``cs-annotate-release``,
  ``cs-release-checkpoint``, ``cs-release-final``, and
  ``cs-release-maintenance``. No distribution commands remain.
- Retire distribution subagents ``python-annotator`` and
  ``python-conformer``. They restated deleted command workflows.
- Keep empty ``components/configurations`` and ``components/contents``
  in Git with an empty ``.gitignore``. ``generate`` requires those
  directories.
- Codify two-tier technical review in the template review procedure.
  Tier-1 Reviewer is the gate. Tier-2 Reviewer, usually an Advisor,
  is engaged only after Tier-1 approval. Authors must not dictate
  review scope or shotgun both tiers. Integrator handoffs name every
  engaged tier. OpenSpec proposal review follows that procedure.
  Agentmux ``Cc`` is not a Tier-2 bypass. Handoff hygiene says
  coordination levels, not review tiers.
- OpenSpec procedure: a wording change sweeps ``design.md`` and
  ``proposal.md``, not only the delta spec and ``tasks.md``.
  Consulting the procedure does not authorize a proposal. Todo
  completion is the title checkbox, not a status tag.
- Default OpenCode ``build`` and ``plan`` agents to
  ``meta/muse-spark-1.3-contributor`` (Meta metered API, not a
  subscription or OpenCode Zen free tier).
- Stage ``tests.md`` and ``practices-rust.md`` from
  ``python-project-common`` ``docs-1.9``
  (``82082295a30c9ef2aa4c633bc609df70c4a0e127``) into
  ``distribution/per-project/general/instructions/`` for populate.
  No header strip. This is an ingest slice, not retirement of the
  Copier instruction fetch.
- Default instructions target is ``.auxiliary/agents/standards`` (replacing
  older instruction homes); instruction sync copies from distribution
  general instructions into that target.
- OpenSpec 1.5 / OPSX skills and template guidance (``opsx-*`` skill names
  without custom prefix); OpenSpec scaffolding remains under
  ``documentation/architecture/openspec/`` with managed root ``openspec``
  symlink for tooling that expects ``./openspec``.
- nb MCP and OpenSpec workflow guidance live in template procedures under
  ``.auxiliary/agents/procedures/`` rather than only inlined in the
  entrypoint.
- Delegated review / handoff / collaboration guidance in shared AGENTS
  operation text (reviewer vs integrator, fixup hold until approve,
  base-advance re-review, harness-safe autosquash inspect).
- agentmux MCP support and project bundle-name templating in Copier
  answers / MCP sets.
- Claude project MCP server allowlisting for standard project MCP set.
- OpenCode generated resource directories use plural names aligned with other
  coders.
- Cross-harness shell allowlists expanded for common read-oriented and
  development commands; Claude, OpenCode, and Codex harness-level
  allowlists permit ``readlink`` and ``test`` (argument forms only).
- Cross-harness shell allowlists permit ``date``, ``printf``, ``set``,
  ``sleep``, ``stat``, and ``uname``. Bare forms are included where the
  bare command is the common invocation (``date``, ``uname``); ``cd``
  needs no entry since OpenCode never prompts for directory changes.
- Single-source staged instructions from ``documentation-common``
  (immutable ``v1.0.3``): ``distribution/.../instructions/`` holds 21
  Markdown guides with license headers stripped; 16 legacy ``.rst``
  translations intentionally deleted. The ``instructions_sources`` map
  is removed from Copier template defaults, test profiles, and answers
  (populate never consulted it); per-language selection lives in the
  template entrypoint reference list. The ``provide_instructions``
  boolean is removed: instructions are always provisioned (small,
  git-excluded footprint), so former opt-outs receive standards on
  their next populate.
- Codex Starlark rules allowlist (including selected git write prefixes
  such as commit/tag) and approval routing defaults suitable for trusted
  local development.
- Rolling handoff hygiene lives in
  ``.auxiliary/agents/procedures/notebook.md`` only (no AGENTS section).
  Coordinators/sole owners and tech leads (for their lanes) own handoffs;
  implementers do not. No routine post-commit handoff refreshes.
- Delegated review: post-approval rebase onto an advanced base may use a
  merge handoff when the stack is byte-identical and the author re-runs
  lints/tests; non-identical stacks still require technical re-review.
  Integrator retains merge-safety checks across lanes.
- Language-aware instruction defaults (e.g. Rust) in Copier answers maps.
- Template validation migrated to copiertv profiles under
  ``.auxiliary/configuration/copiertv/``.

Notices
-------

- Configuration pins (Copier ``_commit`` refs) and the shared ``v*``
  release tag line cover template, configuration, and package together;
  installed-package versus template-pin choices remain independent.
  (Historical note: a single ``agents-1.0`` tag was cut in 2025 for the
  initial configuration data release; all releases since have used
  ``v*``. Package CLI changes are documented only in
  :doc:`changelog`.)
- Self-dogfood of template changes uses ``copier update`` against a
  reachable template ref, then ``agentsmgr generate`` / ``populate`` as
  needed — do not hand-mirror ``template/`` into live project paths.
- Intermediate OpenSpec home relocation is not a supported migration step;
  future Nbspec cutover is tracked separately from this changelog track.


agents-1.0 (2025-10-22)
=======================

Enhancements
------------

- Initial agent configuration data release with relative path support for
  populate sources.
