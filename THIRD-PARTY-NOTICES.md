# Third-Party Software & Model Notices

MyTranscriber is built on the open-source Swift packages and separately
downloaded speech models listed below. All applicable software license texts
and upstream `NOTICE` files are distributed inside the application bundle
(`Contents/Resources/third-party-licenses/`) and in the release package.

## Swift Package Dependencies

Pinned revisions are recorded in `MyTranscriber.xcodeproj/project.xcworkspace/xcshareddata/swiftpm/Package.resolved`.

| Package | Version / Revision | License | Bundled Files | Notes |
| --- | --- | --- | --- | --- |
| [AnySpeechRecognizer](https://github.com/mattt/AnySpeechRecognizer) | `0b323d97` | Apache 2.0 | `AnySpeechRecognizer-LICENSE.txt` | Linked in macOS app |
| [swift-huggingface](https://github.com/huggingface/swift-huggingface) | `1.0.0` | Apache 2.0 | `swift-huggingface-LICENSE.txt` | Transitive dependency used for model downloads |
| [EventSource](https://github.com/mattt/EventSource) | `1.6.0` | MIT | `EventSource-LICENSE.txt` | Transitive dependency of `swift-huggingface` |
| [swift-crypto](https://github.com/apple/swift-crypto) | `4.5.2` | Apache 2.0 | `swift-crypto-LICENSE.txt`, `swift-crypto-NOTICE.txt` | On macOS, wraps Apple CryptoKit (BoringSSL is not linked on Apple platforms) |
| [swift-asn1](https://github.com/apple/swift-asn1) | `1.7.4` | Apache 2.0 | `swift-asn1-LICENSE.txt`, `swift-asn1-NOTICE.txt` | Resolved in package graph; not linked by the macOS app target |
| [swift-argument-parser](https://github.com/apple/swift-argument-parser) | `1.8.2` | Apache 2.0 + Runtime Library Exception | `swift-argument-parser-LICENSE.txt` | Resolved for upstream CLI targets; not linked by the macOS GUI app |

## Separately Downloaded Speech Models

Model weights are **not** bundled in `MyTranscriber.app`. When selected by the
user, models are downloaded directly from Hugging Face and remain subject to
their upstream licenses:

| Model | Upstream Authors | Core ML Conversion | License |
| --- | --- | --- | --- |
| Parakeet Ultra | [Moondream](https://huggingface.co/moondream/parakeet-ultra) (based on [NVIDIA Parakeet TDT 0.6B v3](https://huggingface.co/nvidia/parakeet-tdt-0.6b-v3)) | [mattt/parakeet-ultra-coreml](https://huggingface.co/mattt/parakeet-ultra-coreml) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Parakeet TDT 0.6B v3 | [NVIDIA](https://huggingface.co/nvidia/parakeet-tdt-0.6b-v3) | [mattt/parakeet-tdt-0.6b-v3-coreml](https://huggingface.co/mattt/parakeet-tdt-0.6b-v3-coreml) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Parakeet Unified EN 0.6B | [NVIDIA](https://huggingface.co/nvidia/parakeet-unified-en-0.6b) | [mattt/parakeet-unified-en-0.6b-coreml](https://huggingface.co/mattt/parakeet-unified-en-0.6b-coreml) | [NVIDIA Open Model License](https://www.nvidia.com/en-us/agreements/enterprise-software/nvidia-open-model-license/) |
| Qwen3-ASR 0.6B | [Alibaba / Qwen](https://huggingface.co/Qwen/Qwen3-ASR-0.6B) | [mattt/qwen3-asr-0.6b-coreml](https://huggingface.co/mattt/qwen3-asr-0.6b-coreml) | [Apache 2.0](https://www.apache.org/licenses/LICENSE-2.0) |
| Qwen3-ASR 1.7B | [Alibaba / Qwen](https://huggingface.co/Qwen/Qwen3-ASR-1.7B) | [mattt/qwen3-asr-1.7b-coreml](https://huggingface.co/mattt/qwen3-asr-1.7b-coreml) | [Apache 2.0](https://www.apache.org/licenses/LICENSE-2.0) |
| Apple Speech | Apple (macOS 26 `Speech` framework) | System framework | Apple macOS system software |

See [NOTICE](NOTICE) for full attribution notices, including the NVIDIA Open
Model License attribution statement.
