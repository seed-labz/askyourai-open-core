# Changelog

## 0.1.2
- Attempt synchronous selection/copy within the user click before native provider navigation; async clipboard and visible manual fallback remain. Temporary buffer uses external CSS and is removed immediately.

## 0.1.1
- Primary Ask action copies the visible prompt and opens the chosen provider; optional public URL prefill with length cap, copy-only alternative, edited question privacy reset.
- Deep-frozen provider configuration, strict HTTPS validation and external Shadow DOM stylesheet compatible with self-hosted style-src self.

## 0.1.0
- Standalone browser widget, decision guide, editable prompt and eight provider destinations.
- Copy-first handoff: no prompt in provider URLs.
- Explicit provider allowlist and optional, untracked attribution.
- Dependency-free tests and self-hostable fictional example.
