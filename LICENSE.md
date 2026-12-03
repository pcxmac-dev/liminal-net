# Licence requirements: liminal-net

## This repository's code

Everything in this repository is Liminal's own code, released under the **BSD Zero Clause License (0BSD)**: the Rust
library `liminal-net` and its Python bridge `liminal-net-py` (the `liminal_net` module). The full text is in
[LICENSE](LICENSE). You may use, copy, modify and distribute it for any purpose, with or without a fee, and nothing is
asked of you in return: no notice to keep, no credit to give, no conditions. It comes with no warranty.

The copyright holder (the Liminal authors, pcxmac-dev) may release *future* versions under a stricter licence if that is
ever needed. Every version already released stays 0BSD: a copy you have under 0BSD stays yours under 0BSD.
Contributions from outside are accepted only under 0BSD terms that keep that freedom: by offering one, you license it
under 0BSD, so it can go on with the code whatever licence a later version takes.

## Third-party parts in this repository

None. Every file here is Liminal's own, including the test vectors in `liminal-net/tests/`.

## Dependencies (installed, not included)

None of these is in this repository: cargo and pip fetch them.

Direct dependencies of `liminal-net`: tokio 1.54.1 (MIT), serde, serde_json, hmac, sha2, sha1, getrandom, thiserror and
windows-sys (all MIT OR Apache-2.0), indexmap (Apache-2.0 OR MIT). `liminal-net-py` adds **pyo3** 0.30.1 (MIT OR
Apache-2.0).

`Cargo.lock` holds 54 entries: 2 are ours and 52 third-party crates. Their licence families, as each crate declares
them (counted on 2026-12-03): MIT OR Apache-2.0 in its spellings (37), MIT (6), Apache-2.0 WITH LLVM-exception OR
Apache-2.0 OR MIT (3), Zlib (1), Unlicense OR MIT (1), BSD-3-Clause (1: subtle), (MIT OR Apache-2.0) AND Unicode-3.0
(1: unicode-ident, Unicode data), Apache-2.0 WITH LLVM-exception (1: target-lexicon, used at build time by pyo3), and
r-efi (MIT OR Apache-2.0 OR LGPL-2.1-or-later), which is built for UEFI targets only, never here, and whose MIT or
Apache-2.0 choice applies if it ever is.

All of these are notice-only: building and using them asks nothing of you. Whoever hands out a compiled
`liminal_net` (a wheel, a `.pyd`/`.so`, or a program linking the library) must carry each compiled crate's copyright
notice and licence text with it. No notices file is generated yet; one is to be generated before any binary is
handed out.

Build and run time, not shipped: **maturin** (MIT OR Apache-2.0), the build backend; **CPython** (the PSF licence),
whose stable ABI the extension uses from the user's own Python; on Windows the MSVC linker and runtime
(`VCRUNTIME140.dll`, Microsoft's terms: a Windows binary handed to others relies on Microsoft's Visual C++
redistributable). Tests only: **pytest** (MIT).

CI only: `.github/workflows/ci.yml` runs GitHub's `actions/checkout`, `actions/setup-python` and the Rust toolchain on
GitHub's runners.

Liminal's master licence summary: https://github.com/pcxmac-dev/liminal/blob/main/LICENSES.md
