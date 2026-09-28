# Getting Started

## Prerequisites

- Java 25 or later.
- A platform capable of opening an LWJGL/OpenGL window for the native examples.
- No separate Gradle installation: use the repository wrapper.

Clone the repository and run the smallest windowed example:

```powershell
.\\gradlew.bat :spinygui.demo.simple:runHelloWorldExample
```

On macOS or Linux, use `./gradlew` instead. The example opens a native GLFW window, so it is not
a headless test and must be run in a desktop session.

## The minimal model

`NvgLwjglApplication` is the convenience base for an application that owns its window, the normal
frame pipeline, NanoVG renderer, input bridge, and teardown. Add DOM-like nodes to its `Frame`,
then attach a stylesheet.

```java
import static com.spinyowl.spinygui.core.node.NodeBuilder.div;
import static com.spinyowl.spinygui.core.node.NodeBuilder.text;

import com.spinyowl.spinygui.core.backend.renderer.lwjgl.LwjglApplicationConfiguration;
import com.spinyowl.spinygui.core.backend.renderer.lwjgl.NvgLwjglApplication;
import java.util.Map;

public final class Starter extends NvgLwjglApplication {
  public Starter() {
    super(LwjglApplicationConfiguration.windowed(720, 420, "My SpinyGUI app"));
  }

  @Override
  protected void initializeGui() {
    frame().addChild(div(Map.of("class", "card"), text("Hello, SpinyGUI")));
    addStyleSheet("""
        winframe { background-color: #eef2ff; padding: 48px; }
        .card { background-color: white; color: #172554; padding: 24px; }
        """);
  }

  public static void main(String[] args) {
    new Starter().run();
  }
}
```

The checked-in [HelloWorldExample](https://github.com/SpinyOwl/SpinyGUI/blob/develop/spinygui.demo.simple/src/main/java/com/spinyowl/spinygui/demo/simple/HelloWorldExample.java)
is the canonical runnable version.

## Choose an integration level

| Need | Start with |
| --- | --- |
| A standalone native window with normal defaults | `NvgLwjglApplication` and the simple demo |
| Navigation and modal windows | `LwjglApplicationHost.owned(...)` |
| SpinyGUI inside an existing GLFW/callback lifecycle | `LwjglApplicationHost.injected(...)` and attached callback chains |
| Parsed XML plus named handlers | `XmlEventBindingLoader` with a caller-owned `HandlerRegistry` |

The application-host choices have important ownership and teardown boundaries; read
[LWJGL Application Host](LWJGL-Application-Host) before embedding the library in an existing native window.
