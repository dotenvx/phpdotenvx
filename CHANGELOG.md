# Changelog

## Unreleased

## 1.1.11 (2026-12-08)

- Release alongside dotenvx 3.0.0-rc9. No changes to loading.

## 1.1.10 (2026-12-08)

- Add `exec:` and `expand:` arguments to `load()`. `expand` stays on by default; `DOTENV_EXPAND=false` and Dotenv.toml `expand = false` also turn it off.

- BREAKING: `$(...)` command substitution is off by default. Pass `exec: true`, set `DOTENV_EXEC=true`, or add `exec = true` to Dotenv.toml.

- Treat command substitution output as text, escape command substitution with `\$(`, and use environment variables that are already set exactly as given.

## 1.1.9 (2026-12-06)

- Use `dotenvx sdk resolve` for delegated key resolution, with compatibility for older CLIs.

## 1.1.8 (2026-12-03)

- Add built-in ML-KEM-768/AES-256-GCM envelope support through the shared primitives and SDK, including Base64 public keys and private seeds.

## 1.1.7 (2026-11-30)

- Accept Classic private keys with v3 public keys and ciphertext, and v3 private keys with Classic ciphertext.
- Build the Apple Silicon extension with matching Clang and libclang headers.
- Add a runnable Composer Quickstart and document file selection and encrypted deployment.

## 1.1.5 (2026-11-23)

- **Breaking change.** The loader now discovers only `Dotenv.toml` and `dotenv.toml`. Rename any `Dotenvx.toml` or `dotenvx.toml` configuration.

## 1.1.4 (2026-11-22)

- Prefer `Dotenv.toml` and `dotenv.toml` for configuration and accept the previous filenames as fallbacks.

## 1.1.3 (2026-11-22)

- Look for private keys in both adjacent key files and the project’s `.env.keys`.

## 1.1.2 (2026-11-21)

- Support v3 public keys, private keys, and ciphertext. Improve matching of locally available private keys.

## 1.1.1 (2026-11-15)

- Redact configured secret values from standard output.

## 1.1.0 (2026-11-14)

- Add validation, storage, and redaction policies through the shared loader. This release reads `Dotenvx.toml` or `dotenvx.toml`.

## 1.0.4 (2026-11-14)

- Update the shared primitives to 4.4.4.

## 1.0.3 (2026-11-14)

- Update the shared primitives to 4.4.3.

## 1.0.2 (2026-11-14)

- Support Armor server-side decryption through a compatible dotenvx CLI. Update the shared primitives to 4.4.2.

## 1.0.1 (2026-11-14)

- Omit key-source diagnostics from the injection summary when the loader can preserve existing values without decrypting. Update the shared primitives to 4.4.1.

## 1.0.0 (2026-11-13)

- Mark the native PHP package stable with the same loader as 0.1.6.

## 0.1.6 (2026-11-13)

- Display files under the working directory as relative paths in injection summaries and update the Quickstart.

## 0.1.5 (2026-11-13)

- Publish the Composer wrapper alongside the native PIE extension. The shared Rust loader supports immutable and mutable loading, strict errors, and key discovery.
- Add opt-in resolution of `op://` and `bw://` secret references with `resolveReferences: true`.

## Earlier history

See the [original PHP prototype](https://github.com/dotenvx/phpdotenvx/tree/v0.0.1).
