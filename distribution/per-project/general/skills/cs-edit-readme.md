---
name: "cs-edit-readme"
description: "Author or revise a repository's top-level README.md (or legacy README.rst) following fleet audience, layout, mascot, and code-example standards."
---

## Purpose

Keep every repository's top-level README concise, welcoming, accurate, and tailored to its actual readers — never an internal design dump, changelog, or exhaustive reference manual.

## Audience First

Before editing, identify the repository's primary audience:

1. **Public Executable / Tool / Server (end users and operators):**
   - If a project ships an executable (CLI, daemon, MCP server, web/TUI app), **the executable is the primary surface**.
   - Lead with what the tool accomplishes for a user, binary/tool installation, and concrete CLI or harness-configuration examples.
   - If the project also exposes a library API, mention it briefly in passing and push library API details and examples into linked documentation.
2. **Public Library (software developers):**
   - Lead with the problem solved and core abstraction, package/crate installation (`cargo add`, `uv pip install`), and 1–2 short, idiomatic API snippets.
   - Link out to API reference documentation (docs.rs, Sphinx, or `documentation/`) for full surface coverage.
3. **Internal Workspace / Meta Repository (operator and agents):**
   - Applies to private/personal workspaces (e.g., `home`, `pc-setup`, `mysite`, `ai-experiments`). Public project templates (`python-project-common`, `rust-project-common`) and `documentation-common` count as **Public**, not internal.
   - Keep concise: purpose, key entry points/commands, and pointers to procedures. Omit package-registry badges, `Other Projects by This Author`, and mascot glyphs.

## Opening Blurb & Unicode Mascot

- Open every **public** repository's description immediately below the top badges with a single standard Unicode mascot glyph followed by a bold, plain-language pitch:
  - Example: `<mascot> **Concise pitch** — one plain sentence stating what the project does.`
- Follow with at most one short paragraph establishing scope and key boundaries, with zero presumed internal knowledge.
- **Do not tout the implementation language for executables, tools, or servers:** say “an MCP server” or “a CLI tool”, not “a Rust MCP server” — the language badge in `Additional Indicia` already conveys it. *(For **libraries**, naming the target language is appropriate because callers import it in that language.)*
- Use **standard Unicode** glyphs only (never Nerd Fonts Private Use Area codepoints, which render as missing-glyph boxes on GitHub and crates.io).
- Keep the project's mascot and summary blurb synchronized with the `Other Projects by This Author` catalog in the Copier templates (`rust-project-common`, `python-project-common`).
- Do not leave template placeholder stubs (`TODO: Provide project description...` or `.. todo::`) in a project README — replace stubs with real project prose (and do not hand-edit template-owned catalog/badge sections that will be overwritten on Copier sync).

## Code Example Discipline

- **Narrate examples in prose between small, focused fenced code blocks.**
- **Do not put comments inside fenced code blocks.** Keep code blocks clean, self-contained, and copy-paste ready; explain what each step does in the prose paragraph immediately before or after the fence.
- Show 1–2 common workflows, not an exhaustive CLI/API matrix. Verify every command, flag, import, and output shape against the current codebase before writing.

## Progressive Disclosure & Hard Ban List

- **Length target:** ~120–220 lines of **project-authored content** for public repositories (250-line soft ceiling, **excluding** Copier-rendered badge blocks and the `Other Projects by This Author` catalog; public template repositories may also exceed slightly when explaining template fill-in). Push deep material to linked docs:
  - Full CLI flags, configuration tables, developer/contributor workflow tooling (e.g., dev-reload wrappers such as `mcp-revolver`, local build/test loops), and operational runbooks → `documentation/usage.md` (or Sphinx/Rustdoc/maintainer guides).
  - Code-local architecture, invariants, and constraints → nearest subsystem `src/**/README.md`.
  - Release history and version-to-version migration notes → `CHANGELOG.md`.
