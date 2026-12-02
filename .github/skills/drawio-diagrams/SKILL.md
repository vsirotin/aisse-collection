---
name: drawio-diagrams
description: Rules for draw.io diagrams that illustrate the Markdown documents of a project - the VS Code extension Draw.io Integration as precondition, the white background rectangle under the whole drawing, the PNG export next to the source and its embedding in the document. Use when creating, changing or exporting a .drawio diagram.
metadata:
  author: vsirotin
  version: "1.0"
---

# draw.io diagrams

A diagram of a document is a `.drawio` file (the editable source) and a `.png` file exported from it (the image the
document shows). Both are kept next to each other, usually in a directory `diagrams/` beside the document.

## 1. Preliminaries

- The VS Code extension **Draw.io Integration** (`hediet.vscode-drawio`) must be installed. It opens a `.drawio` file
  as a diagram editor and exports it. Check: `code --list-extensions | grep -i drawio`, or look for a directory
  `hediet.vscode-drawio-*` in `~/.vscode/extensions/`.
- If it is missing, tell the user and ask them to install it. Do not install software yourself.
- The agent writes or changes the `.drawio` XML; the user opens it in VS Code to check the layout and to export the PNG
  (command "Draw.io: Export To..."), unless the project offers another way of export.

## 2. White background rectangle

Every diagram has a white rectangle under the whole drawing. Without it, the exported PNG is transparent: in a dark
view of the Markdown document the black lines and texts disappear.

- The rectangle is the **first** cell after the default layer (`<mxCell id="1" parent="0"/>`), so it lies behind all
  other elements.
- Style: the default rectangle, `whiteSpace=wrap;html=1;` (white fill, black border), empty `value`.
- It covers all elements with a margin of 10 px: `x` and `y` 10 less than the smallest coordinate of the elements,
  width and height up to 10 more than their largest extent.

```xml
<mxCell id="0"/>
<mxCell id="1" parent="0"/>
<mxCell id="background" value="" style="whiteSpace=wrap;html=1;" vertex="1" parent="1">
    <mxGeometry x="10" y="10" width="1280" height="1670" as="geometry"/>
</mxCell>
<!-- all other elements follow -->
```

When elements are added or moved beyond the rectangle, enlarge it in the same change.

## 3. Export and embedding

- Export the PNG with the same base name next to the source (`diagrams/flow.drawio` → `diagrams/flow.png`). After
  every change of the source the PNG is exported again.
- The document embeds the PNG and names its source:

  ```markdown
  ![Sequence of one session](diagrams/flow.png)

  Source: `diagrams/flow.drawio`.
  ```

- When a diagram is removed, remove the source, the PNG and every reference to them.
