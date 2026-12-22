# Contributing

Thanks for helping. Two things matter more than anything else here.

**Never share client data.** Not in issues, not in tests, not in screenshots. Describe an
export with `sap-bin info --fields` and `scripts/compare.py`, which print structure and
counts but no values. Build test fixtures with the synthetic encoders
(`sap_bin_parser.testing` in Python, `sap_bin::sample` in Rust).

**Keep the two implementations in step.** The Python library is the reference; the Rust
engine must produce byte-identical CSV and value-identical Parquet. A change to decoding
rules goes into both, with a case in `tests/test_cross_implementation.py`.

## Layout

| Path | What |
|---|---|
| `src/sap_bin_parser/` | Python library and `sap-bin-py` CLI |
| `rust/src/` | Rust engine, CLI, local app and web service |
| `rust/web/` | The page and the usage dashboard: plain HTML and JavaScript, embedded in the binary, with no build step and no runtime dependencies. The stylesheet `app.css` is compiled from Tailwind CSS in `rust/web/styles/`; after changing the markup or the styles, run `npm install && npm run build:css` in `rust/web` and commit the result |
| `rust/wasm/` | The engine's WebAssembly bindings, for converting in the browser. `scripts/build-wasm.sh` builds them into `rust/web/wasm/`, which the binary embeds when it is there (`rust/build.rs`); without it the page converts on the server |
| `tests/` | Python tests, including the cross-implementation suite |
| `rust/web/tests/` | Browser end-to-end test (Playwright) |
| `scripts/` | `compare.py` for real exports, `prove-stores-nothing.sh` |
| `docs/`, `docs/ru/` | The user documentation, in English and Russian, linked from `README.md` and `README.ru.md`. A change to one language goes into the other, and the navigation lines at the top of each page stay in step |

## Checks

No pipeline runs these on a pull request: run them yourself and say in it what you ran.

```bash
pip install -e '.[dev]'
ruff check src tests scripts && ruff format --check src tests scripts
cargo fmt --check && cargo clippy --all-targets -- -D warnings
cargo test
cargo build --release && pytest               # includes Rust-vs-Python parity
scripts/prove-stores-nothing.sh               # Linux, needs strace
cd rust/web && npm install && npm run build:css  # after changing the page's markup or styles
scripts/build-wasm.sh                            # the engine for the browser (needs clang)
cargo clippy -p sap-bin-wasm --target wasm32-unknown-unknown -- -D warnings
cd rust/web/tests && npm install && npm test  # the page in Chromium
```

## Releasing

Bump the version in `rust/Cargo.toml` and `src/sap_bin_parser/__init__.py`, add a
`CHANGELOG.md` entry, and push a tag `vX.Y.Z`. The tag publishes nothing by itself: build the
apps for Windows, macOS and Linux, the Python wheel, `sap-bin.pyz` and the container image by
hand, then publish them as a GitHub release and to GHCR. The workflows that used to do this are
in history (`git show f2019ca1:.github/workflows/release.yml`, and `docker.yml`).

The package is not on PyPI.
