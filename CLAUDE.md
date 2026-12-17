# cgtools

Rust computer-graphics toolkit, mostly for WebAssembly: low-level GPU drivers (WebGL2, WebGPU, wgpu, Vulkan), renderers, math, tile/scene tooling, plus many browser examples, in one large Cargo workspace.

Read `rulebook.md` before adding crates, docs or tests; it is the single source of truth for workspace layout.

@conventions.md

## Commands

- Scoped check while working: `verb/test_only pkg::<crate>` (`cargo nextest run --all-features -p <crate>`). Clippy and doc tests the same way: `cargo clippy -p <crate> --all-targets --all-features -- -D warnings`, `cargo test --doc -p <crate> --all-features`.
- Full gate: `verb/test` (native nextest + doctests + clippy, wasm32 check of browser examples, browser wasm test suites). It builds the whole workspace; run it only when asked or at the end of a task.
- Browser wasm tests: `cargo test --target wasm32-unknown-unknown -p <crate> --test <file>`; `.cargo/config.toml` routes them through `script/wasm_test_runner.sh` (needs `wasm-bindgen-test-runner` and `CHROMEDRIVER`).
- Run an example: `cd examples/<group>/<name> && trunk serve --release`, or `action/run <partial name>` from anywhere.
- Assets live in DVC, not git: `dvc pull` (or `dvc pull assets/gltf`); a fresh clone or worktree has none.

## Architecture

- `module/min/` L0 drivers (`minwebgl`, `minwebgpu`, `minwgpu`, `minvulkan`, shared `mingl`); `module/helper/` engines and tools (`renderer`, `tilemap_renderer`, `tilemap_scene`, `gpu_hal`, `line_tools`, ...); `module/math/`, `module/shader/` (shader_chunks family), `module/alias/`, `module/blank/` (placeholder names).
- The L0–L5 layer ladder in `rulebook.md` says where each rendering crate sits and what it may depend on; contracts are in `docs/layer/`, cross-crate decisions in `docs/adr/` and `docs/pattern/`.
- Examples are workspace members via globs (`examples/minwebgl/*` etc.); each example dir must contain a crate.
- Per-crate docs: `docs/<type>/NNN_name.md` (no monolithic `spec.md`), `readme.md`, `roadmap.md`.
- Tasks and bugs: `task/` (state folders, `task/readme.md` holds `highest_id`), bugs in `task/bug/`.

## Rules

- Build, test and lint only the crates you touched (`-p <crate>`), never the whole workspace: it has ~125 packages, a full build takes long and fills the disk.
- Never set `RUSTFLAGS`/`RUSTDOCFLAGS` in the environment: they replace the `--cfg web_sys_unstable_apis` flags from `.cargo/config.toml` and the workspace stops compiling.
- House style (read 1–2 files of the crate first and match it; not enforced by clippy):
  - spaces inside brackets and around type colons: `#[ cfg( test ) ]`, `Vec< T >`, `fn f( a : T ) -> U`;
  - braces on their own line, 2-space indent;
  - `mod private { ... }` with the items, exposed through `mod_interface::mod_interface!` (`layer`, `own use`, ...);
  - `//!` header on every module, `///` on every public item (`missing_docs = "warn"`);
  - error enums use `error_tools`; every `allow`/`expect` carries `reason = "..."`.
- Editions differ per crate: `tilemap_renderer`, `tilemap_scene`, `behaviour_tree`, `minwgpu`, `minvulkan` and the `shader_chunks*` crates are 2024, the rest 2021. Check the crate's `Cargo.toml`.
- Fixing a pre-existing bug (or when review asks for a BUG record): add `task/bug/completed/NNN_<crate>_<summary>.md` (copy a recent one), a row in `task/bug/readme.md`, bump `highest_id` in `task/readme.md`, put `Fix(BUG-NNN)` / `(BUG-NNN)` in the fix commit or comment, and mark the test with `// test_kind: bug_reproducer(BUG-NNN)`. Take NNN as the max `BUG-[0-9]+` across all remote branches, not just `highest_id`: open PRs claim numbers in parallel.
- After merging master into a branch: compile and test each touched crate even if the merge was clean. Master renames functions verb_noun → noun_verb (`apply_blend` → `blend_apply`); new code on the branch that calls an old name merges without conflict and only the compiler catches it. If master deleted a `spec.md` in favour of `docs/`, accept the deletion.
- Downstream projects pin cgtools branches by commit: never rebase or force-push such branches, merge PRs with a merge commit. `tilemap_renderer` users rely on premultiplied-alpha tinting (`u_premultiplied`, `tint.glsl`); after merging master into an old branch, `git grep -n premultipl` to confirm it survived.

## Gotchas

- `Cargo.lock` is gitignored. A new worktree resolves fresh versions (e.g. a newer `wasm-bindgen`, and the test runner then fails with a schema-version mismatch): copy the main checkout's `Cargo.lock` into it first.
- Each wasm test file under `tests/` needs its own `wasm_bindgen_test_configure!( run_in_browser )` (see `rulebook.md`).
- Browser read-back tests: do not compare a 0.5 channel to a fixed byte; 127.5 is a tie and the GPU may give 127 or 128. Read the clear colour back and compare to that.
- `trunk serve` leaves an ignored `dist/` in the example dir. On a branch without that example, the `examples/<group>/*` member glob then fails ("failed to read .../Cargo.toml"). Delete `dist/` after live checks.
- `cargo ... --all-features --target wasm32-unknown-unknown` over examples gives false errors (mutually exclusive backend features, native-only deps like `ash`, `criterion`); scope by crate and feature.
- WebGL2 is not GL ES 3.0 (spec section 6): no texture swizzle (`TEXTURE_SWIZZLE_*` is `INVALID_ENUM`); `LUMINANCE`/`LUMINANCE_ALPHA` sample as `(L, 0, 0, 1)`, so grayscale shows as red; expand to RGBA on CPU or in the shader.
- `ELEMENT_ARRAY_BUFFER` binding belongs to the bound VAO: create and bind the VAO before uploading the index buffer, otherwise you overwrite the previously bound VAO's indices (a past `line_tools` bug).
- Some shader files are CRLF on master (e.g. `tilemap_renderer` `mesh.frag`, `sprite.frag`) and `.gitattributes` does not normalise; keep their line endings.
