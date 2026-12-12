# Scalmo matte weights

Local background-removal weights for the Scalmo desktop app.

| file | build | size | sha256 |
|---|---|---|---|
| `scalmo-pro.onnx` | float16 (ISNet general-use, Apache-2.0) | 90,648,790 B | `3fd7a4f645a1d330cb275611196bbb3d6687935bc429cf7bc21bfb095236333e` |
| `scalmo-nano.onnx` | static QDQ int8 (same backbone) | 47,085,928 B | `3c2ac5c56c8e818fb37350f64f2532e3eb863823dbaf2523cea34c9066ac65bb` |

Both keep the input/output contract of `isnet-general-use.onnx`
(`input_image` 1x3x1024x1024 float32 in, `output_image` float32 out).

Base model: IS-Net general use, Apache-2.0, via https://github.com/danielgatis/rembg
(DIS by Qin et al.). The float16 and int8 builds were produced with onnxruntime's
own converters; Apache-2.0 applies to the derived weights as well.

The [scalmo-models-v1 release](../../releases/tag/scalmo-models-v1) carries the
same bytes with download counters.
