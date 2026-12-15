# ADR-0002 — SwiftUI, SwiftData, Swift 6, iOS 27 only, no third-party code

**Status:** Accepted · 2026-12-14

## Context
This app exists to be used and to teach the platform. A cross-platform framework, an architecture library or a third-party database would each put someone else's ideas between the learner and Apple's.

## Decision
SwiftUI for every screen. `@Observable` models and plain views, no architecture framework. SwiftData for storage. Swift 6 language mode with strict concurrency. Swift Testing for tests. Deployment target iOS 27. The only package dependency is PaperKit.

## Consequences
No support for older phones. SwiftData's rough edges are met head on rather than hidden. Anything a library would have given (networking client, logging, image caching) is written by hand when it is needed, which is slower and is the point.
