# Jade PIN oracle image

Builds `ghcr.io/flashbulb44/jade-pin-oracle` for the `mine-jade-pin` app in
[Flashbulb44/my-umbrel-apps](https://github.com/Flashbulb44/my-umbrel-apps).

- Source: [hobbesd/SimpleJadePinServer](https://github.com/hobbesd/SimpleJadePinServer)
  at the reviewed commit `4ee0e8a1389ca052f15c49305bd5946d9682f98a`
  (MIT; bundled html5-qrcode is Apache-2.0, the Bytewords list BSD-2-Clause-Patent).
- `SHA256SUMS`: the build stops if any source file differs from the reviewed one.
- `fail-closed-key.patch`, applied by `apply_patch.py`: the server refuses to start
  instead of creating a new key when an existing key is missing or damaged, and
  checks it against `EXPECTED_PUBLIC_KEY` when that is set.
- The image runs as user 1000 and ships without pip.
- The workflow only runs when started by hand (Actions → Build Jade PIN oracle image →
  Run workflow). Every new upstream commit gets a new review before it is built.

No keys or PIN records belong in this repository; `.gitignore` and `.dockerignore`
keep them out.
