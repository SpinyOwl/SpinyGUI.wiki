# Controls and Inputs

SpinyGUI provides DOM-like controls for direct interaction. They are independent UI elements, not
a browser form implementation: there is no form owner, submission, validation, or serialized form
payload.

## Buttons

Use `<button>` when a control needs content such as text, icons, or nested elements. Register an
`ActionEvent` listener directly.

```java
Element save = button(text("Save"));
save.addListener(ActionEvent.class, event -> saveDocument());
frame.addChild(save);
```

`<input type="button">` is a separate empty control. Its label comes from `value`; it does not
support child content or text-editing affordances. Both button forms emit `ActionEvent` on pointer
activation and when focused with Enter, Numpad Enter, or Space.

```xml
<button on-action="save">Save <span>document</span></button>
<input type="button" value="Cancel" on-action="cancel" />
```

To bind the `on-action` attributes to named handlers, see [XML Event Handlers](XML-Event-Handlers).

Use [ButtonExample](https://github.com/SpinyOwl/SpinyGUI/blob/develop/spinygui.demo.complex/src/main/java/com/spinyowl/spinygui/demo/complex/ButtonExample.java)
for a runnable example. `submit` and `reset` input types do not provide browser form semantics.

## Checkboxes and radio buttons

Use empty checkbox or radio inputs, with `checked` to establish the initial state. The
`:checked` selector reflects changes made at runtime.

```xml
<input type="checkbox" checked="checked" on-action="toggleSound" />
<input type="radio" name="difficulty" checked="checked" on-change="selectEasy" />
<input type="radio" name="difficulty" on-change="selectHard" />
```

To bind the `on-action` and `on-change` attributes, see
[XML Event Handlers](XML-Event-Handlers).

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
