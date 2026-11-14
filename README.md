# Avalon Performance Setup

An interactive TUI wizard (`avalon-performance-setup.sh`) to inspect, apply, and revert host-level Linux performance optimizations for running **[Avalon](https://github.com/freriadoc/Avalon)** — the llama.cpp fork tuned for Qwen3.8-Flash-Next on one consumer GPU with the model's experts in system RAM — and to install, update, serve, and benchmark Avalon as a systemd service.

Adapted from **[bramvanoploo/strata-performance-setup](https://github.com/bramvanoploo/strata-performance-setup)** (MIT License), which targets the [Strata](https://github.com/Niko1221/Strata) engine. All engine-agnostic host tuning is the original author's work; the Avalon install / service / benchmark integration replaces the Strata-specific parts.

> **Status: untested on real hardware.** This adaptation was produced without a GPU host to run it on. The engine-agnostic tuning steps are unchanged from the upstream wizard; the Avalon install/service/benchmark paths are new and should be treated as a first draft. The NVIDIA Blackwell (RTX 50 series, sm_120) build path in particular needs CUDA 12.8+ (CUDA 13 recommended) and has not been verified. Please open an issue with what breaks.

## Quick Start

```bash
curl -fsSL https://raw.githubusercontent.com/azjhf-dev/avalon-performance-setup/main/avalon-performance-setup.sh -o ~/avalon-performance-setup.sh && chmod +x ~/avalon-performance-setup.sh && ~/avalon-performance-setup.sh
```

> **Why download instead of `curl ... | bash`?**
> `avalon-performance-setup.sh` is an interactive TUI that reads your menu selections from standard input. Saving it first keeps your terminal attached for interactive prompts and `sudo` authentication.

Or clone and run:

```bash
git clone https://github.com/azjhf-dev/avalon-performance-setup.git
cd avalon-performance-setup
chmod +x avalon-performance-setup.sh
./avalon-performance-setup.sh
```

## What it does

The wizard auto-detects your distribution (Arch / Fedora / Debian / openSUSE families), CPU, RAM, GPU(s) (NVIDIA, AMD, Intel Arc, Jetson), laptop vendor, and bootloader, then presents only the optimizations applicable to your machine. Everything can be applied or reverted from the wizard.

**Host tuning (engine-agnostic, unchanged from upstream):**

- Unlimited memlock + realtime privileges (weights/KV cache stay pinned)
- CPU performance governor, tuned profiles, Intel RAPL / Ryzen APU power limits
- PCIe ASPM performance policy, IOMMU passthrough mode for multi-GPU
- Kernel VM/sysctl/THP tuning, compressed zram swap, NUMA controls
- irqbalance, sched_ext BPF scheduler (Arch), ananicy-cpp / bpftune
- NVIDIA: nvidia-persistenced, persistent power limits, clock locks, ECC off, Dynamic Boost
- AMD: DPM high-performance level, APU unified memory limit
- Intel Arc: frequency lock, compute runtime
- Laptop thermal profiles: MSI, ASUS, Dell, Lenovo Legion, TUXEDO, System76
- NVMe I/O scheduler/read-ahead (faster model loading — matters when Avalon streams experts from disk on low-RAM machines)
- Network serving tuning (somaxconn, TCP Fast Open, BBR)
- Headless boot target, sleep/suspend masking for always-on serving

**Avalon engine management:**

- **Install**
  - AMD RDNA3/RDNA4: runs Avalon's official ROCm installer (machine checks, build, model download, launcher).
  - NVIDIA (incl. Blackwell RTX 50 series): clones `freriadoc/Avalon`, detects the GPU's compute capability (`sm_120` on Blackwell), builds `llama-server` with `GGML_CUDA=ON`, downloads the ~89 GiB [Avalon GGUF](https://huggingface.co/freriadoc/Qwen3.8-Flash-Next-Avalon-GGUF) on request, and installs the `avalon-server` launcher in `~/.local/bin`.
- **Update**: compares the local checkout against upstream (`git ls-remote`), pulls `--ff-only`, rebuilds, restarts the service.
- **Service**: installs `avalon.service` (systemd) from a saved preset in `~/.config/avalon/presets/<name>.conf` (just an `AVALON_ARGS="..."` line). Default presets: full 256k context, 64k, 32k. `LimitMEMLOCK=infinity`; honors the wizard's NUMA interleave and Intel P-core pinning steps.
- **Benchmark**: benchmarks the running server over its OpenAI-compatible API (`/v1/completions`), reporting decode and prefill tok/s from the server's own timings, with average GPU/CPU/system power sampling.
- **Coupled benchmark history**: every benchmark records which host optimizations were active, so you can see which tuning actually moved tok/s and restore a past configuration with one selection.

## Environment overrides

| Variable | Default | Purpose |
| --- | --- | --- |
| `AVALON_REPO` | `https://github.com/freriadoc/Avalon` | Source repo to clone/update from (e.g. your own fork) |
| `AVALON_HF_REPO` | `freriadoc/Qwen3.8-Flash-Next-Avalon-GGUF` | Hugging Face model repo |
| `AVALON_DIR` | `~/Avalon` | Source checkout |
| `AVALON_MODEL_DIR` | `~/Avalon-models/Qwen3.8-Flash-Next-Avalon-GGUF` | Model files |
| `AVALON_PORT` | `8080` | API port |
| `AVALON_CUDA_ARCH` | auto-detected from `nvidia-smi` | CUDA arch for the build (`120` for Blackwell) |

## Requirements

- systemd-based Linux (Arch, Fedora, Debian/Ubuntu, openSUSE families)
- An AMD RDNA3/RDNA4 GPU with ROCm 7.x, or an NVIDIA GPU with CUDA (12.8+/13 for Blackwell)
- ≥ 16 GiB RAM (32+ recommended — the model's experts live in RAM), ~98 GiB free disk
- `sudo` for the host tuning steps

## License

MIT — same as the upstream [strata-performance-setup](https://github.com/bramvanoploo/strata-performance-setup) this is adapted from, and as [llama.cpp](https://github.com/ggml-org/llama.cpp) / Avalon. The model files are under the Qwen Community License 1.0.
