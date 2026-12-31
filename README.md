# Black Temple · Tattoo Stencils

**Public taxonomy preview · In development**

Tattoo design and symbolic linework, from readable silhouettes to stencil-oriented presentation. This page presents the planned creative workflow and taxonomy. Taxonomy and workflow design are being validated; the generative application is not publicly released. No model checkpoints, weights or inference access are distributed here.

## Taxonomy map

```mermaid
flowchart TD
  P["Black Temple · Tattoo Stencils"]
  P --> F0["Illustration / Canvas"]
  P --> F1["Tattoo Design"]
  P --> F2["Mockup Studio"]
  P --> F3["Technical Transfer"]
  F0 --> V1["Anatomical & Form Study"]
  F0 --> V2["Concept Sketch"]
  classDef default fill:#151515,stroke:#FF2666,color:#FF2666,stroke-width:2px;
  classDef hub fill:#151515,stroke:#FFFFFF,color:#FFFFFF,stroke-width:2px;
  classDef agent fill:#151515,stroke:#FF2666,color:#FF2666,stroke-width:2px;
  classDef project fill:#151515,stroke:#FF2666,color:#FF2666,stroke-width:2px;
  classDef capability fill:#151515,stroke:#FF2666,color:#FF2666,stroke-width:2px;
  classDef department fill:#151515,stroke:#FF2666,color:#FF2666,stroke-width:2px;
  classDef tool fill:#151515,stroke:#FF2666,color:#FF2666,stroke-width:2px;
  classDef process fill:#151515,stroke:#FF2666,color:#FF2666,stroke-width:2px;
  classDef result fill:#151515,stroke:#FF2666,color:#FF2666,stroke-width:2px;
  classDef system fill:#151515,stroke:#FF2666,color:#FF2666,stroke-width:2px;
  linkStyle default stroke:#FF2666,stroke-width:2px;
```

The branches show creative families. The two leaves illustrate variants of the first family, not the complete catalog.

## How the planned workflow is organized

```mermaid
flowchart LR
  A[Project] --> B[Family & variant]
  B --> C[View & style]
  R[Optional reference image] --> D[Reference roles]
  C --> E[Prompt composition]
  D --> E
  E --> F[Text-to-image or image-to-image plan]
  classDef default fill:#151515,stroke:#FF2666,color:#FF2666,stroke-width:2px;
  classDef hub fill:#151515,stroke:#FFFFFF,color:#FFFFFF,stroke-width:2px;
  classDef agent fill:#151515,stroke:#FF2666,color:#FF2666,stroke-width:2px;
  classDef project fill:#151515,stroke:#FF2666,color:#FF2666,stroke-width:2px;
  classDef capability fill:#151515,stroke:#FF2666,color:#FF2666,stroke-width:2px;
  classDef department fill:#151515,stroke:#FF2666,color:#FF2666,stroke-width:2px;
  classDef tool fill:#151515,stroke:#FF2666,color:#FF2666,stroke-width:2px;
  classDef process fill:#151515,stroke:#FF2666,color:#FF2666,stroke-width:2px;
  classDef result fill:#151515,stroke:#FF2666,color:#FF2666,stroke-width:2px;
  classDef system fill:#151515,stroke:#FF2666,color:#FF2666,stroke-width:2px;
  linkStyle default stroke:#FF2666,stroke-width:2px;
```

- **Text-to-image:** describe the creative intent and choose a family, variant, view and style.
- **Image-to-image:** add an explicitly scoped reference and specify what to preserve or adapt.
- **Project priorities:** Line weight, negative space, placement and scale.
- **Prompt plan:** combine the selected intent with preservation and exclusion constraints; compatibility depends on the eventual executor.

## Status

This is a documentation-only preview. The taxonomy is subject to revision during validation. No downloadable checkpoints, model weights, generation service or released application are included. A public release may follow after qualification.

## Graph color convention

Project accent: `#FF2666`. Graph nodes use a neutral dark surface, with the project accent on outlines, labels and arrows. Arrow labels and direction carry the relationship meaning. White is reserved for exceptional critical highlights; it is not a project color.
