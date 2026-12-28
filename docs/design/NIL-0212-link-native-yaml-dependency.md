# NIL-0212 · Link the configured YAML library into native programs

- **Status:** Implemented in the linker source unit
- **Scope:** `exec-nilf-linker`, mounted at `nillinker`

## Context

With `NIL_ENABLE_LIBYAML` enabled, the runtime archive references libyaml.
CMake propagates that dependency to its own targets. The separate driver
command that `nillinker` builds for each user's executable has to provide the
library explicitly.

## Decision

Use the framework's shared YAML link configuration for the linker and its
timeout fixture. Resolve the configured library first, then look for its
filename beside the selected runtime archive if the original location is
unavailable. Pass the resolved path as one argument after the runtime archive
for both Microsoft and Unix-style drivers. Refuse a missing or unencodable
library and an output path that aliases it. Builds with YAML disabled retain
the existing link command.

Include `nil_binding.cpp` in the Djinn source archive so the linker's required
`nillinker_binding` target can also be built from the packaged sources.

## Tradeoffs

The linker and compiler share the same dependency selection and need matching
framework helpers. A relocated SDK must supply the selected library if it
cannot use the original location. A dynamically linked program also needs
its runtime dependencies on the target host.

## Verification

On Linux, configure the framework with testing, LLVM and libyaml enabled.
Build `nilcompiler`, `nilassembler`, `nillinker`, `nillinker_process_runner_tests`
and `nillinker_timeout_fixture`. Run both checks from the framework root.

```sh
ctest --test-dir build --output-on-failure --no-tests=error -R '^nil\.native-yaml-link-contract$'
ctest --test-dir build --output-on-failure --no-tests=error -R '^nillinker\.'
```

The native fixture runs YAML decoding through the compiler and the separate
assembler and linker, including relocated tools. Repeat the linker tests with
YAML disabled and check the Djinn archive for `nil_binding.cpp`.
