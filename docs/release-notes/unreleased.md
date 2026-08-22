# Unreleased

Changes merged to `main` that are not yet part of a tagged release. Each
tagged release has its own page in this directory; this page carries what has
landed since the newest one.

Cutting a version empties this page: every entry the tag ships moves onto that
version's page in the release PR itself. `tests/unit/test_unreleased_notes_rotation.py`
holds the page to that — an entry naming an issue or PR a tagged release page
already documents fails the build. An entry that cites released work as context
rather than as its own attribution is exempted by hand there, with the reason.

## Added

- `bernstein run` on a TTY now says it is waiting for the first agent instead of sitting silent (#4257). The wait is bounded and returns as soon as an agent registers, so a fast start stays exactly as quiet as before: the transient status appears only once a poll has already failed to produce a verdict, and clears before the dashboard or the Rich fallback renders. The non-interactive detach path is unchanged.

## Fixed

- The manager prompt never showed how to set `depends_on` when creating tasks, so a "module + tests + docs" decomposition let QA and docs tasks start before the module task they depend on was done (#4311). Task-creation guidance - the manager's system prompt and the manager skill's task-api reference - now states the dependency rule and shows a `depends_on` example. The PostgreSQL backend's `claim_by_id` and `claim_batch` also gained the same dependency check `claim_next` already had: claiming a task by id or in a batch used to skip it entirely, so a worker could still pick up a dependency-gated task through those two paths.
