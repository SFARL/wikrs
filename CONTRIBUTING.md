# Contributing to wikrs

wikrs values two things above feature count: faithful output inside its supported range, and explicit diagnostics outside it. Small, reproducible changes are welcome.

## Reporting a problem

Open a bug report with the smallest wikitext or XML input that reproduces the behavior. Include:

- `wikrs --version` or the git commit;
- the exact command or Rust API call;
- actual output, diagnostics, and expected output;
- whether the input came from a `pages-articles` or multistream dump.

Please remove private content before posting fixtures publicly.

## Development

Install stable Rust, then run:

```bash
cargo test --all-features
```

Changes under `src/` or `xtask/` follow the repository's evidence loop:

1. Add a focused test that fails before the implementation.
2. Implement the smallest complete behavior.
3. Run the CI gates in order:

   ```bash
   cargo fmt --all -- --check
   cargo clippy --all-targets --all-features -- -D warnings
   cargo test --all-features
   ```

4. Run `scripts/bench.sh` and investigate any change outside normal noise.
5. Record the result in `WORKLOG.md` and refresh the README scoreboard.

Parser changes may intentionally improve the coverage ratchet. Record new clean cases with:

```bash
BLESS_COVERAGE=1 cargo test --test parser_tests coverage_ratchet
```

Do not bless an unexplained regression. See [docs/TESTING.md](docs/TESTING.md) for the test model and [docs/RELEASING.md](docs/RELEASING.md) for releases.

## Scope

wikrs reads wikitext; it does not aim for byte-level MediaWiki compatibility, template or Lua expansion, or wikitext editing. Feature proposals are most useful when they include a real workload and representative input/output.
