# SDD Engineering Codex consuming project

The project contains the named Codex agents used by the installed marketplace plugins and an approved synthetic smoke fixture.

Use a separate Codex profile. Add the marketplace with `--ref stable`, then install `engineering-paved-path`, `research-tools`, `architecture-review`, and `sdd-engineering` from `ai-marketplace`. List them with `codex plugin list --marketplace ai-marketplace --json`.

In a new session, use `smoke-prompt.md` to run the installed workflow. Verify the file and save the trace. After a stable channel change, refresh the marketplace, check the installed versions, and repeat the smoke with a fresh fixture.
