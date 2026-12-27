# Agent Instructions

## Project Scope

This repository is a template for Kotlin/JVM libraries published on Maven Central.

- `build.gradle.kts`: build logic and publication metadata.
- `settings.gradle.kts`: project name, settings-level plugins, and Git hooks.
- `src/main/kotlin/Test.kt`: placeholder source. There are no tests yet; new ones go under `src/test/kotlin`.
- `release.config.mjs`: semantic-release configuration.
- `.github/workflows/`: `dispatcher.yml` receives the events and calls `build-and-deploy.yml`.

## Working Rules

- Keep changes small and preserve the repository's role as a reusable template: do not specialize placeholders or metadata unless asked.
- Use the Gradle wrapper from the repository root.
- Compiler warnings are errors. Fix them; if a suppression is unavoidable, scope it narrowly and justify it next to the suppression site.
- Write tests with Kotest on the JUnit Platform, using the `kotlin-testing` bundle.
- Keep a single source of truth for every piece of information: refer to it instead of duplicating it.
- When changing the steps needed to adopt the template, update the list in `README.md`.

## Validation

1. If you changed Kotlin files, including `*.gradle.kts`, run `./gradlew ktlintFormat`.
2. Finish with `./gradlew build`, and fix the change until it passes.

Do not run publishing or release tasks (`publish*`, `release*`, `npx semantic-release`) locally.

## Dependencies

Change versions only in the files that own them:

- `gradle/libs.versions.toml`: libraries and project plugins.
- `settings.gradle.kts`: settings-level plugins.
- `gradle/wrapper/gradle-wrapper.properties`: Gradle, together with the distribution checksum.
- `package.json`: Node.js and the release tooling.

Dependency locking is enabled. After changing Gradle dependencies or plugins, regenerate the `*.lockfile` files with Gradle's `--write-locks` option, and never edit them by hand.

## Continuous Integration

- The `build` matrix covers Windows, Ubuntu, and macOS, but macOS runs only on `master`. On other refs, `compute-exclusions` removes it by reading the `macos-*` labels from the workflow file.
- Add matrix platforms to the `os` list, not through `include`, as `exclude` does not remove entries added that way.
- Branch protection requires `ci-cd / success`: do not rename the `ci-cd` and `success` jobs.
- List every new job of `build-and-deploy.yml` in the `needs` of `success`; otherwise, its failure may go unnoticed.
- Pull requests from forks have no access to secrets: jobs that need them must be skipped there.

## Commits and Releases

- Use Conventional Commits: a Git hook, installed when Gradle runs, enforces them. Another one runs `ktlintCheck` before each commit.
- Choose the commit type carefully, as semantic-release derives the next version from it.
- Do not edit `CHANGELOG.md` or create version tags: the release process manages both.
- Do not commit build outputs, caches, or `node_modules`.
