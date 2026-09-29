# XML Event Handlers

SpinyGUI can optionally bind supported XML attributes to caller-owned named event handlers. This
is a small extension to `NodeParser`; it is not reflection-based controller discovery, data
binding, or a template framework.

## Supported declarations

| XML attribute | Event class |
| --- | --- |
| `on-action` | `ActionEvent` |
| `on-click` | `MouseClickEvent` |
| `on-change` | `ChangeEvent` |

The attribute names are lowercase and handler names must be nonblank. Unsupported attributes are
ordinary node attributes.

## Opt in explicitly

```java
HandlerRegistry handlers = new HandlerRegistry();
handlers.register("save", ActionEvent.class, event -> saveDocument());

NodeParser parser =
    new XmlEventBindingLoader(
        new DefaultNodeParser(), handlers, XmlEventBindingOptions.defaults());
Frame frame =
    parser.fromHtml(
            "<winframe><button id=\"save\" on-action=\"save\">Save</button></winframe>")
        .frame();
```

The loader installs stable proxies for declarations present when the XML is loaded. Resolution
happens during event dispatch, so callers may register or replace handlers after parsing and
before the next event. `DefaultNodeParser` alone leaves the existing manual-listener path unchanged.

## Missing-handler policy

The default policy is `ERROR`: an unavailable registry or an absent exact-type handler fails event
dispatch with an actionable exception. `WARNING` records a structured diagnostic and skips the
unresolved handler; `SILENT` skips it without a diagnostic. Both permissive modes are explicit.

Attributes, registries, and dispatch are owner-thread APIs. Change them between event batches;
the feature does not provide thread-safe mid-dispatch mutation, a controller lifecycle, or
reactive data binding.

For imports, mutation behavior, and the full lifecycle boundary, see the
[named XML event-handler guide](https://github.com/SpinyOwl/SpinyGUI/blob/develop/docs/features/xml-event-binding.md).
