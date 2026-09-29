# Controls and Inputs

SpinyGUI provides DOM-like controls for direct interaction. They are independent UI elements, not
a browser form implementation: there is no form owner, submission, validation, or serialized form
payload.

## Choose a binding style

The Java listener API and XML attributes are alternatives. The Java example below attaches a
listener to an already-created element. In contrast, every `on-action` and `on-change` attribute
on this page requires one `XmlEventBindingLoader` and a caller-owned `HandlerRegistry`; using
`DefaultNodeParser` directly leaves those attributes as plain markup.

Create the registry once, register each referenced name with its exact event type, then load the
containing `<winframe>` through the binding loader:

```java
import com.spinyowl.spinygui.core.binding.HandlerRegistry;
import com.spinyowl.spinygui.core.binding.XmlEventBindingLoader;
import com.spinyowl.spinygui.core.binding.XmlEventBindingOptions;
import com.spinyowl.spinygui.core.event.ActionEvent;
import com.spinyowl.spinygui.core.event.ChangeEvent;
import com.spinyowl.spinygui.core.node.Frame;
import com.spinyowl.spinygui.core.parser.NodeParser;
import com.spinyowl.spinygui.core.parser.impl.DefaultNodeParser;

HandlerRegistry handlers = new HandlerRegistry();
handlers.register("save", ActionEvent.class, event -> saveDocument());
handlers.register("cancel", ActionEvent.class, event -> closeEditor());
handlers.register("toggleSound", ActionEvent.class, event -> toggleSound());
handlers.register("selectEasy", ChangeEvent.class, event -> selectDifficulty("easy"));
handlers.register("selectHard", ChangeEvent.class, event -> selectDifficulty("hard"));

NodeParser parser =
    new XmlEventBindingLoader(
        new DefaultNodeParser(), handlers, XmlEventBindingOptions.defaults());
Frame frame = parser.fromHtml("<winframe>...</winframe>").frame();
```

Handler names in the XML must match the registered names, and the event class must match the
attribute: `on-action` uses `ActionEvent`; `on-change` uses `ChangeEvent`. The complete
declarative API, including `on-click` and missing-handler behaviour, is documented in
[XML Event Handlers](XML-Event-Handlers).

## Buttons

Use `<button>` when a control needs content such as text, icons, or nested elements. Register an
`ActionEvent` listener directly, or use the optional XML binding described in
[XML Event Handlers](XML-Event-Handlers).

```java
Element save = button(text("Save"));
save.addListener(ActionEvent.class, event -> saveDocument());
frame.addChild(save);
```

`<input type="button">` is a separate empty control. Its label comes from `value`; it does not
support child content or text-editing affordances. Both button forms emit `ActionEvent` on pointer
activation and when focused with Enter, Numpad Enter, or Space.

With the registry above, the button markup can be:

```xml
<button on-action="save">Save <span>document</span></button>
<input type="button" value="Cancel" on-action="cancel" />
```

Use [ButtonExample](https://github.com/SpinyOwl/SpinyGUI/blob/develop/spinygui.demo.complex/src/main/java/com/spinyowl/spinygui/demo/complex/ButtonExample.java)
for a runnable example. `submit` and `reset` input types do not provide browser form semantics.

## Checkboxes and radio buttons

Use empty checkbox or radio inputs, with `checked` to establish the initial state. The
`:checked` selector reflects changes made at runtime.

Using the same bound parser and registry:

```xml
<input type="checkbox" checked="checked" on-action="toggleSound" />
<input type="radio" name="difficulty" checked="checked" on-change="selectEasy" />
<input type="radio" name="difficulty" on-change="selectHard" />
```

Checkboxes toggle on pointer release or Space. Radios select on Space; arrow keys move between
enabled controls with the same nonblank `name` in the same `Frame`. User interaction emits both
`ActionEvent` and `ChangeEvent`. Disabled controls do not change.

There is no `label` association, indeterminate checkbox state, or browser-complete form behavior.

## Text fields and textareas

The repository includes focused examples for one-line input and multiline textarea content:

- [text input markup](https://github.com/SpinyOwl/SpinyGUI/blob/develop/spinygui.demo.complex/src/main/resources/com/spinyowl/spinygui/demo/text-input-demo.xml)
- [textarea markup](https://github.com/SpinyOwl/SpinyGUI/blob/develop/spinygui.demo.complex/src/main/resources/com/spinyowl/spinygui/demo/textarea-demo.xml)

These controls are deliberately narrower than browser inputs. Do not assume clipboard operations,
undo/redo, IME composition, placeholders, password masking, native resize handles, validation, or
form events unless the current source documentation explicitly says otherwise.

## Technical reference

Implementation plans and verification details remain in the source repository:
[buttons](https://github.com/SpinyOwl/SpinyGUI/blob/develop/docs/features/button-element-support.md),
[input buttons](https://github.com/SpinyOwl/SpinyGUI/blob/develop/docs/features/input-button-support.md),
[checkable inputs](https://github.com/SpinyOwl/SpinyGUI/blob/develop/docs/features/checkable-input-support.md),
[text input](https://github.com/SpinyOwl/SpinyGUI/blob/develop/docs/features/text-input-support.md), and
[textarea](https://github.com/SpinyOwl/SpinyGUI/blob/develop/docs/features/textarea-support.md).
