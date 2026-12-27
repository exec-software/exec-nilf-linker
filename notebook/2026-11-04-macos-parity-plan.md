# Darwin desktop framework linkage · November 2026

The AppKit provider needs Cocoa and CoreGraphics on the Darwin link path.
Keep the AOT driver, runtime and POSIX linker declarations aligned. A
successful application build alone does not exercise the provider’s event
loop or prove that its views are released.

---

Source record · NIL Framework `22516aa` · `notebook/2026-11-04-macos-parity-plan.md`
