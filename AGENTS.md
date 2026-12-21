# Agent instructions for HelaFaye/SkAIEmu

These instructions apply to the maintained `HelaFaye/SkAIEmu` fork only. This repository is a fork of `skylersaleh/SkyEmu`. They do not change, replace, or claim authority over upstream SkyEmu policy.

## AI-assisted development in this fork

AI-assisted development is permitted in `HelaFaye/SkAIEmu`. AI tools may assist with research, architecture, implementation, refactoring, tests, debugging, profiling, documentation, build-system work, and review preparation. This permission applies to code and documentation maintained in this fork, including its local branches and pull requests.

The human maintainer remains responsible for all changes:

- Work from the maintainer's direction and verify claims against the actual source, build configuration, tests, and runtime behavior.
- Treat generated suggestions and patches as untrusted drafts. A human must inspect the complete diff, understand the behavior and risks, run the relevant checks, and decide whether to accept and commit the change.
- Do not merge or commit code solely because an AI tool generated it or reported that it passed.
- Do not identify an AI model or service as an author, co-author, maintainer, reviewer of record, or rights holder. Do not add AI co-author trailers, generated-by credits, or boilerplate AI attribution to commits, source files, or project documentation.
- Preserve useful technical provenance, upstream attribution, third-party notices, and reproducible test evidence. AI assistance does not replace any of these responsibilities.

Use AI tools only with information and files that are appropriate to share with the selected tool. Do not provide credentials, private keys, access tokens, private user data, or copyrighted ROM/BIOS files unless the maintainer explicitly authorizes that use and the environment is appropriate. Prefer synthetic test fixtures and authorized test inputs.

## Upstream SkyEmu boundary

The permission above is local to `HelaFaye/SkAIEmu`. It does not grant permission to submit AI-written code to `skylersaleh/SkyEmu`.

The upstream SkyEmu `AGENTS.md` currently states that code for that repository must be written by a human and prohibits AI-written code contributions, while allowing AI assistance for debugging, profiling, and code understanding. Before preparing any upstream contribution:

1. Re-read the current upstream `AGENTS.md` and all applicable contribution rules; upstream policy may change.
2. Follow those rules as written. Do not submit AI-generated implementation or use this fork's policy as justification for doing so.
3. Do not attempt to bypass upstream restrictions by disguising provenance, removing tool references, or presenting fork-local policy as upstream policy.
4. Keep fork-specific work clearly separated from any material independently rewritten or prepared by a human for upstream submission.

This file governs only the maintained fork. Upstream rules govern contributions made to the upstream project.

## Fork scope and provenance

- Preserve the relationship to `skylersaleh/SkyEmu` and retain upstream commit provenance when adopting or adapting upstream changes.
- Keep changes intended specifically for this fork identifiable as fork-local work. Do not imply that fork-specific behavior or policy is present upstream.
- Preserve the project's MIT license and all applicable notices. Also preserve the licenses and notices of vendored dependencies and imported assets; the repository contains components with their own licensing terms.
- Do not remove or rewrite existing copyright, license, or upstream attribution notices merely because a file is modified.
- Record the source repository, revision, path, license, and local adaptation when importing or backporting code.

## Engineering workflow

Before changing code:

- Read the relevant documentation, nearby implementation, tests, and build instructions.
- Inspect the active branch, exact base revision, working-tree state, relevant history, and upstream revision. Preserve existing work; do not reset, clean, force-push, or overwrite another contributor's changes.
- Trace callers, data flow, ownership, timing, and platform-specific behavior before changing shared interfaces.
- Prefer the smallest evidence-led change and keep unrelated refactors separate.

For implementation and review:

- Follow the existing project style, architecture, and platform abstractions.
- Add focused regression coverage for demonstrated defects. Run the relevant builds and tests for the affected platforms where available.
- Use the documented `HTTP_DEBUG_SERVER` when it is an appropriate way to inspect and control a running emulator during debugging.
- Treat host tests, mocks, sanitizers, and emulator cross-checks as evidence only for the behavior they actually cover. Do not claim hardware, compatibility, timing, or performance qualification unless measured on the appropriate target.
- Preserve useful failure diagnostics and bounded progress reporting. Reduce repetitive output through aggregation or throttling rather than removing execution visibility needed to diagnose stalls.
- Clearly distinguish passed, failed, skipped, and unverified checks. Never fabricate results, measurements, or CI status.

## Changes and handoffs

- Keep commits focused and review the complete diff for correctness, licensing, accidental generated files, secrets, and unrelated edits.
- Update relevant documentation when behavior, build instructions, supported configurations, APIs, or test coverage change.
- For substantial work, record the branch and commit, changed files, decisions, commands and CI links, observed results, limitations, and remaining work.
