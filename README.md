# Ternion

**Local model serving on Apple silicon.** Ternion combines Metal model
execution, DFlash2 speculative decoding and SSD-backed expert streaming.
**Ternion Desk** is the native macOS interface for starting a model, exposing
the local API and monitoring its memory and throughput.

This branch contains Ternion Desk and the integrated engine for
**Qwen3.8-Flash-Next** and **Inkling-2-Mini**. Ternion builds on
[Splash](https://github.com/incoai/splash). The
[Flash-Next community desktop on main](https://github.com/Vita0818/Ternion/tree/main)
has a separate build guide.

[Build](#build) · [Use Ternion Desk](#use-ternion-desk) ·
[Connect a client](#connect-a-client) · [中文说明](desktop/试用说明.md) ·
[Documentation](docs/README.md)

## Build

Use an Apple M3 or newer Mac with macOS 26.4 or later, full Xcode, the Metal 4 toolchain
and Python 3.12–3.14. Install the Metal component if Xcode needs it.

```sh
xcodebuild -downloadComponent MetalToolchain
```

Build from the `unified-engine` checkout. The packaging target uses the
upstream runtime archive name. The desktop launcher on this branch uses a
portable runtime supplied through `TERNION_ENGINE`.

```sh
make -j4 package RELEASE_VERSION=1.7.3-ternion
ternion_stage="$(mktemp -d "$PWD/build/ternion-desk.XXXXXXXX")"
mkdir "$ternion_stage/runtime"
tar -xzf dist/splash-1.7.3-ternion-arm64-macos26.tar.gz \
  -C "$ternion_stage/runtime" --strip-components 1
ln -s splash "$ternion_stage/runtime/ternion"
./desktop/build.sh "$ternion_stage"
TERNION_ENGINE="$ternion_stage/runtime/ternion" \
  "$ternion_stage/Ternion Desk.app/Contents/MacOS/TernionDesk"
```

Keep the extracted runtime at the path passed to `TERNION_ENGINE`. Reuse
the archive or select an unused `RELEASE_VERSION` for a fresh package.
For just the CLI, `make -j4 all install-environment` prepares
`./ternion serve`. [Local-weight example](docs/ternion-inkling.md#run-on-local-weights)

## Use Ternion Desk

1. In **Model**, choose the directory that contains your local weights.
2. Keep the numbered shards of a split GGUF together. Include the matching
   DFlash2 draft and, for GGUF vision, the matching projector.
3. Choose the model and click **Start**. Model memory, context, throughput,
   expert-cache slots and disk reads are shown in **Engine monitor**.
4. Click **Stop** to unload the model.

The [engine guide](docs/ternion-inkling.md) covers Flash-Next native `Q2_0`
expert slots, Inkling's loop-aware prefetch, and the routing and cache
settings used by Ternion. The [model reference](docs/models.md) lists model
families, weight formats, drafts and vision support.

## Connect a client

The desktop API normally listens at `http://127.0.0.1:62804/v1`. In
**Connection**, use **Copy Address** for the actual endpoint and **Copy API
Key** once the model is Ready. Set your own **Local API key** before starting,
or leave it empty to generate a key for that start. Clients send this key as
a Bearer token.

Use the client's model discovery or the `data[].id` returned by the
authenticated `GET /v1/models` as the API model ID. The **Model** picker
displays a readable label. [API reference](docs/api.md)

## Project and license

- [Documentation](docs/README.md)
- [Contributing](CONTRIBUTING.md)
- [Repository issues](https://github.com/Vita0818/Ternion/issues)
- [Apache License 2.0](LICENSE) and [third-party notices](THIRD_PARTY_NOTICES).
  Model weights keep their publishers' licenses.
