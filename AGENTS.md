# qqq-business-platform

Level: Runs for people

## Before editing

Read [README.md](README.md), [AGENT-GUIDE.md](AGENT-GUIDE.md) for setup and conventions on this branch.

## Where to work

Key files and directories include `pom.xml`, `scripts/`, `README.md`.
Check downstream compatibility before changing a public interface or a managed dependency.

## Checks

Run `./mvnw verify` from the Maven project root.
Run `git diff --check` and report failed or skipped checks, including any missing prerequisites.

## Differences

Use the Maven wrapper in this branch so local Maven upgrades cannot change the build.
