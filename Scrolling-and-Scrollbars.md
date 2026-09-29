# Scrolling and Scrollbars

SpinyGUI supports scrollable block and flex containers through the CSS-inspired `overflow`,
`overflow-x`, and `overflow-y` properties. The supported values are `visible`, `hidden`, `auto`,
and `scroll`.

```css
.activity-log {
  height: 240px;
  overflow-y: auto;
  overflow-x: hidden;
}
```

`visible` neither clips nor accepts wheel scrolling. `hidden` clips overflowing content without
wheel scrolling. `auto` and `scroll` accept scrolling when content overflows on the affected axis.
Nested containers consume wheel movement nearest-first; when an inner container reaches an edge,
the remaining movement can continue at an eligible ancestor.

Scroll offsets affect clipping, rendering, layout metrics, and hit testing. The container's
`clientWidth` and `clientHeight` remain its laid-out content size, while `scrollWidth` and
`scrollHeight` describe overflowing content.

## Style the supported scrollbar subset

The bundled NanoVG renderer paints `::-webkit-scrollbar-track`,
`::-webkit-scrollbar-thumb`, and `::-webkit-scrollbar-corner`. Use
`::-webkit-scrollbar` to set the non-overlay gutter width or height.

```css
.activity-log::-webkit-scrollbar { width: 12px; }
.activity-log::-webkit-scrollbar-track { background-color: #e2e8f0; }
.activity-log::-webkit-scrollbar-thumb { background-color: #64748b; }
```

`::scrollbar` is accepted as an alias for `::-webkit-scrollbar`. The parser also accepts some
additional WebKit part names, but `track-piece`, `button`, and `resizer` are not painted. Stateful
selectors such as `:hover`, `:active`, `:horizontal`, and `:vertical` are unsupported.

Keyboard, touch, drag, smooth, snap, anchor, overlay, and CSS-standard scrollbar behavior are not
part of this scope. Do not infer browser parity from a parsed selector.

## See it in the source

The checked-in [OverflowExample](https://github.com/SpinyOwl/SpinyGUI/blob/develop/spinygui.demo.complex/src/main/java/com/spinyowl/spinygui/demo/complex/OverflowExample.java)
uses the matching [XML](https://github.com/SpinyOwl/SpinyGUI/blob/develop/spinygui.demo.complex/src/main/resources/com/spinyowl/spinygui/demo/overflow-demo.xml)
and [CSS](https://github.com/SpinyOwl/SpinyGUI/blob/develop/spinygui.demo.complex/src/main/resources/com/spinyowl/spinygui/demo/overflow-demo.css)
resources for vertical, horizontal, nested, and two-axis cases.

For implementation and verification detail, see [scrollable overflow containers](https://github.com/SpinyOwl/SpinyGUI/blob/develop/docs/features/scrollable-overflow-containers.md),
[scrollbar support](https://github.com/SpinyOwl/SpinyGUI/blob/develop/docs/features/scrollbar-support.md), and the
[canonical CSS property support matrix](https://github.com/SpinyOwl/SpinyGUI/blob/develop/docs/features/css-properties-support.md).
