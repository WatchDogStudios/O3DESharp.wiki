# O3DESharp Wiki

O3DESharp is an [Open 3D Engine](https://o3de.org) gem that adds C# scripting to O3DE via [Coral](https://github.com/WatchDogStudios/Coral) (a .NET Core hosting library for native C++ applications). Write gameplay logic in C#, get EBus events, component reflection, and generated bindings to the engine's C++ API - with an experimental NativeAOT path for shipping without a JITted CLR.

## Getting started

- **[README](README)** - what O3DESharp is, installing the gem, building it, and an overview of every major subsystem (Coral hosting, hot reload, EBus dispatch, NativeAOT shipping, the binding generator).
- **[Scripting Guide](Scripting-Guide)** - the practical guide to writing C# scripts against O3DESharp: components, lifecycle, EBus events, transforms, input, and more.
- **[Advanced Features](Advanced-Features)** - deeper subsystems once you're past the basics.

## Bindings and code generation

- **[Generating Bindings](Generating-Bindings)** - quick-start: which CLI command to run and why (reflection backend vs. clang backend).
- **[Generated Bindings Guide](Generated-Bindings-Guide)** - the full workflow: how the binding generator turns C++ headers into C# bindings, packaging generated code into a DLL, and consuming it from game scripts.

## Shipping

- **[NativeAOT Desktop Shipping](NativeAOT-Desktop-Shipping)** - the experimental, opt-in path to ship with no CoreCLR/Coral dependency: how the ABI seam works, the closed-world dispatch constraint, and current limitations.

## Architecture and design notes

- **[Phase 18 - EBus Design](Phase-18-EBus)** - the design behind EBus event dispatch between C++ and C#.

## Release history

- **[Release Notes](Release-Notes)** - what shipped in each milestone.

---

These pages mirror the markdown docs in the repo root ([`WatchDogStudios/O3DESharp`](https://github.com/WatchDogStudios/O3DESharp)) - if a page and its source file disagree, the repo file is canonical.
