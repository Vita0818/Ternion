# Ternion documentation

- [Ternion README](../README.md) covers building the integrated engine and
  Ternion Desk, and connecting an API client.
- [Ternion Desk 使用指南](../desktop/试用说明.md) covers local model files,
  the generated API key, model IDs and the desktop monitor.
- [Ternion engine guide](ternion-inkling.md) covers Flash-Next and Inkling
  tuning, a local serving command and runtime status fields.

## Shared runtime reference

The following documents describe the Splash runtime shared by Ternion. Their
`splash` examples use the same runtime options as `./ternion`. Desktop
service settings are described in the Ternion links above.

| Reference | Coverage |
| --- | --- |
| [Server](server.md) | Startup, storage, configuration, memory and agent launchers |
| [API](api.md) | Endpoints, streaming, tool calls, structured output, images, PDFs and errors |
| [Models](models.md) | Supported formats, drafts, templates, projectors and local model files |
| [Internals](internals.md) | Native execution, kernels, scheduling, caches and protocol |
| [Validate](validate.md) | Engine checks, real-model tests and local benchmarks |
| [Package](package.md) | Upstream runtime and app packaging tools |
| [Performance](performance.md) | Upstream measurements and methodology |

Source builds use Apple silicon with macOS 26.4 or later, full Xcode, Python
3.12–3.14 and a Metal 4 toolchain with `uint4b_format` tensor support.
