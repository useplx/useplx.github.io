# Repositories

PLeX is split into small repositories with explicit ownership boundaries. The
central documentation site explains how they compose; individual repositories
can keep their README focused on what that repository is.

## Core components

| Repository | Role |
|---|---|
| [SYNaPSe](https://github.com/useplx/SYNaPSe) | Project/package resolution, toolchains, compilation, and artifact build orchestration. |
| [MyeLiN](https://github.com/useplx/MyeLiN) | C++ Graph, Orchestration, and Runtime contracts plus `.mln` execution. |
| [Compatibilities](https://github.com/useplx/Compatibilities) | Optional target-specific graph compatibility, lowering, backend, and runtime-driver packages. |

```mermaid
flowchart LR
    source["source packages + synps.toml"] --> syn["SYNaPSe"]
    syn --> artifact["application.mln"]
    artifact --> mln["MyeLiN Runtime"]
```

## Reusable package repository

| Repository | Role |
|---|---|
| [Quantizations](https://github.com/useplx/Quantizations) | Weight-storage codecs exported to the Compiler. |

## Example projects and use cases

These repositories demonstrate PLeX in concrete applications and model ports.
Some also publish reusable packages, documented in the [package catalog](../packages/index.md).

| Repository | Role |
|---|---|
| [Qwen3.5](https://github.com/useplx/Qwen3.5) | Qwen3.5-2B multimodal model port and inference example. |
| [RAG](https://github.com/useplx/RAG) | Retrieval, embedding, and vector-search example components. |
| [Yolo26](https://github.com/useplx/Yolo26) | Object-detection model port and inference example. |
| [LaTaupe](https://github.com/useplx/LaTaupe) | Desktop web application firewall combining a compiled XGBoost enforcement graph with asynchronous Qwen3.5 reports. |

Composition happens through package manifests and the root project's
`synps.toml`; examples do not define the core architecture. See the
[LaTaupe walkthrough](../examples/lataupe.md).

## Documentation repository

The MkDocs site is intended to be published at
[useplx.github.io](https://useplx.github.io/). See
[Publishing the docs](publishing-docs.md) for the GitHub Pages workflow.
