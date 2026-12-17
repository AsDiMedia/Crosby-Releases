# Crosby 1.0.0 — Quick Start

## 1. Installation

Use the published Windows x64 distribution from [GitHub Releases](https://github.com/AsDiMedia/Crosby-Releases/releases). Follow the release-specific installer instructions. If using the modular archives manually, extract Core, CPU and the required GPU packages into the same empty root, preserving their directory structure. CUDA requires CUDA-Shared and a matching architecture package or the universal fallback. Install the applicable GPU driver and Microsoft VC++ x64 runtime separately when required. Do not mix release versions. No model is included.

## 2. Start the server

Run the following from the installation root in Windows CMD. The example uses separate writable data directories. Adjust them if desired.

```cmd
mkdir "%LOCALAPPDATA%\AsDiTech\Crosby\Profiles"
mkdir "%LOCALAPPDATA%\AsDiTech\Crosby\Preparation"
mkdir "%LOCALAPPDATA%\AsDiTech\Crosby\Workers"
core\bin\crosby_server.exe --bind 127.0.0.1 --port 17719 --profile-root "%LOCALAPPDATA%\AsDiTech\Crosby\Profiles" --prepare-root "%LOCALAPPDATA%\AsDiTech\Crosby\Preparation" --worker-root "%LOCALAPPDATA%\AsDiTech\Crosby\Workers"
```

```cmd
curl.exe http://127.0.0.1:17719/health
curl.exe http://127.0.0.1:17719/crosby/v1/capabilities
curl.exe http://127.0.0.1:17719/v1/models
```

## 3. Select a model

The model list is empty until a local model has been loaded. Use the native model-management API described in the [API Developer Guide](API-DEVELOPER-GUIDE.en.md). Optimized MoE may require a compatible prepared cache; do not treat all GGUF files as interchangeable. Use the exact ID returned by `/v1/models` for chat requests.

## 4. Tune and troubleshoot

Start with automatic selection. See the [Technical Guide](TECHNICAL-GUIDE.en.md) for supported settings and explicit request budgets. Keep server binding on loopback for local use. Stop the server before replacing runtime files; preserve your models and profiles across updates.
