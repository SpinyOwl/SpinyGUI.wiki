# LWJGL Application Host

`LwjglApplicationHost` is the production-level facade for a navigable SpinyGUI application. It
combines a frame navigator, normal frame pipeline, renderer, native window, system-event bridge,
and explicit resource ownership.

## Standalone application

Use `LwjglApplicationHost.owned(...)` when the host should create and close the renderer,
services, standalone GLFW window, and callback bridge:

```java
Frame initialFrame = new Frame();
try (LwjglApplicationHost host = LwjglApplicationHost.owned(
    LwjglApplicationConfiguration.windowed(760, 520, "My application"),
    initialFrame,
    8,
    lifecycle)) {
  host.run();
}
```

`host.navigator()` owns navigation. It selects one current frame, retains history for Back and
Forward, and gives each frame its own modal top layer. Only the current frame and its active modal
stack participate in interaction.

## Embedded application

Use the injected/attached path only when another component owns the GLFW window and global GLFW
lifecycle. Supply the already-installed callback chains, then close the bridge registration,
renderer, services, window/context, and GLFW lifecycle in the order required by that embedding
owner. SpinyGUI must not take ownership of resources it did not create.

The [embedded callback smoke](Running-the-Demos#simple-demo-module) exercises representative
callback coexistence and detachment. It is a visible native check, not a headless substitute.

## Read the full guide before integrating

Ownership, callback installation, navigation timing, modal focus, and teardown are intentionally
precise. The complete guide also documents the lower-level composition path and a native smoke checklist:

[LWJGL application host documentation](https://github.com/SpinyOwl/SpinyGUI/blob/develop/docs/features/lwjgl-application-host.md)
