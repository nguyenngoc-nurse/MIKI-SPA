# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository status

MIKI-SPA is currently an empty scaffold: the repository contains only this
file and a one-line `README.md`. There is no source code, build tooling,
package manifest, test suite, or established architecture yet.

Because of this:

- There are no build, lint, or test commands to document — none exist.
- There is no code architecture to describe — nothing has been implemented.
- No frameworks, languages, or dependencies have been chosen yet.

## Working in this repository

Until real code is added, do not assume a tech stack, directory layout, or
tooling on the project's behalf — ask the user what they want to build
(language, framework, purpose) before scaffolding anything.

Once the project has real structure (a package manifest, source files, a
test runner, etc.), update this file to document:

- The actual commands used to install dependencies, build, lint, and run
  tests (including how to run a single test).
- The high-level architecture — how major components/modules fit together
  and any non-obvious conventions a new contributor would need multiple
  files to piece together on their own.
