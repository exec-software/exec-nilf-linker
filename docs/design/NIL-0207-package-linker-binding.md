# NIL-0207: Include the NIL binding source in the linker archive

- **Status:** Implemented in the linker source unit
- **Scope:** `exec-nilf-linker`, mounted at `nillinker`

## Context

The CMake target `nillinker_binding` compiles `nil_binding.cpp` and the
`nillinker` executable links that target. Git checkouts already contained
the source. Djinn's explicit package list omitted it, so a build from the
source archive could not configure the binding target.

## Decision

List `nil_binding.cpp` alongside `main.cpp` in `djinn.nilf-linker.nildata`.
Keep the existing CMake targets, runtime requirements and SDK layout.

## Tradeoffs

The archive now includes the source required for portable NIL binding.
The explicit list keeps unrelated files out of the package. New root-level
sources must also be added to the list when a target starts using them.

## Verification

Run from the unit root with the Execute Djinn launcher configured.

```sh
"$DJINN" package --project "$PWD"
archive=".execute/djinn-void/packages/nilf-linker-$(cat version).tar.gz"
tar -xOzf "$archive" "nilf-linker-$(cat version)/nil_binding.cpp" | cmp - nil_binding.cpp
```

The archived file must match the source byte for byte. In a framework
checkout using the archive, build `nillinker_binding` and `nillinker`.
