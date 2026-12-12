# scalmo-models

Public weight host for the Scalmo desktop app's local background-removal
models. Nothing here runs on its own: the app downloads the pinned files
under `weights/` at a specific commit, verifies the sha256, and runs them
through its own ONNX runtime.

Licences: Apache-2.0 (IS-Net base and these derived builds). See
`weights/README.md`.
