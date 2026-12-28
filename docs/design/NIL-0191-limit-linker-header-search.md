# NIL-0191: Limit linker header search

- **Status:** Implemented in the linker source unit
- **Scope:** `exec-nilf-linker`, mounted at `nillinker`

## Context

The source-unit split added a root-level `version` metadata file. The linker
and its test executables added that directory to the C++ include path.
On macOS, libc++ includes `<version>` from other headers, and the compiler
found the linker metadata first.

## Decision

Remove the source root from the private include paths. The linker sources
find their colocated process header by name, and the test includes it
relative to its own location. Retain the existing linker and compiler header
directories used by the executable and its fixture.

## Tradeoffs

The test's relative include records where the private header lives. This
keeps standard-library headers, component version metadata and framework
mount paths compatible with their existing consumers.

## Verification

From a framework checkout with this unit at `nillinker`, build
`nillinker`, `nillinker_process_runner_tests` and `nillinker_timeout_fixture`.
Run `ctest --test-dir build --output-on-failure -R '^nillinker\.'` and the
framework's macOS web runtime build. With the generated linker include paths,
a Clang compilation of `#include <version>` must find the library header.
