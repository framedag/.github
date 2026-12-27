<p align="center">
  <img src="framedag-mark.svg" alt="FrameDAG" width="76" height="76" />
</p>

# FrameDAG

**Self-hosted C++20 visual DAG engine & Studio for real-time video AI** · [framedag.com](https://framedag.com)

FrameDAG pairs a pure **C++20** frame-level computer vision DAG engine (with a zero-copy POSIX `/dev/shm` + UDS Python operator sandbox, native RTSP/ONVIF/GB/T 28181/WHEP ingest, and React Flow + Three.js Studio) with **FrameDAG Media**, a pure C++20 WebRTC M161 media server.

## Repositories

| Repository | Role | Stack |
| --- | --- | --- |
| [**`framedag-platform`**](https://github.com/framedag/framedag-platform) *(Flagship)* | Frame-level Visual DAG engine, zero-copy Python sandbox, device discovery (SADP/ISAPI/ONVIF/DHIP/GB/T 28181), control plane & **FrameDAG Studio** | C++20, OpenCV, Boost.Beast, gRPC, Python, React 19, React Flow, Three.js |
| [**`framedag-example-packs`**](https://github.com/framedag/framedag-example-packs) | Optional native C ABI & Python operator packs (ONNX Runtime, OpenVINO, TensorRT, LibTorch, SAM, VGGT, 4DGS) | C++20 SDK, Python SDK, `framedag.pack.v1` |
| [**`framedag`**](https://github.com/framedag/framedag) *(FrameDAG Media)* | Pure C++20 WebRTC & media server (WebRTC M161, 2-symbol ABI isolation, SFU/MCU, recording, streaming, cascading, SIP) | C++20, WebRTC M161, FFmpeg 6 (LGPL), gRPC |
| [**`framedag-edge`**](https://github.com/framedag/framedag-edge) | WebSocket / WHIP / WHEP Portal, Edge REST API & React Console for FrameDAG Media | C++20, Crow, IXWebSocket, React, Vite |
| [**`framedag-contracts`**](https://github.com/framedag/framedag-contracts) | Shared Protocol Buffer & gRPC contracts across all FrameDAG components | Protobuf, gRPC |

## Quick Start (Docker Compose)

Try the flagship **FrameDAG** platform and Studio in under a minute:

```bash
git clone https://github.com/framedag/framedag-platform.git
cd framedag-platform
docker compose up -d
```

Open <http://localhost:3000> and sign in with the default demo credentials (`admin` / `framedag-demo-admin`).

## Architecture Highlights

- **Zero-copy Python Sandbox** — Run Python `@operator` nodes over POSIX `/dev/shm` + Unix domain sockets with timeout circuit-breakers and automatic crash recovery.
- **Clean Plugin Boundary** — Core engine stays decoupled from inference/training runtimes; ONNX Runtime, OpenVINO, TensorRT, and LibTorch plug in via a stable C ABI and declarative `framedag.pack.v1` manifests.
- **Industrial & Surveillance Native** — Built-in RTSP, WHEP, ONVIF, Hikvision SADP/ISAPI, Dahua DHIP, and GB/T 28181 SIP/RTP-PS ingest.
- **2-Symbol WebRTC ABI Isolation** — FrameDAG Media strips Node.js, `node-gyp`, RabbitMQ, and Boost from OWT-Server, upgrades to WebRTC M161, and exports only 2 symbols from `libframedag_rtc_adapter.so`.
- **Enterprise License Hygiene** — Apache-2.0 source, REUSE/SPDX headers, CycloneDX SBOM checks, LGPL-only FFmpeg distribution builds, and explicit gates on non-commercial model weights.

## Community

- **Questions & Ideas**: [framedag-platform Discussions](https://github.com/framedag/framedag-platform/discussions) · [framedag Discussions](https://github.com/framedag/framedag/discussions)
- **Bug Reports & Feature Requests**: Open an issue in the relevant repository.
- **Website**: [framedag.com](https://framedag.com)
