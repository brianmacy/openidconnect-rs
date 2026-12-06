# About this fork

This repository is a fork of
[ramosbugs/openidconnect-rs](https://github.com/ramosbugs/openidconnect-rs), maintained by Brian
Macy. The changes live on the `jiff` branch; `main` is kept identical to upstream `main` so that
upstream changes merge cleanly.

The fork exists so that downstream projects can depend on `openidconnect` with a strict
`cargo deny` policy (`unmaintained = "all"`, `unsound = "all"`, `yanked = "deny"`, no ignored
advisories). Upstream `openidconnect` 4.x and `oauth2` 5.x depend on `chrono`, which is flagged as
unmaintained by [RUSTSEC-2026-0543](https://rustsec.org/advisories/RUSTSEC-2026-0543).

It is not published to crates.io. Depend on it by git revision:

```toml
openidconnect = { git = "https://github.com/brianmacy/openidconnect-rs", rev = "<commit>" }
```

## Base

Upstream `main` at commit `9edc936b331641cf3e4841bd192c9268ad70e004` ("Fix panic on HMAC
signatures of unexpected length (#263)"), two commits after the 4.1.0 release. This includes the
unreleased `rsa` 0.10 upgrade that fixes RUSTSEC-2023-0071
([PR #259](https://github.com/ramosbugs/openidconnect-rs/pull/259)). The crate version is left at
upstream's `4.1.0`; only the `repository` metadata points at this fork.

## Changes

| Change | Reason | Upstream reference |
| --- | --- | --- |
| Depend on `oauth2` from the [brianmacy/oauth2-rs](https://github.com/brianmacy/oauth2-rs) `jiff` branch, pinned by `rev` | That fork replaces `chrono` with `jiff` in `oauth2` (upstream PR #355 plus fixes; see its FORK.md) | [oauth2 #351](https://github.com/ramosbugs/oauth2-rs/issues/351), [oauth2 #355](https://github.com/ramosbugs/oauth2-rs/pull/355) |
| Replace `chrono` with `jiff` 1.x (`std` feature only; `js` on `wasm32` to keep `Timestamp::now()` working there, as `chrono`'s `wasmbind` did) | `chrono` is unmaintained (RUSTSEC-2026-0543); no time zone database is needed for UTC instants | [issue #256](https://github.com/ramosbugs/openidconnect-rs/issues/256) |
| Strict RFC 3339 parser for the `accept-rfc3339-timestamps` feature | Accept exactly the grammar accepted before (`jiff`'s parser is more lenient) | issue #256 |
| Tests for timestamp (de)serialization, RFC 3339 parsing and expiry boundaries | Cover the reimplemented behavior | issue #256 |
| Dev-dependencies: `color-backtrace` 0.5 to 0.7, `env_logger` 0.9 to 0.11 | The old versions pulled in `atty` (RUSTSEC-2024-0375, RUSTSEC-2021-0145), `humantime` (RUSTSEC-2026-0542) and `adler` (RUSTSEC-2025-0056) | |
| Regenerate `Cargo-1.88.lock` (MSRV lockfile); MSRV stays 1.88 | Dependency changes | |
| CI: remove the `cargo audit --ignore RUSTSEC-2020-0159` chrono exemption; skip the codecov upload outside the upstream repository | `chrono` is no longer a dependency; do not publish coverage from the fork | |
| `deny.toml` with a strict policy | Enforce the goal of the fork (`cargo deny check`, `cargo deny --all-features check`) | |

## Public API changes (breaking)

Every `chrono::DateTime<Utc>` in the public API is now a `jiff::Timestamp`:

| Item | Upstream | This fork |
| --- | --- | --- |
| `IdTokenClaims::new` (`expiration`, `issue_time` arguments) | `DateTime<Utc>` | `Timestamp` |
| `IdTokenClaims::expiration`, `issue_time` and their setters | `DateTime<Utc>` | `Timestamp` |
| `IdTokenClaims::auth_time`, `set_auth_time` | `Option<DateTime<Utc>>` | `Option<Timestamp>` |
| `updated_at`, `set_updated_at` on `StandardClaims`, `IdTokenClaims`, `UserInfoClaims` | `Option<DateTime<Utc>>` | `Option<Timestamp>` |
| `ClientRegistrationResponse::client_id_issued_at`, `client_secret_expires_at` and setters | `Option<DateTime<Utc>>` | `Option<Timestamp>` |
| `IdTokenVerifier::set_time_fn` | `Fn() -> DateTime<Utc>` | `Fn() -> Timestamp` |
| `IdTokenVerifier::set_issue_time_verifier_fn` | `Fn(DateTime<Utc>) -> Result<(), String>` | `Fn(Timestamp) -> Result<(), String>` |
| `IdTokenVerifier::set_auth_time_verifier_fn` | `Fn(Option<DateTime<Utc>>) -> Result<(), String>` | `Fn(Option<Timestamp>) -> Result<(), String>` |
| Re-exported `oauth2` items (`TokenIntrospectionResponse::exp`/`iat`/`nbf`, `DeviceAccessTokenRequest::set_time_fn`) | `chrono` types | `jiff::Timestamp` (from the `oauth2` fork) |

Migration is mechanical: `Utc::now()` becomes `Timestamp::now()`, `Utc.timestamp_opt(s, 0)`
becomes `Timestamp::from_second(s)`, and `chrono::Duration::seconds(n)` becomes
`jiff::SignedDuration::from_secs(n)`.

## Behavior

The wire format is unchanged. Timestamp claims are serialized as integer seconds since the Unix
epoch, rounded down. They are deserialized from integers or floats (fractional seconds kept to
nanosecond precision) and, with the `accept-rfc3339-timestamps` feature, from RFC 3339 strings
matching `YYYY-MM-DD(T|t| )HH:MM:SS[.fraction](Z|z|+HH:MM|-HH:MM)`. Expiry is still checked as
`now >= exp`; the `iat`/`auth_time` hooks receive the same instants as before.

Observable differences from `chrono`:

- `jiff::Timestamp` covers roughly years -9999 to 9999 (`Timestamp::MAX` is
  9999-12-30T22:00:00Z), while `chrono::DateTime<Utc>` covers roughly +/-262,000 years. Timestamp
  claims outside the `jiff` range now fail to deserialize. This includes the "never" sentinel
  `253402300799` (9999-12-31T23:59:59Z).
- An RFC 3339 leap second (`23:59:60`) is represented as `23:59:59` (with any fraction kept);
  `chrono` represented it as a leap second. The integer seconds are the same.
- The `ClaimsVerificationError::Expired` message formats times as RFC 3339
  (`2018-12-16T03:49:09Z`) instead of `2018-12-16 03:49:09 UTC`.

## Merging upstream

```sh
git fetch upstream
git checkout main && git merge --ff-only upstream/main && git push origin main
git checkout jiff && git merge -S main
```

Then re-run `cargo test --all-features`, `cargo clippy --all-targets --all-features`,
`cargo deny check` and `cargo deny --all-features check`, and regenerate `Cargo-1.88.lock` if the
dependencies changed. To pick up a new commit of the `oauth2` fork, update the `rev` in
`Cargo.toml`.

## Retirement

The upstream maintainer has said replacing `chrono` is a breaking change requiring new major
releases of both `oauth2` and `openidconnect`. Once upstream releases equivalents, downstream
projects should move back to the crates.io releases and this fork should be archived.
