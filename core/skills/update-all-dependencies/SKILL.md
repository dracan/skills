---
name: update-all-dependencies
description: Update a project's runtimes, frameworks and libraries to the latest stable versions, fixing breaking changes and adopting newly recommended patterns. Only run this when I explicitly ask for it.
disable-model-invocation: true
argument-hint: "Optional scope or exclusions, or nothing to update everything"
---

Update everything this project depends on to the latest stable version, including major versions. That covers runtimes, SDKs, frameworks, libraries and tooling, everywhere in the repo a version is pinned (Dockerfiles and CI included). If I gave arguments, treat them as limits on the scope.

- Look up the latest versions rather than relying on what you remember.
- Read the release notes and migration guides for every version between the current one and the latest, and make the code changes that any breaking changes require.
- Where a new version recommends a better way of doing something this project does, consider refactoring to it. If that would be a large change, suggest it to me instead.
- If something shouldn't be updated, such as a deliberate pin, an incompatibility or a move to a paid licence, leave it and tell me why.
- Check that the project still builds, passes its tests and runs.

Leave the changes uncommitted. Finish with a short summary of what was updated, what code changed because of it, and anything held back or left for me to decide.
