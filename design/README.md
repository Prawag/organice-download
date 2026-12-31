# The Organice component library

Exported from Figma, version 1.5 of the design, which the app 1.6 uses. All faces and pictures are drawn.

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#FFFFFF","primaryTextColor":"#16191F","primaryBorderColor":"#C9CDD3","lineColor":"#8A919C","tertiaryColor":"#F3F4F5","clusterBkg":"#F3F4F5","clusterBorder":"#DADDE1","edgeLabelBackground":"#FFFFFF","titleColor":"#16191F"}}}%%
flowchart TD
  T["<b>Tokens</b><br/>14 colours, 6 corner sizes,<br/>11 text styles"]:::go --> P["Parts"]
  P --> B["Buttons<br/>primary, secondary, quiet"]:::f
  P --> C["Small controls<br/>tab, tick, toggle, radio"]:::f
  P --> F["Folder, photo tile,<br/>person and memory card"]:::f
  P --> R["File row, setting row,<br/>status card, selection bar"]:::f
  P --> N["Side bar, top bar,<br/>search box"]:::f
  B & C & F & R & N --> S["The screens"]:::soft
  classDef f fill:#FFEBC4,stroke:#DBA23F,color:#16191F
  classDef go fill:#0B7A67,stroke:#0B7A67,color:#FFFFFF
  classDef soft fill:#E3F1EE,stroke:#0B7A67,color:#16191F
  classDef dark fill:#16191F,stroke:#8A919C,color:#FFFFFF
```

| Folder | What is in it |
|---|---|
| [`svg/components`](svg/components) | 34 parts, each state in its own file |
| [`svg/icons`](svg/icons) | 35 icons, 24 × 24 |
| [`svg/pictures`](svg/pictures) | 6 drawn pictures |
| [`svg/faces`](svg/faces) | 6 drawn faces |

The font is [Manrope](https://github.com/sharanda/manrope) (SIL Open Font License). In the SVG files all text is already turned into shapes, so no font is needed.

![Component library](component-library.png)
