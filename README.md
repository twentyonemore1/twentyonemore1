### Hi, I'm twentyonemore1

I build and benchmark local AI on Intel Arc Pro B70s and RTX 3090s in my home lab, and I run Linux on an old iPhone X.

[![Hugging Face](https://img.shields.io/badge/Hugging_Face-foobarbif-FFD21E?style=flat&logo=huggingface&logoColor=FFD21E&labelColor=222222)](https://huggingface.co/foobarbif)
[![X](https://img.shields.io/badge/%40twentyonemore1-111111?style=flat&logo=x&logoColor=FFFFFF)](https://x.com/twentyonemore1)

## Projects

- [**fyt-obd-deck**](https://github.com/twentyonemore1/fyt-obd-deck) — Non-root Android 13 FYT/UIS7870SC head-unit toolkit with a userspace USB OBDLink EX hub, trail-camera mux, 3D IMU horizon, and FORScan TCP bridge.
- [**terrene**](https://github.com/twentyonemore1/terrene) — Offline beat-locked adaptive telemetry soundtrack and 3D topographic visualizer using WebAudio, Demucs stems, and OBD-II / sim-racing adapters.
- [**iphone-x-linux-suite**](https://github.com/twentyonemore1/iphone-x-linux-suite) — Touch-first PyQt6 OLED app suite and hardware verification toolkit for iPhone X running Arch Linux ARM64 (OrchardLinux).
- [**trailsift**](https://github.com/twentyonemore1/trailsift) — Offline local-AI trail-camera photo sorter and HTML scouting report builder pairing MegaDetector v5a ONNX with a local VLM.

## Contributions

- [**OrchardLinux**](https://github.com/OrchardLinux) — 9 merged PRs advancing Linux hardware support on iPhone X (`d22`/`d221`, Apple A11): speakers and microphones ([`linux#622`](https://github.com/OrchardLinux/linux/pull/622), [`orchard#1053`](https://github.com/OrchardLinux/orchard/pull/1053)), cameras and Quad-LED torch ([`linux#635`](https://github.com/OrchardLinux/linux/pull/635), [`orchard#1057`](https://github.com/OrchardLinux/orchard/pull/1057)), rear 2x telephoto ([`linux#703`](https://github.com/OrchardLinux/linux/pull/703)), Taptic Engine haptics ([`linux#702`](https://github.com/OrchardLinux/linux/pull/702)), touchscreen offset and gesture fixes ([`linux#704`](https://github.com/OrchardLinux/linux/pull/704), [`omarchy-a#608`](https://github.com/OrchardLinux/omarchy-a/pull/608)), and verified hardware status tracking ([`orchard#1077`](https://github.com/OrchardLinux/orchard/pull/1077)).
- [**B-Line**](https://github.com/nxtlvlyt/b-line) — 2 merged PRs improving Intel Arc Pro B70/B65 stability under WSL2: capping startup pinned host memory below the Windows 10 GPADL limit ([`#33`](https://github.com/nxtlvlyt/b-line/pull/33)) and safer prefix-cache and GPU-sampling defaults ([`#187`](https://github.com/nxtlvlyt/b-line/pull/187)).

## Models

Public quantizations, speculative drafters, and benchmarks live on [**huggingface.co/foobarbif**](https://huggingface.co/foobarbif):

- [**Qwen4-35B-A3B-DFlash2-GGUF**](https://huggingface.co/foobarbif/Qwen4-35B-A3B-DFlash2-GGUF) — First GGUF conversion of `RadixArk/Qwen4-35B-A3B-Dflash2` for `llama.cpp`, with single-card Intel Arc Pro B70 tuning recipes and benchmarks.
- [**Mistral-5-Nano-NemoChonk-95B-A7B-B70-GGUF**](https://huggingface.co/foobarbif/Mistral-5-Nano-NemoChonk-95B-A7B-B70-GGUF) — Native `MXFP4_MOE` GGUF and multi-GPU Intel Arc Pro B70 Vulkan build for `NemoChonk-Nano-95B-A7B-Preview` with long-context DSA and 3-token MTP speculative decoding.
- [**Muse-Glimmer-1.5-30B-B70-GGUF**](https://huggingface.co/foobarbif/Muse-Glimmer-1.5-30B-B70-GGUF) — Mixed-precision GGUF suite, multi-domain imatrix, and Fast DFlash-2 drafter ladder for `Muse-Glimmer-1.5-30B`, tuned and benchmarked on a single 32 GB Intel Arc Pro B70.
