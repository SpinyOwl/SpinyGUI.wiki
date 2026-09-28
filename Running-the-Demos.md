# Running the Demos

All commands below use the Gradle wrapper from the repository root. They open native windows and
therefore require a desktop/OpenGL-capable environment.

## Simple demo module

| Command | Demonstrates |
| --- | --- |
| `.\\gradlew.bat :spinygui.demo.simple:runHelloWorldExample` | A small wrapped frame loop and stylesheet. |
| `.\\gradlew.bat :spinygui.demo.simple:runCounterExample` | A stateful interactive counter. |
| `.\\gradlew.bat :spinygui.demo.simple:runNavigationModalHostExample` | Navigation, modal stacking, focus restoration, and window resizing. |
| `.\\gradlew.bat :spinygui.demo.simple:runEmbeddedCallbackCoexistenceSmoke` | Coexistence with a caller-owned GLFW callback chain. |

## Complex demo module

| Command | Demonstrates |
| --- | --- |
| `.\\gradlew.bat :spinygui.demo.complex:runButtonExample` | Button behavior and XML event-binding adoption. |
| `.\\gradlew.bat :spinygui.demo.complex:runMainMenuExample` | An interactive menu using direct listener registration. |
| `.\\gradlew.bat :spinygui.demo.complex:runGridStyleExample` | Current CSS Grid style-resolution behavior. |
| `.\\gradlew.bat :spinygui.demo.complex:runTransformExample --no-configuration-cache` | Static 2D transform behavior. |

Use `:spinygui.demo.simple:run` or `:spinygui.demo.complex:run` to launch each module's default
application. The dedicated tasks are preferable when you want a reproducible example for a specific feature.

## Demos are examples, not a compatibility guarantee

A demo is useful evidence for the path it exercises, but the detailed supported/deferred scope is
recorded in the feature documentation. In particular, do not infer complete browser-CSS parity
from a visual result; consult [Styling with CSS](Styling-with-CSS).
