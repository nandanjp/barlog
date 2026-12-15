# ADR-0001 — The skeleton and its CI come before any feature

**Status:** Accepted · 2026-12-14

## Context
Every web app in this family proves its delivery pipeline before its first feature. An iOS app has no deploy, but it has the same risk: a project that only builds on one laptop.

## Decision
Step 1 is an app that boots to one screen, one passing test, and a GitHub Actions workflow that builds and tests on every pull request. Nothing else is built until that check is green.

## Consequences
The first session produces nothing usable. macOS runners are slow to start, so every pull request waits minutes on a check. The repository is public, which keeps those minutes free and means nothing private is ever committed.
