# Changelog

All notable changes to `lofty-pm` are documented here. Newest first. The project follows
[SemVer](https://semver.org/); until 1.0, minors carry the breaking-change signal.

## 0.4.0 — 2026-12-12

- **Breaking: lofty is called with `--profile <name>`, from the new `lofty_profile` setting.** lofty
  0.3.0 requires the flag and has no default profile, so this release needs lofty 0.3.0 or later.
  Upgrading: `lofty profiles adopt <name>`, then `lofty-pm config set lofty_profile <name>`.
- Without `lofty_profile`, lofty-pm makes no account call through lofty: `init`'s `lofty_auth` check fails naming the
  setting, and `votes context` reports `degraded` with the same reason. Scanning and tracking carry on.
- `votes context`'s `lofty_queries`, `init`'s `lofty_auth` check and every lofty failure name the profile.

## 0.3.0 — 2026-12-11

- gro and grw are called with `--profile <name>`, never `--ref`: gro 2.0.20 rejects `--ref`, so every
  scan failed with "unknown flag: --ref". The mailbox's profile is the new `gro_profile` setting; a
  config that still holds `gro_ref` keeps working through that ref's profile segment
  (`google-readonly/work` is `work`).
- grw's `mail label` (with `label_processed`) passes the same `--profile`, so it labels the mailbox gro
  read instead of grw's default account.
- No profile configured is a usage error (exit 2) naming `lofty-pm config set gro_profile <name>`:
  gro and grw have no default profile.
- `init`'s re-auth hint is `gro init --profile <name>`.
- serde_json 1.0.157 (RUSTSEC-2026-0649, -0650, -0659); serde, serde_derive and pin-project-lite moved
  off yanked releases.

## 0.2.1 — 2026-11-03

- `loftypm_pending`, `loftypm_votes`, `loftypm_digest` and `loftypm_ledger` page by position, so a row
  that a scan adds between pages repeats nothing and skips nothing. Votes and emails of the same day
  now run in a fixed order of their own. A cursor from an earlier version still works, as the count
  of rows it holds. One exception: a vote's deadline can be amended, which moves it within
  `loftypm_pending`, so within one walk it can repeat or be missed until a read from the start.
- cli-common v0.27.0, up from v0.22.0.

## 0.2.0 — 2026-11-03

- `lofty-pm mcp`: four read-only tools for Claude: `loftypm_pending`, `loftypm_votes`,
  `loftypm_digest` and `loftypm_ledger`, over the local store. They run over stdio for
  Claude Code and Claude Desktop, and with `--http` on 127.0.0.1 behind a bearer token for
  Claude on the web and mobile through your own Cloudflare Worker and tunnel. No tool can
  cast a vote, record a decision or change anything, and none returns a voting link.
- `scan` records when it finished, how many emails it could not read and whether `--query`,
  `--max` or the search limit of 100 emails kept it from all the matching mail, in
  `scan.json`, so results can say how fresh they are.
- The store's default location falls back to `%USERPROFILE%` where `$HOME` is not set.
- Releases attach `lofty-pm-<version>.mcpb`, a Claude Desktop extension, and a Windows
  x86_64 tarball. A release still cuts itself when a new version merges.
- `self-update` says to restart a running `lofty-pm mcp --http` and to install the new
  `.mcpb`.
- cli-common v0.22.0, up from v0.15.1. Rust 1.89 or later.
- `SECURITY.md` is new.
