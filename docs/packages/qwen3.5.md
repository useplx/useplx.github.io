# Qwen3.5-2B

This repository ports Qwen3.5-2B as an ecosystem package separate from the PLeX
core. Text, multiple encoded images, and sampled video frames use the same
public entrypoint.
Model-port pages describe how an optional package composes with PLeX; they are
not part of the core feature list on the documentation home page.

## Integration boundary

The package supplies:

- a `graph` facet exporting the language decoder and 24-layer vision encoder;
- an `orchestration` facet exporting `forward`;
- Native-profile tokenizer and image providers for decode, resize,
  normalization, patches, position interpolation, and visual RoPE.

WebGPU work was explored against the same model sources, but no WebGPU
configuration or browser package is included in v1.0.0. The current
orchestration imports Native tokenizer and vision providers, and those
providers have no validated browser implementation in this package. A
WebGPU-enabled Compiler and browser host alone do not complete that integration.
The separate PWA remains unpublished. See the
[WebGPU work log](https://github.com/useplx/Compatibilities/tree/main/WebGPU)
for the prototype and its remaining validation.

The consuming root application remains responsible for:

- dependency selection and package variables;
- checkpoint paths;
- codec/storage policies;
- graph target policy;
- deployment.

The decoder owns its configuration-dependent graph specializations. The root
project configures the package once; it does not repeat physical graph paths or
input shapes.

The default `synps.toml` selects the CUDA native application profile and
requires a Compiler built with CUDA support plus a matching Runtime driver.

Select it through a dependency alias:

```toml
[package]

[entrypoint]
package = "qwen"

[dependencies]
qwen = { git = "https://github.com/useplx/Qwen3.5.git", version = "v1.0.0" }
```

No application-specific C++ wrapper is required.

## Configuration

```toml
[packages.qwen]
context = 2048
max_new_tokens = 1024
prefill_chunk = 128
```

`prefill_chunk` controls how many prompt tokens are processed by each prefill
specialization. It does not change the token-by-token streaming contract.
The source manifest defaults to a context of 2048 tokens and at most 1024 new
tokens; a consuming project can lower these values to fit its memory and
latency budget.

## Image input

Use the typed input from the package. The Runtime selects its argument
serialization automatically:

```cpp
Qwen35::Input request{
    .content = {
        Qwen35::Text{"Compare these images: "},
        Qwen35::Image{first_encoded_image},
        Qwen35::Text{" and "},
        Qwen35::Image{second_encoded_image},
    },
};

session.invoke(
    "qwen3.5",
    request,
    [](std::string text) {
        std::print("{}", text);
    });
```

Content order is preserved. Images use the checkpoint's dynamic smart resize;
videos receive already sampled encoded frames and their sampling rate. The
visual result remains associated with the Session while the decoder consumes
it; it is not downloaded and uploaded for each generated token.

The vision encoder selects a compiled patch-range specialization while keeping
the checkpoint's smart-resize result unchanged. Multiple media items remain
isolated inside visual attention, and padding introduced for specialization is
not exposed as prompt content.

The package covers the checkpoint's inference architecture and common chat
generation path. Media container decoding, batching, training, and the
Transformers tool-calling message API are outside this package.
