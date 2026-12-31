# Black Temple · Tattoo Stencils

**Public taxonomy preview · In development**

Tattoo design and symbolic linework, from readable silhouettes to stencil-oriented presentation. This page presents the planned creative workflow and taxonomy. Taxonomy and workflow design are being validated; the generative application is not publicly released. No model checkpoints, weights or inference access are distributed here.

## Taxonomy map

```mermaid
%%{init: {"theme":"base","look":"classic","themeVariables":{"darkMode":true,"background":"#000000","primaryColor":"transparent","secondaryColor":"transparent","tertiaryColor":"transparent","clusterBkg":"transparent","clusterBorder":"#555555","edgeLabelBackground":"#000000"},"themeCSS":"& { background-color:#000000 !important; } .node rect, .node polygon, .node path, .node circle { fill:transparent !important; filter:none !important; box-shadow:none !important; } .node, .cluster, .edgePath path, .flowchart-link, .edgeLabel, .label { filter:none !important; box-shadow:none !important; } .edgeLabel, .edgeLabel rect, .edgeLabel span { background-color:transparent !important; fill:transparent !important; }"}}%%
flowchart TD
  subgraph BlackCanvas[" "]
  P["Black Temple · Tattoo Stencils"]
  P --> F0["Illustration / Canvas"]
  P --> F1["Tattoo Design"]
  P --> F2["Mockup Studio"]
  P --> F3["Technical Transfer"]
  F0 --> V1["Anatomical & Form Study"]
  F0 --> V2["Concept Sketch"]
  classDef default fill:transparent,stroke:#FF2666,color:#FF2666,stroke-width:2px,filter:none;
  classDef hub fill:transparent,stroke:#FFFFFF,color:#FFFFFF,stroke-width:2px,filter:none;
  classDef agent fill:transparent,stroke:#FF2666,color:#FF2666,stroke-width:2px,filter:none;
  classDef project fill:transparent,stroke:#FF2666,color:#FF2666,stroke-width:2px,filter:none;
  classDef capability fill:transparent,stroke:#FF2666,color:#FF2666,stroke-width:2px,filter:none;
  classDef department fill:transparent,stroke:#FF2666,color:#FF2666,stroke-width:2px,filter:none;
  classDef tool fill:transparent,stroke:#FF2666,color:#FF2666,stroke-width:2px,filter:none;
  classDef process fill:transparent,stroke:#FF2666,color:#FF2666,stroke-width:2px,filter:none;
  classDef result fill:transparent,stroke:#FF2666,color:#FF2666,stroke-width:2px,filter:none;
  classDef system fill:transparent,stroke:#FF2666,color:#FF2666,stroke-width:2px,filter:none;
  linkStyle default stroke:#FF2666,stroke-width:2px;
  end
  style BlackCanvas fill:#000000,stroke:#000000,filter:none;
```

The branches show creative families. The two leaves illustrate variants of the first family, not the complete catalog.

## How the planned workflow is organized

```mermaid
%%{init: {"theme":"base","look":"classic","themeVariables":{"darkMode":true,"background":"#000000","primaryColor":"transparent","secondaryColor":"transparent","tertiaryColor":"transparent","clusterBkg":"transparent","clusterBorder":"#555555","edgeLabelBackground":"#000000"},"themeCSS":"& { background-color:#000000 !important; } .node rect, .node polygon, .node path, .node circle { fill:transparent !important; filter:none !important; box-shadow:none !important; } .node, .cluster, .edgePath path, .flowchart-link, .edgeLabel, .label { filter:none !important; box-shadow:none !important; } .edgeLabel, .edgeLabel rect, .edgeLabel span { background-color:transparent !important; fill:transparent !important; }"}}%%
flowchart LR
  subgraph BlackCanvas[" "]
  A[Project] --> B[Family & variant]
  B --> C[View & style]
  R[Optional reference image] --> D[Reference roles]
  C --> E[Prompt composition]
  D --> E
  E --> F[Text-to-image or image-to-image plan]
  classDef default fill:transparent,stroke:#FF2666,color:#FF2666,stroke-width:2px,filter:none;
  classDef hub fill:transparent,stroke:#FFFFFF,color:#FFFFFF,stroke-width:2px,filter:none;
  classDef agent fill:transparent,stroke:#FF2666,color:#FF2666,stroke-width:2px,filter:none;
  classDef project fill:transparent,stroke:#FF2666,color:#FF2666,stroke-width:2px,filter:none;
  classDef capability fill:transparent,stroke:#FF2666,color:#FF2666,stroke-width:2px,filter:none;
  classDef department fill:transparent,stroke:#FF2666,color:#FF2666,stroke-width:2px,filter:none;
  classDef tool fill:transparent,stroke:#FF2666,color:#FF2666,stroke-width:2px,filter:none;
  classDef process fill:transparent,stroke:#FF2666,color:#FF2666,stroke-width:2px,filter:none;
  classDef result fill:transparent,stroke:#FF2666,color:#FF2666,stroke-width:2px,filter:none;
  classDef system fill:transparent,stroke:#FF2666,color:#FF2666,stroke-width:2px,filter:none;
  linkStyle default stroke:#FF2666,stroke-width:2px;
  end
  style BlackCanvas fill:#000000,stroke:#000000,filter:none;
```

- **Text-to-image:** describe the creative intent and choose a family, variant, view and style.
- **Image-to-image:** add an explicitly scoped reference and specify what to preserve or adapt.
- **Project priorities:** Line weight, negative space, placement and scale.
- **Prompt plan:** combine the selected intent with preservation and exclusion constraints; compatibility depends on the eventual executor.

## Status

This is a documentation-only preview. The taxonomy is subject to revision during validation. No downloadable checkpoints, model weights, generation service or released application are included. A public release may follow after qualification.

## Graph color convention

Project accent: `#FF2666`. Graph nodes use transparent interiors on a black canvas, without shadows or glow, with the project accent on outlines, labels and arrows. Arrow labels and direction carry the relationship meaning. White is reserved for exceptional critical highlights; it is not a project color.