- **Frame features around user-facing benefits**, not raw technical labels or internal shorthand — explain *why* a capability matters to the reader (e.g., headless/CI portability rather than bare “CPU screenshots”).
- **Never include in a top-level README:**
  - Private notebook selectors or todo IDs (e.g., `repo:proposals/...`, `todos/foo/1`). Where a spec or design has graduated into the repository (`documentation/specifications/...`), link the public document instead; where it has not graduated, drop the reference rather than paraphrasing private proposals.
  - Internal fleet process jargon (`slice 1`, `cutover`, in-flight proposal prose, or unapplied roadmap claims).
  - Deep implementation internals, internal dependencies, and mutable default asset names (e.g., internal crate/engine names, state-machine stages, lock/gate mechanics, `.index` file layouts, Landlock rule lattices, CAS/LFS plumbing, or specific bundled font names that rot when defaults change).
  - Inline changelogs or multi-version migration guides.
  - Exhaustive tool/command/flag catalogs duplicated from `documentation/`.

## Links, Anchors & MyST Compatibility

- **Published package READMEs (crates.io, docs.rs, PyPI):** Package archives typically omit `documentation/`. When linking from a published package's top-level `README.md` to non-packaged repository files (`documentation/...`, `LICENSE.txt`, etc.), use **absolute canonical URLs** (published docs URLs or `https://github.com/<owner>/<repo>/blob/master/...`) and keep the README self-contained enough for registry readers.
- **External protocols and standards:** Link external protocol or specification references directly where mentioned so readers are not left guessing unfamiliar terminology.
- **Markdown purity:** Keep `README.md` free of RST directives and substitutions.
- **Headings and anchors:** Keep heading depth within MyST auto-anchor depth (`myst_heading_anchors = 3`, i.e. `#` through `###`). Top-level READMEs do not need explicit `a-id` anchors (and when included in Sphinx, inherit MyST heading anchors — do not duplicate IDs).
- **Heading emojis:** Acceptable as a top-level README template convention, but **do not link to emoji-bearing headings by `#fragment`** (emoji pollutes auto-generated anchors), and keep emoji headings out of `documentation/common` guides.

## Canonical Section Order (Markdown-First)

Markdown (`README.md`) is the target format across both Rust and Python repositories (Python Sphinx builds already support MyST). Follow this section order for public repositories, omitting optional sections when unnecessary:

1. `# <project-name>` + primary badges (CI status, license, package version, docs)
2. Mascot + introductory blurb (1–2 short paragraphs)
3. `## Key Features ⭐` *(3–5 user-facing bullets; optional for very small projects)*
4. `## Installation 📦` *(primary surface first; e.g., executable before library)*
5. `## Usage 💡` or `## Quick Examples 💡` *(prose-narrated fenced blocks, zero comments inside fences)*
6. `## Documentation 📚` *(links to usage guides, API docs, and graduated public specs)*
7. `## Contribution 🤝` *(code of conduct, issue tracker, PRs, development guide)*
8. `## Additional Indicia` *(secondary badges: last commit, Copier, pre-commit, language, downloads)*
9. `## Other Projects by This Author 🌟` *(synchronized with Copier template catalog)*
10. `## License 📄` *(optional when already covered in badges/footer; match language template)*

## Guardrails

- **Respect Copier template ownership:** Do not hand-create `LICENSE` or hand-copy `LICENSE.txt` (`LICENSE.txt` is delivered by the project Copier templates — `rust-project-common`, `python-project-common`, and language-agnostic equivalents — via `copier update`). Do not hand-edit Copier-answered fields (`description`, `mascot_glyph`, `enable_publication`, etc.) in manifests (`Cargo.toml`, `pyproject.toml`), template-rendered blurb/badge/catalog blocks, or `.auxiliary/configuration/copier-answers.yaml` — drive those changes through `copier update --data ...` (or `--data-file`) per the governing template's `documentation/applying-template-updates.md` runbook.
- Never invent flags, features, installation methods, or package-registry badges (crates.io, docs.rs, PyPI) that are not backed by the repository's publication configuration. Keep Copier-provisioned GitHub badges (`Tests Status`, `Last Commit`, etc.) intact even on pre-push local repositories so they do not cause Copier sync conflicts and activate automatically once pushed.
- Preserve required project links (code of conduct, license, issue tracker, documentation URLs).
- When migrating an existing `README.rst` to `README.md`, verify that packaging metadata (`pyproject.toml` `readme` field) and any Sphinx/MyST include builds cleanly before finishing.
