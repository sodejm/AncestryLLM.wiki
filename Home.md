# AncestryLLM documentation

AncestryLLM is a local-first command-line tool for genealogy research. It
combines deterministic RootsMagic and GEDCOM workflows with optional,
explicitly selected LLM providers.

The canonical source is this `docs/` directory. It is published to the
[AncestryLLM documentation site](https://sodejm.github.io/AncestryLLM/) and the
[GitHub Wiki](https://github.com/sodejm/AncestryLLM/wiki); the Wiki remains
available, but neither published view is an independent documentation source.

## Implemented surfaces

The CLI and interactive REPL are the two implemented product surfaces.
Both use the same command specification, transport-neutral executor, application
DTOs, and genealogy services.

- Start with the [CLI reference](CLI) for one-shot commands.
- Start with the [interactive console guide](CONSOLE) for the prompt-toolkit
  and Rich REPL.

All user-selected files are governed by the shared
[bounded file-ingress policy](FILE_INGRESS), including byte and record
budgets, race detection, output alias rejection, and transactional publication.

**Planned (v0.5.0):** The offline Electron desktop shell on macOS, Windows, and
Ubuntu introduces Home, Diagnostics, Settings, and capability onboarding. It
uses a private control-only sidecar and excludes genealogy, files, jobs, chat,
providers, cloud accounts, and updater surfaces. See the
[desktop shell guide](DESKTOP_SHELL) and
[desktop verification guide](DESKTOP_VERIFICATION).

## How-to guides

Task-oriented guidance for common goals:

- [Interactive console guide](CONSOLE) — start and use the REPL
- [Provider guide](PROVIDERS) — configure provider none or a cloud provider
- [Encrypted backup and recovery](ENCRYPTED_BACKUPS) — create and restore backups
- [First-run storage diagnostics](SETUP_DIAGNOSTICS) — troubleshoot setup
- [Release runbook](RELEASING) — prepare and publish a release

## Reference

Factual, accurate information to look up:

- [CLI reference](CLI) — commands, options, and exit codes
- [GEDCOM compatibility and release checks](GEDCOM_COMPATIBILITY)
- [Versioning and compatibility](VERSIONING)
- [Bounded file ingress](FILE_INGRESS)
- [Built-in module authoring](MODULE_AUTHORING)
- [Continuous integration](CI)
- [Architecture ownership and dependency contracts](ARCHITECTURE_CONTRACTS)
- [Command executor](COMMAND_EXECUTOR)
- [Local LLM benchmarks](LOCAL_LLM_BENCHMARKS)
- [Local-first retrieval evaluation](LOCAL_RETRIEVAL_EVALUATION)

## Explanation

Concepts, rationale, and design context:

- [Privacy and consent](PRIVACY_AND_CONSENT) — local-first boundaries and consent model
- [REPL architecture](REPL_ARCHITECTURE) — internal session and dispatch design
- [Application contracts](APPLICATION_CONTRACTS) — service DTOs and ports
- [Data-flow threat model and control matrix](THREAT_MODEL)
- [Electron and FastAPI desktop ADR](ADR-0025-electron-fastapi-desktop)
- [Provider framework evaluation ADR](ADR-0024-provider-framework-evaluation)

## Maintainer and publishing guides

- [Wiki synchronization](WIKI_SYNC) — reproduce the publishing step locally
- [Wiki operations and recovery](WIKI_OPERATIONS) — dispatch, verify, rollback
- [Security response checklist](SECURITY_RESPONSE)
- [Documentation authoring guide](DOCS_AUTHORING) — Diátaxis map and authoring rules

## Documentation links

Documentation links use relative Markdown filenames (for example,
`[Console guide](CONSOLE.md)`). This keeps links valid from this `docs/`
directory in the repository. The Pages build rewrites local links only in its
generated staging directory, from `.md` targets to site paths. Wiki
synchronization rewrites the same local targets to extensionless Wiki page
links. The canonical source remains unchanged.

Use the sidebar to navigate the complete published documentation set.
