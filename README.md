<p align="center"><img src="assets/Crosby-Logo.png" width="180" alt="AsDiTech Crosby"></p>

# AsDiTech Crosby

**Bigger Models. Smaller Hardware. Maximum Performance.**

Crosby is a local AI inference engine for Windows x64, designed to make effective use of available CPU, GPU and memory resources. It combines automatic runtime selection, model-aware optimization and persistent local tuning profiles.

## Highlights

- Local inference for supported GGUF models, including supported dense and mixture-of-experts (MoE) architectures.
- CPU, Vulkan and NVIDIA CUDA backends; availability depends on the system and model.
- Automatic hardware and runtime selection, with reusable optimization profiles.
- Speculative decoding and multi-token prediction where supported by the model and runtime.
- Native local REST API, OpenAI-compatible chat endpoints, streaming and performance telemetry.
- No model weights included; users select compatible models separately.

## Downloads

The planned distribution includes a hardware-aware online installer and a complete offline distribution. Published downloads will appear on the [Releases page](https://github.com/AsDiMedia/Crosby-Releases/releases). This repository contains distribution documentation, not the proprietary product source code. Installation and availability are subject to the published release assets and their release notes.

## Documentation

| Guide | English | Deutsch |
|---|---|---|
| Quick Start | [EN](docs/QUICKSTART.en.md) | [DE](docs/QUICKSTART.de.md) |
| Technical Configuration | [EN](docs/TECHNICAL-GUIDE.en.md) | [DE](docs/TECHNICAL-GUIDE.de.md) |
| API Developer Guide | [EN](docs/API-DEVELOPER-GUIDE.en.md) | [DE](docs/API-DEVELOPER-GUIDE.de.md) |

## Licensing

The proprietary Crosby components are free for private, personal non-commercial use under the [product license](LICENSE.txt). Professional, business and OEM usage require a separate license. See [commercial licensing](licenses/COMMERCIAL-LICENSING.txt), the [English EULA](licenses/EULA.en.txt), the [German EULA](licenses/EULA.de.txt) and [third-party notices](licenses/THIRD-PARTY-NOTICES.txt). Third-party rights remain unaffected.

Performance, memory use and supported features vary with hardware, model, quantization and request settings. Review the technical and API guides for the applicable configuration.

© 2026 AsDiTech.
