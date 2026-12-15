# ADR-0003 — PaperKit styles content; the system keeps its chrome

**Status:** Accepted · 2026-12-14

## Context
The web apps share a design kit, paper-ui, and the iOS apps should look related to them. But an iOS app that redraws its navigation bars and invents its own transitions feels foreign, and breaks with each OS release.

## Decision
A separate package, PaperKit, carries paper-ui's colours, type roles and spacing into SwiftUI as tokens and a few content components. Navigation bars, tab bars, sheets, menus, alerts and their transitions stay the system's. Text uses Dynamic Type styles. Animations use SwiftUI's system springs and respect Reduce Motion. Apple's Human Interface Guidelines win any disagreement with the web kit.

## Consequences
The apps will not be pixel twins of the web apps; they share a palette and a temperament. Web components with no iOS idiom (sidebar shell, command palette) are not ported. PaperKit is its own repository, so a change to it is a release and a version bump in each app.
