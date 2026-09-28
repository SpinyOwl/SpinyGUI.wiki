# Contributing

## Before changing code

SpinyGUI is a modular Java GUI library with a browser-engine-like pipeline:

1. parse or build nodes;
2. parse and resolve CSS-like styles;
3. calculate layout;
4. translate and dispatch system/GUI events; and
5. render an already styled and laid-out frame.

Keep the core backend-neutral. Model CSS concepts with the existing typed values and property
providers, and do not document a grammar-recognized feature as supported until its semantic,
layout, renderer, input, and test boundaries are genuinely delivered.

## Verify the relevant scope

Use the wrapper with Java 25:

```powershell
.\\gradlew.bat check
```

Run the smallest relevant module test while developing, then use the appropriate native demo when
a change affects GLFW, OpenGL, NanoVG, rendering, or interaction. A green headless test is not a
replacement for a required visible/native acceptance check.

## Documentation conventions

- Put public behavior and explicit support boundaries in `docs/features`.
- Keep task plans, implementation evidence, and unfinished milestones under `docs/work`.
- Update the epic status index only when the matching evidence supports the status change.
- Keep this wiki concise and user-oriented; link to source documentation for exhaustive matrices
  and evolving plans.

The repository's [code-style guide](https://github.com/SpinyOwl/SpinyGUI/blob/develop/AGENTS_CODE_STYLE.md)
contains package, Java, CSS, event, rendering, and testing conventions.
