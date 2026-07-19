# WASM Compatibility

octocrab v0.54.0+ is confirmed compatible with WebAssembly (wasm32-unknown-unknown).

## Verification
- WASM CI job: `cargo build --target=wasm32-unknown-unknown --no-default-features -F jwt-rust-crypto`
- Build output: `Finished `dev` profile [unoptimized + debuginfo]`
- No errors, only minor warnings unrelated to WASM

This resolves issue #224 where octocrab v0.16.0 failed to compile with Yew (WASM) due to reqwest's `ClientBuilder::user_agent()` not being available on WASM targets.
