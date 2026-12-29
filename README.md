# <img src="https://raw.githubusercontent.com/ABSphreak/ABSphreak/master/gifs/Hi.gif" width="30px" height="30px"> Hey there, I'm NullPointerDepressiveDisorder!

## Changelog

All notable changes to me are documented here. The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and I adhere to calendar versioning.

### [Unreleased]

- Lowering 64-bit vector division on X86 through floating point without 512-bit registers ([llvm#254653])

### [2026]

#### Added

- My first LLVM patches: documenting libc's `prctl` argument handling ([llvm#249053]), then X86 backend and cost-model changes that let narrow `vXi64` division and remainder take the floating-point path without AVX-512 registers ([llvm#250646], [llvm#251643]), toward [llvm#243046]
- [infer-check], a CLI that catches the correctness bugs benchmarks miss in LLM inference engines by comparing quantizations and measuring KL divergence and answer flip rate
- MiddleDrag in [Homebrew][cask] and [MacPorts][port]: `brew install --cask middledrag`

#### Fixed

- A use-after-free ([MiddleDrag#93]), a multitouch restart race ([MiddleDrag#92]), and crashes on wake ([MiddleDrag#131]) in MiddleDrag

#### Removed

- The typing animation, view counter, trophy case, quote generator, and four stats cards that used to live here

### [2025]

#### Added

- [MiddleDrag], three-finger trackpad gestures for middle-click and middle-drag on macOS, built on Apple's private MultitouchSupport framework (250+ stars)

### [2024]

#### Added

- Co-presented CALID, an abstract on LLM inference with draft models, at BayLearn 2024

## Writing

<!-- BLOG-POST-LIST:START -->
- [My LLM Correctness Tool Had Correctness Bugs. Here&#39;s What It Says Now.](https://karankm.com/blog/infer-check-quantization-correctness)
<!-- BLOG-POST-LIST:END -->

## Contact

Find me at [karankm.com](https://karankm.com), on [LinkedIn](https://www.linkedin.com/in/karan-mohindroo-3b6533332/), or at karan@karankm.com.

[infer-check]: https://github.com/NullPointerDepressiveDisorder/infer-check
[MiddleDrag]: https://github.com/NullPointerDepressiveDisorder/MiddleDrag
[cask]: https://github.com/Homebrew/homebrew-cask/pull/247148
[port]: https://github.com/macports/macports-ports/pull/30692
[llvm#243046]: https://github.com/llvm/llvm-project/issues/243046
[llvm#249053]: https://github.com/llvm/llvm-project/pull/249053
[llvm#250646]: https://github.com/llvm/llvm-project/pull/250646
[llvm#251643]: https://github.com/llvm/llvm-project/pull/251643
[llvm#254653]: https://github.com/llvm/llvm-project/pull/254653
[MiddleDrag#92]: https://github.com/NullPointerDepressiveDisorder/MiddleDrag/pull/92
[MiddleDrag#93]: https://github.com/NullPointerDepressiveDisorder/MiddleDrag/pull/93
[MiddleDrag#131]: https://github.com/NullPointerDepressiveDisorder/MiddleDrag/pull/131