# Changelog

All notable changes to kritya are documented here. The format is based on
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project
adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.8.76-beta] — 2026-12-30

### Changed

- **Dependencies bumped.** ajv 8.20.0 → 8.21.0; docx 9.20.0 → 9.22.0;
  electron 45.8.2 → 45.8.3; minimatch 11.0.22 → 11.0.31; tar 8.2.0 →
  8.2.3; tsx 4.23.16 → 4.23.18; typescript-eslint 8.77.0 → 8.79.0.
  Transitive updates ride along.
- **CI actions bumped.** step-security/harden-runner 2.24.0 → 2.24.1.

## [0.8.75-beta] — 2026-12-24

### Changed

- **Dependencies bumped.** docx 9.15.4 → 9.20.0; electron 45.3.4 → 45.8.2;
  eslint 10.15.0 → 10.17.0; lint-staged 17.6.1 → 17.7.1; mammoth 1.13.0 →
  1.13.1; minimatch 11.0.3 → 11.0.22; openai 7.59.0 → 7.82.1; prettier
  3.10.1 → 3.10.3; tar 7.5.22 → 8.2.0 (now pinned to `^8.0.2` via
  overrides); typescript-eslint 8.73.0 → 8.77.0; undici 8.12.4 → 8.14.1.
  Tooling and transitive updates ride along, including @types/node,
  @types/react, brace-expansion, cross-spawn, glob, globals and image-size.
- **CI actions bumped.** step-security/harden-runner 2.22.4 → 2.24.0;
  actions/setup-node 7.1.0 → 7.2.0; github/codeql-action 4.39.3 → 4.39.7;
  ossf/scorecard-action 2.5.0 → 2.6.0.

### Fixed

- **CI supply-chain job.** It now runs on Node 24, and the package and
  supply-chain jobs allow the release-assets egress endpoint they need.

## [0.8.74-beta] — 2026-11-18

### Changed

- **Dependencies bumped.** electron 45.3.2 → 45.3.4; lint-staged 17.6.0 → 17.6.1; openai 7.57.0 → 7.59.0; step-security/harden-runner 2.22.3 → 2.22.4; typescript-eslint 8.72.2 → 8.73.0.

## [0.8.73-beta] — 2026-11-15

### Changed

- **Dependencies bumped.** docx 9.15.3 → 9.15.4; electron 45.2.3 → 45.3.2; eslint 10.14.0 → 10.15.0; openai 7.54.0 → 7.57.0; prettier 3.9.10 → 3.10.1.

## [0.8.72-beta] — 2026-11-09

### Added

- **Snyk scanning in CI.** A report-only Snyk workflow (`.github/workflows/snyk.yml`) scans dependencies and source code; the README now notes the scanning. Report-only for now — no failing gate yet.

### Changed

- **Branding: `K>_` prompt mark and bear logo.** The input prompt now uses a `K>_` mark swept through the banner's cyan-to-green ramp (`sweepColor`), replacing the plain `❯`. The README carries the Kritya bear logo (`assets/kritya-bear.png`).
- **Dependencies bumped.** `github/codeql-action` group 4.39.1 → 4.39.3 (`init`, `analyze`, `upload-sarif`).

## [0.8.71-beta] — 2026-11-08

### Security

- **Secrets can no longer ride along in approvals or settings.** A command
  containing a secret-shaped value can still be approved — but once only;
  it is never offered as an "always allow". Permission rules loaded from
  settings files are scanned on load, and a rule carrying a literal secret
  is dropped, not applied, with a warning that names only the redacted
  match. And `kritya doctor` now warns when an agent local-settings file
  is tracked by git, where an approved secret would otherwise be committed
  and shared.

### Changed

- **Dependencies bumped.** electron 45.2.1 → 45.2.3; openai 7.47.0 →
  7.53.0; undici 8.12.3 → 8.12.4; docx 9.15.2 → 9.15.3.

## [0.8.70-beta] — 2026-11-04

### Security

- **CI egress is blocked by default in the main workflow.** Every job in
  `ci.yml` now runs its network monitor in block mode with a per-job endpoint
  allowlist built from observed traffic: a job can reach only the endpoints on
  its own list. The publish workflow already ran this way. The manual packaging
  workflow gained the same monitor in audit mode (it is paused, so there is no
  observed traffic to build an allowlist from yet); the scorecard and GitLab
  mirror workflows remain audit-only. The first block-mode runs surfaced
  exactly one missing endpoint — the fetchUrl tests perform DNS validation
  against the IANA example domains — and `example.com` / `example.org` are now
  allowlisted for the test job only.
- **Dependency intake rules are committed in `.npmrc`.** Installs refuse
  package versions published less than 3 days ago (`min-release-age=3`,
  extending the Dependabot cooldown to manual installs), and dependency
  install scripts never run automatically (`ignore-scripts=true`); only the
  three allowlisted packages declare one, and the install-script gate in CI
  still applies. A deliberate per-command exception stays available:
  `npm install <pkg>@<version> --min-release-age=0`.
- **The shared Actions cache is restore-only for CI.** `cache-mode: read` at
  the top of `ci.yml`: jobs may restore cache entries but never save new ones,
  so an entry planted by one run cannot be picked up by a later run.
- **Workflow scanning now runs zizmor's online audits.** The workflow-scan job
  no longer passes `--offline`, so the impostor-commit and other online checks
  run on every workflow change, authenticated with the workflow's own token.

### Changed

- **Dependencies bumped.** docx 9.15.1 → 9.15.2.

## [0.8.68-beta] — 2026-11-02

### Security

- **minimatch is now forced to the patched 11.x by a single root-level override.**
  The 0.8.67-beta fix pinned minimatch per parent, which still left nested 5.1.9
  copies inside the packaging toolchain (`filelist`, and `archiver` via
  `exceljs`). Those pins are replaced by one root-level `"minimatch": "^11.0.1"`
  override: the tree now holds exactly one minimatch copy, 11.0.3, and
  Dependabot reports zero open alerts. minimatch 11 is ESM-only and is now also
  forced into CommonJS packaging tools; the packaging path is not covered by
  unit tests, so an Electron package run should be re-validated before the
  next desktop release build.

### Changed

- **Electron moves to 45.** electron 44.10.1 → 45.2.1 for the desktop build.
- **Dependencies bumped.** pdfjs-dist 6.4.299 → 6.5.438;
  step-security/harden-runner 2.22.2 → 2.22.3.

## [0.8.67-beta] — 2026-11-01

### Security

- **minimatch is pinned to the patched 11.0.1, and glob to 14.0.2.** GHSA-g3hv-75wg-m249
  is a ReDoS in minimatch's brace expansion, fixed in 11.0.1, and it reached kritya
  through five separate parents: `eslint`, `@eslint/config-array`,
  `@typescript-eslint/typescript-estree`, `app-builder-lib` and `test-exclude`. The
  override is written per parent rather than as one root-level `minimatch` entry because
  those five are the ones whose ranges can actually take 11.x — forcing it everywhere
  would break the packages still on the 3.x/5.x/9.x API. Top-level `minimatch` goes
  10.2.6 → 11.0.3 and `glob` 13.0.6 → 14.0.3; `readdir-glob` needed the same treatment
  because `exceljs` reaches it directly.
- **The remaining minimatch findings are dev-only and below the gate, on purpose.**
  `npm audit` still reports 15 moderate findings for the same GHSA: five nested copies
  (3.1.5, 5.1.9 ×2, 9.0.9) inside electron-builder's toolchain — `@electron/asar`,
  `@electron/universal`, `archiver`, `dir-compare`, `filelist`. Those parents pin older
  majors, nothing in the shipped CLI reaches them, and they sit below the `high`
  threshold `check:audit` fails on, so CI stays green rather than an override forcing
  an incompatible major into the desktop build.

### Changed

- **Dependencies bumped.** docx 9.15.0 → 9.15.1; openai 7.45.0 → 7.47.0; electron
  44.9.3 → 44.10.1; eslint 10.13.0 → 10.14.0; @types/node 26.6.5 → 26.6.6;
  globals 17.13.0 → 17.14.0.

## [0.8.66-beta] — 2026-10-27

### Security

- **`@electron/get`'s nested `undici` is pinned to the patched 7.30.1.** The
  supply-chain job went red on four high advisories in `undici@7.30.0` — a
  nested copy under `@electron/get`, reached through the `electron`
  devDependency, not the root `undici@8.12.3` that kritya itself uses. Three
  of the four had no allowlist entry: cross-origin redirect cache poisoning
  (GHSA-4w7w-5xrc-9h26), a TLS certificate-validation bypass in `Agent` that
  drops the caller's `tls` options (GHSA-2m5v-pch6-74hx), and a DoS via TLS
  1.2 certificate-changing renegotiation (GHSA-qrxm-fqhp-jwvm). All three are
  fixed in 7.30.1, so this is an upgrade and not a suppression — an
  `overrides` entry scoped to `@electron/get` moves that copy, which is
  narrower than it looks: a root-level `undici` override would fight the
  direct `^8.11.2` dependency. With the nested copy patched, `npm audit`
  reports nothing at all, so the `GHSA-xjj6-f33q-929c` entry that was
  covering the same package is deleted from `scripts/audit-allowlist.json` —
  a suppression for an advisory that no longer fires has nothing left to
  suppress, and leaving it behind only makes the next entry harder to trust.
- **The patched-Node minimums are now enforced, not just documented.** The
  per-line floors (Node 22 at 22.23.4, 24 at 24.22.1, 26 at 26.12.1) are
  checked by `check:node` and surfaced by `doctor`, and end-of-life lines
  (23, 25) and anything below 22 are rejected outright instead of merely
  warned about. SECURITY.md also documents the Electron side: the desktop
  build's bundled certificate handling and which Electron versions carry
  the fixed intermediates, so the coverage is stated in one place rather
  than implied.

### Changed

- **Dependencies bumped.** docx 9.14.0 → 9.15.0; openai 7.43.0 → 7.45.0;
  typescript-eslint 8.72.0 → 8.72.1.

## [0.8.65-beta] — 2026-10-25

### Security

- **Publish-workflow egress is now blocked, not merely logged.** The
  `harden-runner` step went from `audit` to `block` with an explicit endpoint
  allowlist. The publish job is the only job holding both GitHub
  release-write and the npm OIDC identity, so it is the job where silent
  egress costs the most: a compromised action could previously have shipped
  that identity anywhere it liked, and the run would still have been green.
  The list is the traffic the 0.8.64-beta publish actually made — checkout and
  `gh release create` (github.com, api.github.com), setup-node's Node download
  (release-assets.githubusercontent.com), `npm ci`/`publish` and the registry
  verify (registry.npmjs.org), and provenance signing (fulcio, rekor) — plus
  two things no single run's log shows: tuf-repo-cdn.sigstore.io, where the
  provenance client refreshes its trust root once the cached copy ages out,
  and the region-named runner hosts, which would break the next run in a
  different region if pinned to today's names. A future run that needs an
  endpoint the list is missing fails and names it, so the fix stays one line.
- **undici advisory GHSA-xjj6-f33q-929c allowlisted until 2026-12-31.** There
  is no patched release to upgrade to — 8.12.3 is both the latest published
  version and the flagged one — so the high-severity audit gate would
  otherwise sit permanently red on a finding nobody can act on. The entry
  records the reachability argument rather than the inconvenience: the flaw
  needs a hostile server to return an excessive content-encoding chain and
  close early, kritya fetches only through its host-validated paths with the
  sandbox network closed by default, so the worst case is a terminated local
  process with no data loss or disclosure. The expiry is a hard deadline —
  past it CI fails until someone re-checks for a fix.

### Changed

- **Dependabot now waits three days before proposing a version update.** New
  releases are where supply-chain compromises live, and most are caught and
  pulled within days, so waiting out that window costs little and skips it
  entirely. Applied to both the npm and the actions ecosystems; security
  updates are exempt by Dependabot's design and still arrive immediately.
- **Dependencies bumped.** electron-builder 26.15.3 → 26.18.0;
  `harden-runner` 2.22.1 → 2.22.2; the `codeql-action` group (3 updates).

## [0.8.64-beta] — 2026-10-23

### Security

- **Minimum Node.js is now 22.23.4** (was 22.19.0). The floor was raised for
  CVE-2026-111497: Node's bundled Brotli decoder had an out-of-bounds write
  reachable from any Brotli response kritya decompresses, and `fetch_url`
  pulls arbitrary public URLs through undici, which advertises and decodes
  `br` transparently. Patched releases are 22.23.4, 24.22.1 and 26.12.1; a
  single `>=` floor cannot express the per-line requirement, so 24.0.0-24.22.0
  and 26.0.0-26.12.0 still need their own patch. `npm run check:node` now
  asserts the floor in CI and before publish, and `kritya doctor` compares
  the patch number, not just major.minor. See SECURITY.md.

## [0.8.63-beta] — 2026-10-22

### Security

- **Recon-pattern tripwire.** Tool calls are now also scored as a sequence,
  not only one at a time: credential-file probes, whole-environment dumps,
  listings of home and system directories, and identity/network probes add
  points over a rolling window of the session's recent calls. Past the
  limit the session latches — further recon-like calls are blocked while
  ordinary work (reading and editing project files, builds, tests)
  continues untouched. Scores decay as calls age out of the window, and a
  new session starts clean.

## [0.8.62-beta] — 2026-10-22

### Changed

- **Dependencies bumped.** openai 7.42.0 → 7.43.0.

### Security

- **The write-time secret guard now covers the remaining write paths.** The
  scanner that already blocked real-looking secrets in `write_file` and
  `edit_file` now also scans notebook cell edits, generated documents
  (.docx/.xlsx/.pptx/.pdf) and spreadsheet cell values, and shell commands
  that would write a literal secret to a file (a redirect, `tee`, or
  `dd of=`). Facts auto-extracted into project memory (KRITYA.md) are
  dropped if they look like they contain a secret. A secret only _used_ in
  a command (e.g. an auth header) is not blocked — output redaction still
  applies, and referencing `$ENV_VAR` stays the sanctioned route.

## [0.8.61-beta] — 2026-10-22

### Changed

- **Dependencies bumped.** openai 7.39.0 → 7.42.0, electron 44.9.0 → 44.9.3,
  docx 9.12.0 → 9.13.0. docx no longer pulls `xml` or `xml-js` transitively, so
  both drop out of the lockfile.

## [0.8.60-beta] — 2026-10-19

### Changed

- **The sandbox closes the network by default.** Writes were already confined
  and credentials masked, but a command could still send what it read anywhere
  it liked. `sandboxNetwork` now defaults to `"none"`, so `npm install`,
  `git push` and `docker pull` fail inside a sandboxed command until the network
  is opened. Set `"sandboxNetwork": "open"` in config.json for the old behavior.
- **A blocked command now says so.** When a sandboxed command dies with a
  name-resolution or connection error, the note names the sandbox as the cause
  and points at `/network on`, instead of leaving it looking like a broken
  project.

### Added

- `/network on` opens egress for the rest of the session, `/network off` closes
  it again, and bare `/network` reports the current posture and where it came
  from. The grant is session-wide, not per-host: neither backend can express a
  per-host rule, and saying otherwise would be a promise the sandbox cannot keep.
- `sandboxReadDenyStrict` — also masks `~/.npmrc`, `~/.config/gh/hosts.yml` and
  `~/.git-credentials` from sandboxed commands, on top of the default list.
- Tests that prove the denials rather than assert the arguments: a real TCP
  connect inside a closed sandbox, and a masked credential that cannot be read.

### Security

- Headless and CI runs force the strictest posture — network closed, strict read
  list, sandbox reads not disabled — and neither the config nor `/network` can
  loosen it, because there is nobody at the terminal to answer for it.

## [0.8.58-beta] — 2026-10-19

### Changed

- **Dependencies bumped.** openai 7.38.0 → 7.39.0, undici 8.12.2 → 8.12.3,
  typescript-eslint 8.71.2 → 8.72.0.

### Security

- Bumped `github/codeql-action` (init/analyze/upload-sarif) 4.38.3 → 4.39.0,
  `actions/download-artifact` 4.3.0 → 8.0.2, `actions/setup-node` 7.0.0 →
  7.1.0, and `ossf/scorecard-action` 2.4.4 → 2.5.0 in the workflows.

## [0.8.57-beta] — 2026-10-18

### Added

- **Writes to files that run code later now prompt, and every session ends with
  a list of them.** The sandbox and the danger guard both look at what a command
  does while it runs; neither sees what it leaves behind. The workspace is
  writable by design, so a git hook, a husky hook, a direnv config, a VS Code
  task, `.git/config`, `.pre-commit-config.yaml`, or a `package.json` lifecycle
  script written today executes tomorrow, on your next `git commit` or
  `npm install`, with no sandbox around it. Writing any of those now forces a
  warning prompt that an allow rule cannot silence, and shell redirects into
  them (`printf x > .git/hooks/pre-commit`) are caught by inspecting the
  redirect target. `package.json` only prompts when the write actually adds a
  lifecycle script — it is edited for dependencies constantly, and prompting on
  every bump would train you to click through the one that matters. Headless
  runs and write subagents are not prompted (their permission handler refuses
  anything carrying a warning, which would make every `package.json` edit
  fail), but the file is still recorded, and the session sign-off lists every
  one it touched.
- **`sandboxNetwork: "none"` cuts a sandboxed command off from the network.**
  Until now the sandbox confined writes and credential reads but left the
  network wide open, so a command could still read something it shouldn't and
  send it out. `"none"` is the only setting that makes that impossible rather
  than merely harder: bwrap gets a fresh network namespace (`--unshare-net`),
  sandbox-exec gets `(deny network-outbound)`, and MXC gets deny-by-default
  egress and ingress. Default is `"open"`, because `"none"` also stops
  `npm install`, `git push` and `docker pull` — it is a switch for a review pass
  or for code you don't own, not something to leave on mid-task. Kritya's own
  web search and fetch are unaffected; they run outside the sandbox.

### Fixed

- **A credential directory that is a symlink no longer breaks every sandboxed
  command.** bwrap will not mount a tmpfs over a path it cannot resolve in the
  new root, and a refused mount fails the _whole_ command rather than just that
  one path — so on a host where `~/.aws` is a link into another drive, every
  shell call died with `Can't mount tmpfs` and the read deny turned into
  "nothing runs at all". Masks now target the resolved path, which is where
  `mount(2)` was going to look anyway, and a one-time probe runs the mask
  arguments for real and drops them if the backend refuses them: a deny that
  cannot be applied must not take the tool down with it. When the masks are
  dropped, `kritya doctor`'s canary reports the credential probe as failed
  rather than leaving the gap silent.

### Security

- **The sandbox can no longer read your credentials.** `sandboxExec` confined
  writes but left reads open, so a command that slipped past the danger guard
  could still `cat ~/.ssh/id_rsa` or `~/.aws/credentials` and send it anywhere —
  the credential theft the guard was supposed to be backing up. On Linux and
  macOS the sandbox now denies those reads at the kernel level: bwrap masks a
  denied directory with a read-only tmpfs and a denied file with `/dev/null`,
  and sandbox-exec emits `(deny file-read* …)` rules. Denied: SSH private keys
  under `~/.ssh` (everything except `config`, `known_hosts`, `authorized_keys`
  and `*.pub`), `~/.aws`, `~/.config/gcloud`, `~/.kube`,
  `~/.docker/config.json` and `~/.netrc`. `~/.npmrc`, `~/.config/gh` and
  `~/.git-credentials` stay readable on purpose, because `npm publish`,
  `gh pr create` and HTTPS `git push` all read them. `sandboxReadDeny: false`
  turns the list off and `sandboxReadAllow` exempts individual paths — use the
  latter when one workflow needs one file, since a private key for a `git push`
  over SSH without an agent costs `["~/.ssh"]`, not `false`. Not enforced on
  Windows: MXC's policy is a grant list and the drive root has to be granted for
  the container to start at all, so there is no deny entry to carve one path out
  of.
- **`kritya doctor`'s sandbox canary now probes a read as well as a write.** It
  tries to read one real credential file from inside the sandbox and reports
  whether the deny held, so a backend that is meant to enforce it and doesn't
  shows up as a failed probe instead of as an untested claim. A host with no
  credential file to read reports the probe as informational rather than
  failing.

## [0.8.56-beta] — 2026-10-17

### Changed

- **Dependencies bumped.** eslint 10.12.0 → 10.13.0, docx 9.11.0 → 9.12.0,
  openai 7.34.0 → 7.36.0, electron 44.8.0 → 44.9.0.

## [0.8.55-beta] — 2026-10-16

### Added

- **Nemotron 3.5 Super VL 120B is in the curated model list.** It carries a
  1,048,576-token context window — eight times the 128k of the Nemotron 3 Super
  entry it sits beside — and is registered for `nvidia` without becoming that
  provider's default, which the test asserts so a later reorder cannot quietly
  move it.

### Changed

- **Dependencies bumped.** openai 7.33.0 → 7.34.0, undici 8.12.1 → 8.12.2,
  electron 44.7.2 → 44.8.0.

### GitLab

- **The repository is mirrored to GitLab on every push.** A workflow now pushes
  all branches and tags to `gitlab.com/tech_venkat/kritya` roughly 25 seconds
  after each push, so a full copy exists outside GitHub. GitHub stays canonical:
  the mirror is one-way, and nothing runs on the GitLab side — its pipeline file
  ships inert as `.gitlab-ci.yml.disabled` and is not read until renamed. The
  push is deliberately unforced, so a rewritten `main` fails loudly instead of
  silently rewriting the copy.
- **`check:release` understands GitLab CI.** It read `GITHUB_REF_NAME` only, so
  the guardrail would have refused to run on a GitLab tag pipeline with "No tag
  to check". It now falls back to `CI_COMMIT_TAG`.

## [0.8.54-beta] — 2026-10-14

### Changed

- **Dependencies bumped.** react 19.3.0 → 19.3.1.

## [0.8.53-beta] — 2026-10-13

### Changed

- **Binary files are refused by `read_file` instead of being dumped as garbage.**
  A file with a NUL byte in its first 8 KB is rejected with an error that
  points `.pdf`, `.docx`, `.xlsx` and `.pptx` at `read_document`, which is
  the tool that can actually parse them.
- **Unknown config keys are warned about instead of silently ignored.** A
  typo like `temprature` or a stale key like `maxStep` used to load without a
  word; `loadConfig` now lists the ignored keys so the misconfiguration is
  visible.
- **Grep skips ultra-long lines.** Lines over 10,000 characters are skipped
  during regex matching, keeping a pathological line from stalling the
  event loop.
- **A failed `@`-mention file refresh clears the list instead of showing
  stale files.** The glob failure is logged and the list is emptied, so the
  picker never offers files that no longer match.
- **Dependencies bumped.** docx 9.9.0 → 9.11.0, openai 7.30.1 → 7.32.0,
  electron 44.7.0 → 44.7.1, prettier 3.9.9 → 3.9.10, @types/node
  26.6.4 → 26.6.5, typescript-eslint 8.71.1 → 8.71.2.

## [0.8.52-beta] — 2026-10-13

### Changed

- **Lint now type-checks the async paths it never looked at.** The config used
  `tseslint.configs.recommended`, which never loads the type checker, so
  `no-floating-promises`, `no-misused-promises` and `await-thenable` were all
  off. In a CLI whose core is async end to end — permission prompts, audit
  writes, MCP calls, background processes, subagents — a dropped `await`
  compiled clean and linted clean, then surfaced as an ordering bug at runtime.
  The three rules are on for `src/` and off for `src/test/**`, where firing a
  promise without awaiting it is usually the point: 1400 of the 1410 findings
  were there. The ten in production code are fixed — the MCP reply helper is
  typed `void` at its one definition instead of at its seven call sites, the
  headless entry gained the `.catch` it was missing, and two async callbacks in
  the UI are detached explicitly.
- **Commits are type-checked before they leave the machine.** The `pre-commit`
  hook ran only `lint-staged`, so a type error could be committed and caught
  only in CI. It now runs `tsc --noEmit` as well, with the same compiler the
  build uses (TypeScript 7), for about three seconds per commit.

## [0.8.51-beta] — 2026-10-13

### Changed

- **CI runs the test suite on every live Node line, on every OS.** The matrix
  was 22.x and 24.x with 24.x on Ubuntu alone, so Node 26 — the line that takes
  over Active LTS this month — was executed nowhere, even though `engines`
  claims `>=22.19.0` and `@types/node` compiles against 26. It is now 22.x,
  24.x and 26.x on Ubuntu, Windows and macOS: 36 shard jobs instead of 16. Lint
  and format stay at once per OS rather than once per cell — a Node version
  does not change their result, but Windows line endings still do. `unsharded`,
  `package`, `build.yml` and `publish.yml` deliberately stay on 22.x: the
  release path reproduces one environment rather than widening coverage.

## [0.8.50-beta] — 2026-10-11

### Added

- **`/pr` opens a pull request without leaving the session.** It pushes the
  current branch and opens a GitHub PR, so the "commit, switch to a browser,
  write the body, paste the URL back" loop collapses into one command.
- **`/summarize` condenses the conversation.** It selects the messages worth
  summarizing, prompts for a summary, and hands the result back — for the
  point where a long session's history costs more context than it returns.
- **`/template` manages reusable prompt templates.** A template module with
  its own handler, registration and tests, so a prompt you use often is
  something you invoke rather than retype.

### Changed

- The Groq catalog now lists `openai/gpt-oss-20b`. The previous second entry,
  `llama-3.3-70b-versatile`, is enterprise-only and was unreachable on the
  free tier the provider offers — listing it invited a 404 that read like a
  kritya bug. `openai/gpt-oss-120b` remains the provider default.

### Security

- Bumped `github/codeql-action` (init/analyze/upload-sarif),
  `step-security/harden-runner`, and `actions/upload-artifact` in the
  workflows. Dependency bumps: `openai`, `docx`, `electron`.

## [0.8.49-beta] — 2026-10-10

### Added

- Groq's `openai/gpt-oss-120b` and `llama-3.3-70b-versatile` are now in the
  model picker, each with the 131,072-token context window Groq documents.
  `openai/gpt-oss-120b` is the default for the provider.

### Fixed

- **`-p groq` with no `-m` sent an NVIDIA model id to the Groq API and
  failed.** The fallback model was a single hardcoded NVIDIA id, so switching
  provider without naming a model kept the old provider's default. A curated
  model now carries the provider it belongs to, and the default resolves per
  provider — `-p groq` picks a Groq model, `-p nvidia` picks the NVIDIA one.
  Providers with no curated models keep the previous fallback, since those are
  callers passing an explicit provider/model pair.
- The model picker listed the NVIDIA catalog regardless of the active
  provider, with nothing to say which models belonged to which. It now leads
  with the active provider's models, labels each entry with its provider, and
  falls back to showing the whole registry when the provider has no curated
  models of its own.

## [0.8.48-beta] — 2026-10-10

### Added

- kritya is now enrolled in **Anthropic's OSS Scanner**, which builds the
  project in an isolated VM and audits it with no network access. The build
  image (`.oss-scanner/Dockerfile`) and threat model
  (`.oss-scanner/threat_model.md`) that the scanner uses live in this
  repository, so both can be updated without a pull request to the scanner.
  `SECURITY.md` records the enrolment and how its reports are triaged.

### Changed

- `SECURITY.md` now covers the EU AI Act Article 50 obligations in full
  rather than only paragraph (1). The section opens with a regulatory posture
  statement — kritya is not a high-risk system and is not a provider of a
  general-purpose AI model, so Article 50 is the only substantive obligation
  that applies — and then documents each paragraph: the existing 50(1)
  disclosure, a stated position on 50(2) machine-readable marking of generated
  content, and 50(3) and 50(4) as not triggered. The permission gate, danger
  detector, subagent constraints, and sandbox are now also described as human
  oversight, and a new subsection covers plugins and MCP servers that ingest
  data kritya does not control.
- The threat model gained the detail the scanner needs to rate findings: the
  sandbox is named as the backstop for the command-inspection gap (so
  "the danger detector can be evaded" reads as the documented limitation it
  is), output redaction is described as display-only, and a mapping to the
  OWASP Top 10 states which categories are covered, partial, and not
  applicable.

## [0.8.47-beta] — 2026-10-09

### Added

- A registry of every project a workspace has run, so **parking a project keeps
  its phase**. `.kritya/project.json` only ever held the active project, so
  starting a second one silently overwrote the first's place in the flow.
  `/project list` now shows them all, and `/project resume <name>` picks one up
  exactly where it stopped — phase, loop-back budget and pending revisit
  included. `/project clear` parks rather than forgets, and starting a new
  project names the way back to the one it displaced.
- Each phase records a one-line scorecard, so `/project` shows what every phase
  concluded ("6 ACs, 2 MUST") instead of a generic description of what the phase
  does — a gate can be judged without opening the artifact.
- Launch names the active project's phase, and a phase that ends at a gate
  prefills `/flow` into the input line: Enter continues, Esc (or any edit)
  discards it.

### Fixed

- The last phase of a chain went unannounced: no "done" line, and no prefilled
  `/flow` after something like `/flow-brainstorm --fast`. A phase's own turn
  teardown runs while the chain flag is still set, so it cannot tell "middle of
  a chain" from "chain just ended at a gate" and stayed quiet for both; the
  command that ran the chain now announces its end, and a chain that stopped
  early keeps its silence because it has already named the phases that never ran.
- `--until <phase>` naming a phase at or behind the one the run starts from was
  silently ignored — `shouldStopAfter` matches on equality, so an unsatisfiable
  stop never fired and "stop at brainstorm" became "run the whole stretch". It
  is now refused, and nothing runs.
- A recorded revisit was consumed by any phase move, so a single-phase command
  like `/flow-plan` cleared a note pointing at `spec` without ever surfacing it.
  Only acting on the revisit clears it now.
- Headless mode refused any prompt beginning with `/`, which also caught
  plain-language input that starts with a path (`/home/me notes.txt summarize`).
  The check now matches a command-shaped token only.
- A phase's recorded scorecard was read back at whatever length the model wrote,
  so a verbose one — or one containing a newline — would break the fixed-width
  `/project` layout. It is now collapsed to a single line and cut to 120
  characters.

## [0.8.46-beta] — 2026-10-08

### Added

- The workflow has a **ship** phase, so `brainstorm → spec → plan → build →
review → fix → ship` ends by running the project's real test suite and writing
  a handover summary, instead of stopping once the fixes are in.
- `/flow` continues from wherever the project stands, and `/flow-back <phase>`
  rewinds to a phase and re-runs everything after it — for a review finding that
  turns out to be a problem with the requirement rather than the code. The `fix`
  phase records where such a finding belongs, and the loop-back is bounded at
  two passes, so a disagreement the model cannot resolve cannot become an
  unbounded spend.
- Workflow flags: `--auto` (run the remaining phases without stopping), `--until
<phase>` (stop at a named phase), and `--fast` (merge brainstorm and spec into
  one stretch), alongside the existing `--force`.

### Changed

- **Where the workflow stops is now a policy, not a property of the phase
  list.** It hands back for approval after brainstorm, spec and plan — the
  phases where changing course is still cheap — and runs build, review, fix and
  ship as one stretch. Stopping to ask "shall I now review what I just built?"
  adds a round trip without adding a decision, because by then the work is
  already done. `/flow-build` therefore runs four phases, and a command running
  several phases no longer announces the next one it is about to run itself.
- The status line and `/project` show progress as `phase N/7`, and `/project`
  ticks the artifacts that actually exist.

### Fixed

- A workflow phase that hit the step limit was treated as finished, so the chain
  ran on and built the next phase on a half-written artifact. The agent already
  flagged this for subagents; phases now act on it too, and anything short of a
  completed phase stops the chain. A chain that stopped early also went quiet —
  the blocker message explained one phase and said nothing about the phases that
  never ran. It now names them.
- `/flow-review` had no real prerequisite: `build` produces code rather than a
  document, so the usual "did the previous phase leave its artifact behind"
  check passed trivially, and a review could run against a project that was
  never built. It now falls back to the recorded phase.
- `/flow-back` passed its own argument on to the first phase, injecting the
  phase name into the prompt as if it were user input. It also ran through to
  ship; it now returns you to the phase the project had reached.
- `/flow` walked past a revisit recorded by the `fix` phase, running the rest of
  the workflow on top of a requirement already known to be wrong. It now
  surfaces it before continuing.
- A project rename reset the loop-back budget, which defeated the bound that
  keeps a disagreement from spending indefinitely. Renames now carry the count.
- Headless mode never dispatched slash commands — `--prompt` sent the text
  straight to the model, so `/flow-brainstorm ...` made the model improvise the
  workflow from the system prompt, with no gate stops, no per-phase modes and no
  artifact bookkeeping. It looked like it worked. A leading `/` now fails fast.

## [0.8.45-beta] — 2026-10-08

### Changed

- The command palette now keeps recent-command ordering while a filter is
  active, not only when the list is unfiltered. Typing narrows the rows without
  re-sorting them, so the command you reach for stays near the top the whole
  time you are typing — matching how VS Code's quick open behaves.
- The sandbox canary's escape probe is worded backend-neutrally ("did not reach
  the host") instead of "was blocked". bwrap, `sandbox-exec` and MXC each phrase
  a denial differently, and the check reports the same fact on all three.

### Added

- CI scans for leaked secrets with gitleaks over the **full git history** on
  every push and PR — a key committed months ago is still a leak after
  rotation. The binary is pinned and SHA-256 verified rather than run through
  the gitleaks action, and `.gitleaks.toml` allowlists only the exact fake
  secrets the redaction tests use, so it cannot mask a real one.
- CI audits the workflow YAML itself with zizmor (template injection,
  credential persistence, cache poisoning), which CodeQL on the TypeScript
  source and Scorecard on repo hygiene do not cover. Baseline findings fixed:
  the artifact-uploading build job now sets `persist-credentials: false`, and
  publish disables npm caching (`package-manager-cache: false`) so a poisoned
  cache cannot reach the registry.

## [0.8.44-beta] — 2026-10-08

### Added

- `kritya doctor` now runs a live sandbox canary. Availability only proves the
  wrapper can be _built_; the canary actually tries to escape — it writes a
  marker outside the workspace from inside the container and checks whether the
  write was blocked, then writes one inside to prove the sandbox is confining
  rather than simply refusing everything. A canary that cannot run (no backend)
  is reported as skipped, never as passed, and a container that fails to start
  is reported as a failure rather than a vague "nothing happened".
- The command palette floats recently _used_ slash commands to the top, the way
  VS Code's recent list does. Usage is recorded when a command actually runs,
  not when the palette inserts it — insertion only fills the input line, so
  ranking on it would promote typed-and-abandoned commands. Ordering is
  disabled while a fuzzy filter is active, and the store lives at
  `~/.kritya/recent-commands.json`.
- Ctrl+R opens reverse history search: the whole in-memory prompt history,
  filtered fuzzy by fragment, most recent first. ↑/↓ still walks history one
  entry at a time; Ctrl+R is for the entry forty back.
- Ctrl+B copies the agent's most recent code block to the clipboard, scanning
  the transcript backwards for the last _complete_ fenced block (a still-open
  fence is skipped, so a mid-stream snippet is never copied half-written).

### Fixed

- `kritya --version` is now pinned by a smoke test asserting it prints exactly
  the version on stdout and exits cleanly. This locks in the earlier fix for
  the Windows libuv assertion (`!(handle->flags & UV_HANDLE_CLOSING)`): the
  version was printed and the exit deferred, so the interactive path below it
  ran anyway and was killed mid-frame when the update notice resolved.

## [0.8.43-beta] — 2026-10-07

### Fixed

- The sandbox backend is now discovered on hosts that configure MXC through
  `~/.kritya/.env` and nowhere else. The resolver reads `KRITYA_MXC_EXEC` and
  `MXC_BIN_DIR` from the environment, but the tool executor reaches it without
  loading that file — so a backend configured there was honoured only when some
  other entry point happened to load it first, and the memoized result could not
  self-correct for the rest of the session. On Windows a miss only refuses (the
  default `strict` fails closed); under `auto` elsewhere it silently degraded to
  an unconfined run. The file is now loaded once, before the backend is resolved.

## [0.8.42-beta] — 2026-10-07

### Fixed

- `kritya doctor` no longer reports a false "no API key" — and no longer exits 1
  on a healthy install — when the key lives only in `~/.kritya/.env`. The check
  reached keys solely through the provider resolver, which reads the process
  environment and the literal config value, so the one file every other code
  path loads was invisible to it. Since `doctor` is what CI wires up, a
  correctly configured machine went red for no reason.

## [0.8.41-beta] — 2026-10-07

### Added

- Sandboxed execution on Windows, backed by MXC (Microsoft Execution
  Containers). `wxc-exec.exe` runs each command inside a ProcessContainer,
  giving Windows the same "reads stay open, writes are confined to the
  workspace" posture Linux and macOS get from bubblewrap and `sandbox-exec`.
  MXC is an optional install, discovered through `KRITYA_MXC_EXEC`, then
  `MXC_BIN_DIR`, then `PATH`, then an `@microsoft/mxc-sdk` install; without it
  Windows behaves exactly as it did before. Commands are handed to `cmd.exe` so
  pipes, `&&` and redirects keep working, and the `PATH` tool directories are
  granted read-only so `cmd.exe` can still resolve a bare `git`, `npm` or
  `node` inside the container.

### Fixed

- `kritya --version` no longer crashes on Windows. The update notice deferred
  `process.exit(0)` into a promise callback, which let the interactive path
  keep running underneath it and then killed the process mid-frame — tripping
  a libuv assertion (`!(handle->flags & UV_HANDLE_CLOSING)`) just after the
  version was printed.

## [0.8.40-beta] — 2026-10-07

### Added

- `Ctrl+P` opens a command palette that fuzzy-finds commands and checkpoints
  from a single list. Matching is subsequence-based and case-insensitive, so
  `rwd` reaches `/rewind` and `exmd` reaches `/export` — order matters, but
  contiguity does not, which is what makes it feel different from the `/`
  prefix completion. Type to filter, `↑`/`↓` to navigate, `Esc` closes, and
  `Ctrl+P` again toggles it shut.
- Picking a command inserts it into the input line rather than running it, so a
  fuzzy finder can never execute something destructive on Enter; picking a
  checkpoint rewinds to it immediately, because the name is already complete
  and unambiguous. The palette is offered at the idle prompt only — opening it
  mid-turn would race the agent — and it leaves `Ctrl+K`'s kill-switch chord
  unshared.

## [0.8.39-beta] — 2026-10-07

### Added

- `/rename` overrides the auto-derived session name: `/rename <name>` sets it
  (slugified with the same rules as auto-naming) and prints the
  `kritya -r <name>` resume hint; bare `/rename` shows the current name.
  Junk input gets a clear error instead of silently keeping the old name.
- `/export` dumps the transcript to markdown: `/export` writes
  `kritya-<session>-<yyyymmdd-hhmm>.md` in the workspace, `/export <path>`
  picks the destination (`.md` is added to bare names). User and assistant
  turns render as sections, each tool result sits under the call that produced
  it, the system prompt is left out, and paths outside the workspace are
  rejected.

## [0.8.38-beta] — 2026-10-06

### Fixed

- A second copy of `sprintf-js` (`1.0.3`) is gone from the dependency tree. It arrived through `mammoth` →
  `argparse ~1.0.3`, and `argparse` only needs it for `mammoth`'s command-line tool, which kritya never
  runs. `argparse` 2.x dropped the `sprintf-js` dependency outright, so an `overrides` entry pins
  `argparse` to `^2.0.1` and the affected package is deleted from the tree rather than allowlisted.
  `mammoth`'s library API — all kritya uses, via `extractRawText` — is unaffected; the CLI still parses
  its arguments under 2.x through the deprecated aliases.
- The remaining `sprintf-js` (`1.1.3`, via `electron-builder` → `@electron/get` → `global-agent` →
  `roarr`) stays: no patched release exists upstream (1.1.3 is both the newest version and the last
  affected), and it is not reachable from kritya's code.

## [0.8.36-beta] — 2026-10-06

### Fixed

- Two high-severity dependency advisories are patched rather than allowlisted.
  `image-size` is forced to `^2.0.4` by an `overrides` entry, clearing the
  infinite-loop DoS in its ICNS parser (GHSA-w3rx-r6r6-pgpr) and the JXL/HEIF
  equivalent (GHSA-5p2g-fcmc-qvqq). The override is safe because `pptxgenjs`
  declares `image-size` but never loads it — the dependency is absent from all
  three of its shipped bundles, so no kritya code path can reach the parsers.
- `http-cache-semantics` moves to 4.3.0, clearing a cross-user cache disclosure
  (GHSA-ch52-4w7c-c8xp) in the build-time-only `electron-builder` chain.
- `scripts/audit-allowlist.json` is now empty: all three advisories it carried
  are resolved rather than tolerated, so the `npm audit` gate runs with no
  suppressions and no expiring entries. `SECURITY.md` records the change. The
  remaining moderate `sprintf-js` advisory is unfixable upstream — 1.1.3 is
  both the newest release and the last affected — and unreachable here, since
  kritya uses `mammoth`'s library API and never its CLI.

## [0.8.34-beta] — 2026-10-06

### Added

- Sessions name themselves after the first thing you ask. "Fix the login bug"
  becomes `fix-login-bug`, so a session can be resumed by something you
  remember rather than by a hash: `kritya -r fix-login-bug`. The name is
  lowercased, punctuation collapses to single hyphens, and it is capped at 40
  characters. It is written once, from the first real user message — later
  messages never rename it, so the name stays stable and the resume list does
  not shift under you. Sessions that never earned a name (empty, or only
  agent-written notes) keep the 5-character code as a fallback.
- The name is stored in a `.name` sidecar next to the transcript, not by
  renaming the file: the transcript filename is the session's stable id for
  audit and telemetry, and the task checklist keys off it too.

### Changed

- The exit notice, the crash report, and the `--resume` picker all show the
  auto-derived name now, falling back to the short code. Every surface that
  names a session goes through one helper, so they cannot disagree.
- The `--resume` picker searches the name as well as the title and content, and
  `kritya -r <name>` accepts the name or any unambiguous prefix of it.

## [0.8.33-beta] — 2026-10-06

### Added

- Sessions can be resumed by name: `kritya -r <code>` opens one specific past
  session directly, where `-r` previously only opened a picker. The code is a
  short five-character handle derived from the transcript (e.g. `a3f9k2`), and
  any unambiguous prefix of it works, so it is short enough to actually retype.
  Resuming copies the history into a new session file — the original stays on
  disk as an archived branch — so a session's code changes when you resume it.
- Quitting now says where the conversation went and how to get back to it:

  ```
  Session saved · 24 messages
    resume  kritya -r a3f9k2
    list    kritya -r
  ```

  It prints on every way out — `/exit`, `/quit`, Ctrl+C, and a real signal — and
  stays silent for a session that wrote nothing. Under `--privacy` it says the
  session was not saved, rather than pointing at a file that does not exist.

### Changed

- The `--resume` picker shows each session's short code, so a code can be read
  off the list rather than only off the exit notice.

## [0.8.32-beta] — 2026-10-06

### Fixed

- `/clear` now clears the visible transcript as well as the agent's
  conversation history. Previously it reset the model context but left the
  old messages on screen, so it never felt like a fresh start.

### Changed

- Dependency upgrades: docx 9.8.1, jszip 3.10.2, mammoth 1.13.0,
  pdfjs-dist 6.4.299, react 19.3.0, string-width 8.3.0,
  @types/node 26.6.4, @types/react 19.3.0, electron 44.5.1,
  eslint 10.12.0, globals 17.13.0, lint-staged 17.6.0, prettier 3.9.9,
  tsx 4.23.15.

## [0.8.31-beta] — 2026-10-06

### Changed

- The launch banner renders in full on every launch. It used to fall back to
  a dim one-line subtitle on any launch after the first in a given folder,
  which read as a broken banner rather than as a deliberately compact header.
  The compact variant and the `firstLaunch` flag that selected it are gone;
  the first-run "Try asking:" hints are still shown only once per workspace.
- The tagline under the banner now walks the glyphs' own cyan-to-green
  gradient, left to right, instead of rendering in the terminal's default
  foreground — which matched nothing else in the banner, since the glyphs are
  the only place in the UI with a colour ramp.

## [0.8.30-beta] — 2026-10-05

### Added

- Subagents report progress while they work. `spawn_agent` and
  `spawn_write_agent` now show a one-line "step 4/15 · grep src/auth"
  status as each subagent runs, and each result is reported as soon as it
  finishes instead of only once the slowest sibling in the batch does.
- Subagent behaviour is configurable via `subagentConcurrency`,
  `subagentTimeoutSeconds`, `subagentMaxSteps`, and
  `subagentWriteMaxSteps` — how many run at once, how long each may take,
  and how many model round-trips read-only and write subagents get. The
  previous hardcoded values (3 at a time, 10 minutes, 15 and 30 steps)
  are the defaults.
- A subagent that hits its step limit now says so, and is advised to
  re-dispatch a narrower task or raise `subagentMaxSteps`, instead of
  returning findings that look complete but are not.

### Fixed

- A subagent's assistant text is accumulated rather than replaced. The
  loop emits one message per step, so only the last one used to survive:
  a subagent that reported findings and then kept working silently lost
  them.
- A write subagent that died mid-run was reported as an ordinary success
  whose summary merely began "(subagent stopped: …)", and its partial
  edits were still committed. It now returns an error, which the tool
  renders as one.
- A subagent that hit its 10-minute cap was indistinguishable from one
  the user cancelled — both produced the same bare abort message. The two
  are now reported separately, and a timeout no longer reads as a
  cancellation.
- A single failing subagent's reason was dropped when only one task was
  dispatched: that path returned the summary with no header, so the error
  had nowhere to appear.

### Changed

- The subagent runner moved out of the CLI entry point into
  `src/agent/subagents.ts`. It is now reachable from the test suite, and
  ready to be wired into the headless and Electron entry points, which
  previously had no subagents at all.
- CI now runs the test suite unsharded as well as sharded, so a test that
  only fails under the heavier single-machine load fails on the commit
  rather than only at release time. That gap is what made 0.8.29-beta's
  publish run fail while CI was green on the same commit.
- The `headless.e2e` test that asserts a background process is torn down
  no longer races the teardown it checks: it polls for the process to
  exit instead of testing once, which was inherently a coin flip because
  a SIGKILLed process is not reaped until after kritya has exited.

## [0.8.29-beta] — 2026-10-05

### Changed

- The tagline shown under the launch banner is now "Superintelligence at
  your command line"; the package description and README were updated to
  match.
- Upgraded `openai` 7.27.0 → 7.28.0 and `typescript-eslint` 8.71.0 →
  8.71.1. Routine dependency maintenance.
- The release workflow can no longer lose a GitHub release to a slow
  registry. The check that a freshly published version is readable back
  from npm now runs with `continue-on-error`, so the release is created
  first and a timeout is reported as a warning at the end of the job
  instead of failing the run before the release step — which is what
  happened to 0.8.28-beta, whose package was published but never got a
  GitHub release.

## [0.8.28-beta] — 2026-10-04

### Added

- Added `kritya doctor [dir] [--json] [--offline]`, a diagnostic command
  that prints a single report covering the Node runtime, the update
  check, the loaded config, provider reachability, the workspace,
  sandbox/safety settings, and the discovered extensions. `--json`
  emits the same data as machine-readable JSON for bug reports, and
  `--offline` skips every network probe. It exits non-zero when a
  section reports a problem, so it can be used as a pre-flight check.
- Added a newer-version notice: `kritya --version` now checks the
  registry at most once every 24 hours (cached in
  `~/.kritya/update-check.json`, 2-second timeout) and prints a
  one-line "a newer version is available" hint to stderr when one
  exists. It is TTY-only, so scripts and pipes still see a single
  clean version line, and it can be disabled entirely with
  `KRITYA_NO_UPDATE_CHECK=1`.

### Changed

- Every release now verifies that the version it just published is
  actually readable back from the registry, polling
  `registry.npmjs.org/<name>/<version>` for up to 60 seconds. A
  successful `npm publish` only means the upload was accepted, so a
  propagation delay previously looked identical to a release that
  never reached npm.
- The packaged tarball is now verified on Windows, macOS, and Linux in
  CI rather than on Linux alone, and the checks assert the contents of
  the published artifact (required files, bin targets, a minimum
  unpacked size) plus a real install-and-run smoke test.
- `prepublishOnly` now runs the packaging gates, so a hand-run
  `npm publish` is gated the same way the workflow is.

### Fixed

- npm could not be launched from a Node script on Windows, where it is
  an `npm.cmd` shim that Node refuses to spawn directly. Scripts now
  go through `process.execPath` and `npm_execpath` instead, which also
  survives paths containing spaces.

## [0.8.27-beta] — 2026-10-04

### Added

- Added GLM 5.3, GLM 5.3 Flash, and DeepSeek V4.1 Flash to the curated
  model list; all three carry a 1M-token context window.
- Added an in-tree `TextInput` component, replacing the
  `ink-text-input` dependency so the input line handles multi-line and
  wrapped content correctly.
- Added a UI-aware stderr sink: warnings raised by the agent loop, MCP
  client, plugin loader, and config layer now render through the UI
  instead of writing to `process.stderr` directly, so they land above
  the frame instead of garbling it. CLI subcommands, headless runs, and
  anything outside the UI's lifetime still go straight to stderr.
- Added `Ctrl+E` to open the file the agent touched most recently in
  `$VISUAL`/`$EDITOR` (falling back to `vi`), handing the terminal over
  to the editor and repainting when it exits. Available from the idle
  prompt only, so the editor can't race the agent over the same file;
  edits made there are picked up by the undo stack's existing watcher
  like any other outside change.

### Changed

- Upgraded Ink 7 → 8. The UI now uses Ink's native `overflow` and
  clipping support instead of a hand-rolled resize workaround, and the
  spinner rides Ink's shared animation timer rather than running an
  interval of its own.
- Enabled Ink 8's incremental rendering, so a streaming response
  repaints only the lines that changed instead of the whole frame —
  less flicker and less CPU while streaming.
- Streaming output is now clipped and scrolled through a new
  `StreamViewport` component.
- **Node.js >= 22.19.0 is now required** (previously `>=22`), because
  of the undici 8 upgrade below.
- Upgraded `undici` 7 → 8, adapting the pinned-dispatcher plumbing to
  the new dispatcher contract.
- Split the build across two TypeScript packages: `@typescript/native`
  is the real TypeScript 7 compiler, while the package named
  `typescript` stays on `@typescript/typescript6` because
  `typescript-eslint` still needs the older compiler API. A new
  `npm run check:typescript-setup` guard, run in CI, fails if the two
  aliases are ever mixed up.
- Sharded the test suite four ways, with per-shard coverage merged into
  a single threshold-checked report.
- Bumped `prettier` 3.3.0 → 3.9.0 and the `brace-expansion`/`fast-uri`
  overrides. Routine dependency maintenance.

### Removed

- Dropped `fast-glob` in favour of `tinyglobby`, and `ink-text-input`
  in favour of the in-tree `TextInput`.

### Fixed

- API keys are now trimmed before use, so a key saved or pasted with a
  trailing newline — common when copying one into a `.env` file — no
  longer fails authentication.

### Security

- The SSRF-pinned DNS dispatcher behind `fetch_url` and the MCP OAuth
  flow is now wrapped for undici 8's dispatcher contract, keeping
  private/internal-address blocking intact across the upgrade.

## [0.8.26-beta] — 2026-09-06

### Added

- Added a sandbox-gated `auto` mode (Shift+Tab, after dry-run) that
  auto-approves every tool call, including destructive shell commands that
  would otherwise always prompt. Only reachable when the sandbox is active
  (Linux/macOS with `bwrap`/`sandbox-exec` installed — never on Windows),
  and requires an explicit one-time confirmation. Deny rules and the kill
  switch still apply unconditionally.

## [0.8.25-beta] — 2026-09-06

### Added

- Added an interactive first-run prompt to save an API key to `~/.kritya/.env`
  when none is found for the active provider, instead of only printing setup
  instructions.
- Added `/status`, showing context/budget/token/task detail that's been moved
  off the always-visible status line.

### Changed

- The full ASCII banner now shows only on a workspace's first launch;
  subsequent launches use a compact one-line header.
- The `/` command menu now groups commands by category (Workflow, Session,
  Safety & limits, Info, plus Custom/MCP) instead of one flat list.
- Simplified the always-visible status line, moving detailed context/budget/
  token/task info to the new `/status` command; the status line's `budget N%`
  now only appears once usage crosses 80% or the budget is hit, rather than
  from the first token spent.
- Cleaned up provider/model display names to avoid a doubled prefix for
  providers whose model IDs already include their own namespace (e.g. NVIDIA).

## [0.8.24-beta] — 2026-09-05

### Added

- Added privacy mode via `--privacy`, `KRITYA_PRIVACY=1`, or
  `privacyMode: true`, disabling transcript, audit, and telemetry persistence.
- Added warnings when session, audit-log, or telemetry data cannot be saved.

### Changed

- Improved status visibility for the workspace, provider, model, token usage,
  sandbox, permission mode, persistence warnings, and privacy mode.
- Expanded permission prompts with the working directory, exact command,
  affected paths, sandbox state, and destructive-risk context.
- Added clearer progress states for retries, cancellation, compaction, MCP,
  LSP, document processing, provider fallback, and model changes.

## [0.8.23-beta] — 2026-09-05

### Security

- Redacted secrets in shell command summaries written to the audit
  log/telemetry, matching the existing background-start redaction, so a
  credential embedded in a command (e.g. a `curl` `Authorization` header)
  no longer persists in plain text. Also capped session file reads,
  tool-call arguments, tool output, and persisted message bodies, which
  were previously read into memory with no upper bound.
- Added a SIGINT handler alongside SIGTERM/SIGHUP so a signal delivered
  directly to the process (rather than via Ink's raw-mode Ctrl+C
  interception) can no longer orphan background shells and MCP servers.
- Failed session, audit-log, and telemetry writes now surface a one-line
  warning to stderr via `warnUser()` (deduped per context) instead of
  being silently swallowed by the debug-only logger, so a full disk,
  permissions error, or broken audit chain is no longer unnoticed.
- `config.json` and a workspace's `.mcp.json` are now validated against
  file size, JSON nesting depth, MCP server count, and individual
  command/arg/env/header size limits before parsing; oversized config is
  refused and oversized individual MCP server fields are dropped with a
  warning rather than silently accepted or left to balloon memory.
- Secret redaction now also covers a tool's own result summary, hook
  stdout/stderr, and MCP connection failure messages, closing gaps where
  attacker- or environment-controlled text (e.g. a `fetch_url` query
  string) could flow into the audit log or telemetry unscanned.
- Extended DNS-pinned SSRF protection, previously only applied to
  `fetch_url`, to every outbound request path: MCP's HTTP/SSE transports,
  the era-detection probe, all OAuth endpoint fetches, and the OTLP
  exporter (which previously had no SSRF check at all), closing a
  DNS-rebinding window between a one-time URL check and the actual
  connection.
- Bounded resource use when parsing documents and notebooks: `.docx` and
  `.pptx` (zip containers like `.xlsx`) now share the same
  declared-uncompressed-size check that closed the `.xlsx`
  decompression-bomb exposure (CVE-2026-78206); PDF text extraction now
  caps page count and accumulated text instead of running unbounded; and
  `read_document`/`read_notebook` now cap raw file size (200MB documents,
  50MB notebooks) before format-specific parsing begins.
- Closed two evasions in destructive-command detection: `$IFS`/`${IFS}`
  used in place of a literal space (e.g. `rm${IFS}-rf${IFS}/`), and
  PowerShell's `-EncodedCommand` base64 obfuscation, which had no
  coverage even though the POSIX `base64 -d` equivalent was already
  caught. Also extended the interpreter `-c`/`-e` check to
  bash/sh/zsh/dash/ksh's `-c` flag.

## [0.8.22-beta] — 2026-09-04

### Security

- Closed a DNS-rebinding TOCTOU gap in `fetch_url`: the validated
  hostname's DNS answer and the address `fetch()` actually connected to
  could differ on attacker-controlled or short-TTL DNS, letting a
  public-looking URL rebind to a private/internal address after passing
  the check. DNS resolution is now pinned to a single lookup for every
  redirect hop.
- Routed the OAuth flow's protected-resource metadata, auth-server
  metadata, dynamic client registration, token exchange, and token
  revocation requests through the same SSRF-safe URL check already
  applied to MCP server URLs, so a malicious or compromised MCP server
  can no longer redirect a bearer token to an internal address via its
  OAuth metadata.
- Hardened `SessionStore.isSessionFile` to resolve symlinks before
  checking containment, closing a gap where a symlink inside the
  session directory could point at an arbitrary file elsewhere and pass
  the check.
- `config.json` (which holds API keys) is now written atomically via
  `writeFileAtomicSync`, so a crash or power loss mid-write can no
  longer leave a half-written, unparseable config file behind; the
  0o600 permission is now applied on every save.
- Custom provider base URLs are now validated for SSRF safety.
- Hardened the background process registry: commands and output are
  redacted before being stored in memory, completed processes expire
  after five minutes, and the number of retained completed entries is
  capped.

### Fixed

- Fixed `fetch_url`'s DNS-pinned fetch to import `fetch` from
  `globalThis` instead of directly from `undici`, so `fetch` mocks in
  tests are honored again.
- The new `saveConfig` atomic-write test asserted an exact `0o600` file
  mode without the Windows guard used elsewhere in the suite, failing
  CI on `windows-latest` where NTFS doesn't honor Unix permission bits.
  Skip the mode assertion there, matching `atomicWrite.test.ts`.

## [0.8.21-beta] — 2026-09-04

### Added

- The TUI status line now always shows `sandbox:active` (green) or
  `sandbox:inactive` (red), reflecting whether shell commands are
  actually being confined by a sandbox backend (`bwrap` on Linux,
  `sandbox-exec` on macOS) rather than running unsandboxed.

### Fixed

- CI's `supply-chain` job now retries `npm audit` up to 3 times (each
  attempt capped at 90s) on registry-side failures — an npm registry
  endpoint that occasionally hangs or errors was failing the job with
  no findings to act on. Non-retryable failures (unparseable output)
  still fail immediately.
- The Socket security scan step now runs even when an earlier step in
  the same job (e.g. a flaky `npm audit`) fails, so a registry hiccup
  no longer also withholds Socket's independent findings for that push.

### Changed

- Bumped `electron` 44.1.1 → 44.2.0 and `openai` 7.9.0 → 7.10.0.
  Routine dependency maintenance.

## [0.8.20-beta] — 2026-09-02

### Security

- Overrode the transitive `fast-uri` dependency (`electron-builder` →
  `ajv` → `fast-uri`) to `^3.1.7`, patching four high-severity advisories
  (host confusion via IDN/percent-encoding, SSRF via IPv6/hostname
  normalization) in the vulnerable 3.0.0–3.1.5 range.

### Changed

- Bumped `openai` 7.8.0 → 7.9.0. Routine dependency maintenance.

## [0.8.19-beta] — 2026-09-01

### Changed

- Bumped `@types/node` 26.4.0 → 26.4.1, `electron` 44.1.0 → 44.1.1, and
  `globals` 17.11.0 → 17.12.0. Routine dependency maintenance.

### Docs

- Noted in `SECURITY.md` that Socket's org-level dependency reachability
  analysis is enabled, so future transitive-dependency CVEs get
  auto-triaged instead of requiring a hand-written reachability argument.

## [0.8.18-beta] — 2026-09-01

### Fixed

- A leaked child process could hang CI's Windows test job for the full
  15-minute job timeout: several new MCP tests only closed their
  connection on the happy path, so a failed assertion left the spawned
  process (and its open stdin pipe) running with nothing to clean it up.
  Every such test now closes its connection in a `finally` block.
- `node --test` now runs with a 5-minute per-file timeout, so a future
  hang like the above fails fast with a named test instead of silently
  consuming the whole CI job.
- A test asserting an MRTR `roots/list` answer used a hardcoded POSIX
  path (`/tmp/...`), which resolves to the wrong `file://` URI on
  Windows. Builds the path with `os.tmpdir()` and the expected URI with
  `pathToFileURL()` instead of a literal string.

### Changed

- Bumped `electron` 44.0.0 → 44.1.0, `tsx` 4.23.12 → 4.23.13, and
  `typescript-eslint` 8.68.0 → 8.69.0. Routine dependency maintenance;
  TypeScript itself stays at 6.0.3 pending its own major-version pass.

## [0.8.17-beta] — 2026-09-01

### Added

- Modern-era MCP servers can now ask kritya for help mid-call (MRTR):
  `sampling/createMessage`, `elicitation/create`, and `roots/list` are
  answered the same way legacy servers' requests already are, retrying the
  original call with the server's answer attached until it completes. A
  declined or unsupported request is sent back as a proper answer rather
  than aborting the call.
- `x-mcp-header`: a modern HTTP server can annotate a tool parameter so its
  value is also mirrored into an `Mcp-Param-*` request header. Invalid
  annotations exclude just that tool, not the whole server.
- Every MCP tool, from every server (legacy or modern, stdio or HTTP), is
  now checked for schema safety before being exposed to the agent: an
  unsupported JSON Schema dialect, a `$ref` that would require a network
  fetch, or a pathologically deep/large schema all get the tool excluded
  (with a logged reason) instead of silently accepted.

## [0.8.16-beta] — 2026-09-01

### Changed

- Bumped `electron` (devDependency, desktop-wrapper build only — not part
  of the published package) 43.4.1 → 44.0.0, and `github/codeql-action`'s
  `init`/`analyze`/`upload-sarif` 4.37.7 → 4.37.9 in CI. Routine dependency
  maintenance.

## [0.8.15-beta] — 2026-08-31

### Added

- MCP connections now support the 2026-07-28 protocol revision's
  per-request wire format (no `initialize` handshake, no session) alongside
  the existing handshake-based protocol. kritya probes each configured
  server (stdio and Streamable HTTP) on connect and speaks whichever era it
  uses — nothing to configure, and servers still on the older protocol
  connect exactly as before. Sampling, elicitation, and roots on a
  modern-era server aren't supported yet (a tool call that needs one
  reports a clear "not yet supported" error rather than hanging).

### Fixed

- `background process runs, reports output, and can be killed` (shell
  tests) polls for process exit instead of a fixed 500ms sleep — the fixed
  sleep was flaky on Windows CI, where exit-event delivery can take longer
  under load.

## [0.8.14-beta] — 2026-08-29

### Changed

- CI's `supply-chain` job now also runs `socket ci` (Socket's dependency
  security scan) alongside `npm audit`, catching malware, obfuscated
  packages, and risky install-script behavior that a CVE-only audit
  doesn't. Skipped on fork PRs, since GitHub withholds repo secrets there.
- `SECURITY.md` documents the reasoning behind every reviewed Socket
  dependency-scanning finding (the 2 allowlisted `image-size` CVEs, 6
  obfuscated-code false positives, `boolean`/`rimraf` deprecation, and
  `@xmldom/xmldom`'s deprecation notice — the last confirmed unfixable for
  now: `0.9.x` breaks `.docx` reading since `mammoth`'s latest release
  doesn't pass the now-required `mimeType` argument to
  `DOMParser.parseFromString`).
- Incidental: `@xmldom/xmldom` (via `mammoth`) moved 0.8.13 → 0.8.15, a
  patch-level resolution picked up while testing (and reverting) the
  above.

## [0.8.13-beta] — 2026-08-29

### Changed

- Bumped `@types/node`, `eslint`, `lint-staged`, `mammoth`, `openai`,
  `pdfjs-dist`, and `typescript-eslint` to their latest compatible
  versions. Routine dependency maintenance, not a CVE fix — the 2 known
  high-severity advisories (`image-size`, via `pptxgenjs`) remain
  unpatched upstream and stay allowlisted in `scripts/audit-allowlist.json`.

## [0.8.12-beta] — 2026-08-28

### Added

- MCP servers are now checked for tool-shape drift, not just config drift.
  Approving a server's config (command, url, env keys, ...) only promised
  you'd reviewed where it runs and what it can reach — a compromised or
  updated server could still change its actual tools (names, descriptions,
  input schemas) on any connection without touching its declared config.
  The first connection after approval records the tool shape; a later
  mismatch refuses the connection instead of silently loading the new
  tools, and points at `/mcp trust revoke <name>` to review and re-approve.

## [0.8.11-beta] — 2026-08-28

### Added

- Releases now publish through a tag-triggered GitHub Actions workflow
  (`.github/workflows/publish.yml`) instead of a local `npm publish`.
  Uses npm's OIDC trusted publishing for a verifiable build-to-source
  provenance attestation to the `beta` dist-tag, and creates the
  matching GitHub prerelease — fully secretless, no stored npm token.
  Pointing `latest` at a release stays a deliberate manual step
  (`npm dist-tag add kritya@<version> latest`) while still in beta.

### Fixed

- **Headless mode had no kill switch path** — `Ctrl+C`/`SIGTERM` during
  a `--prompt` run killed the process outright, skipping the audit log
  and orphaning background shells/MCP children. Both signals now engage
  the same kill switch the interactive session's `Ctrl+K` uses, so a
  headless/CI run stops cleanly and the stop is recorded.

## [0.8.10-beta] — 2026-08-28

### Added

- Added `moonshotai/kimi-k3` ("strong agentic tool use") to the curated
  model picker. The default model is unchanged.

## [0.8.9-beta] — 2026-08-26

### Removed

- Dropped Inkling, GLM 5.2, Qwen3.5 397B, Kimi K2.6, and DeepSeek V4 Pro
  from the curated model picker. Inkling and GLM 5.2 are also gone from
  switchyard's direct-fallback pool, which now falls back to just
  `meta/muse-glimmer-30b` if the sidecar itself is unreachable.

## [0.8.8-beta] — 2026-08-25

### Security

- **Unbounded decompression in `.xlsx` reading (CVE-2026-78206)** —
  `exceljs`'s xlsx loader decompresses every zip entry with no size limit
  (no upstream fix available), and `read_document`/`edit_spreadsheet` feed
  it any `.xlsx` file the model points to inside the workspace. A crafted
  file could exhaust memory. Anything whose declared uncompressed size
  (read cheaply from the zip's central directory, no inflation) exceeds
  200MB is now rejected before `exceljs` ever sees it.

### Changed

- Left guardrail comments at the `exceljs` code paths kritya doesn't use
  yet (`cell.note` prototype pollution, `addImage` path traversal, CSV
  formula injection) so they aren't reintroduced blindly if those
  features are added later.

## [0.8.7-beta] — 2026-08-25

### Changed

- Added `repository`, `homepage`, `bugs`, and `author` to `package.json` —
  standard maintainer/provenance metadata that was previously missing.
- Bumped `mammoth` (1.12.0 → 1.12.1), `fast-glob` (3.3.2 → 3.3.3), and
  `openai` (7.4.0 → 7.5.0) to their latest published versions.

## [0.8.6-beta] — 2026-08-25

### Changed

- `sandboxExec: "auto"`/`"always"` no longer silently fall back to an
  unsandboxed run when no sandbox binary is installed. In an interactive
  session, the first such command now forces a red warning prompt that
  must be explicitly approved; approving it once is remembered for the
  rest of the session. Headless runs and unattended write-subagents are
  unaffected — they still run with the existing after-the-fact note,
  since there's no one present to answer the prompt.

## [0.8.5-beta] — 2026-08-25

### Added

- Nemotron 3 Nano Omni 30B Reasoning added to the curated NVIDIA models list.

### Changed

- `no-explicit-any` is now enforced for app code (scoped off for tests).

## [0.8.4-beta] — 2026-08-25

### Security

- **Reflected XSS in the MCP OAuth callback page** — `error_description`
  and other query-string values were interpolated into the local callback
  server's HTML response without escaping. Both fields are now HTML-escaped.
- **Double-unescaping in `fetch_url`'s HTML-to-text conversion** — decoding
  `&amp;` before `&lt;`/`&gt;` let a doubly-encoded string collapse into a
  live tag. `&amp;` is now decoded last, and the `<script>`/`<style>`/
  `<noscript>` stripping regexes tolerate unclosed or malformed closing tags.
- **Custom permission rules now match resolved paths** — a `deny`/`allow`
  rule like `write_file(.env*)` only matched the exact literal path string
  the model passed, so `./.env` or `sub/../.env` could slip past it. Rules
  now match against the path resolved relative to the workspace, same as
  the built-in sensitive-path check.
- Hardened `.github/workflows/build.yml` with explicit
  `permissions: contents: read` (OpenSSF Scorecard Token-Permissions).

### Added

- Secret scanning now detects npm access tokens, PyPI upload tokens, Azure
  Storage Account keys, and GCP service account keys, in addition to the
  existing AWS/GitHub/GitLab/Slack/Stripe/Anthropic/OpenAI/Google patterns.

### Changed

- Bumped Electron from 43.3.0 to 43.4.1.

## [0.8.3-beta] — 2026-08-23

### Fixed

- **`.env` values redacted in the trust prompt** — reviewing a workspace's
  trust settings previously printed secret values (API keys, tokens) in
  plaintext. Only variable names are now shown; values are redacted so
  credentials aren't exposed in the terminal, scrollback, or recordings.
- **LSP client no longer crashes on a stdin write racing shutdown** — a
  write in flight when the client is disposed could throw an unhandled
  EPIPE error; it's now swallowed, most noticeable on Windows where the
  kill/pipe-teardown timing made this common.

### Changed

- CI hardening: workflow timeouts, `harden-runner` audit mode, OpenSSF
  Scorecard, and CodeQL re-enabled alongside the macOS test leg.
- README now shows CI, npm version, and license badges.

## [0.8.2-beta] — 2026-08-22

### Changed

- **npm package trimmed** — `dist/test/**` and `dist/electron/**` are now
  excluded from the published tarball, cutting package size roughly in
  half; local build, tests, and Electron scripts are unaffected.

## [0.8.1-beta] — 2026-08-22

### Changed

- **DeepSeek V4 Flash model ID updated** to `deepseek-ai/deepseek-v4-flash-0731`.

## [0.8.0-beta] — 2026-08-21

### Added

- **EU AI Act disclosure** — one-time, per-workspace notice on first
  interactive launch (Art. 50(1)/(2)), recorded with a timestamp in
  `~/.kritya/ai-disclosure.json`. `/commit` appends a
  `Generated-By: kritya (<provider>/<model>)` trailer by default; set
  `commitAttribution` to `false` to opt out. Headless/`--prompt` mode shows
  no notice, consistent with the existing `--trust` scope decision.
- **Project workflow: fix phase, `ask_user`, stale-artifact warnings** —
  workflow commands renamed to `/flow-brainstorm`, `/flow-spec`,
  `/flow-plan`, `/flow-build`, `/flow-review`, plus a new `/flow-fix` phase
  that addresses review findings and re-verifies each one. Brainstorm and
  spec gain an `ask_user` multiple-choice tool; spec tags criteria
  MUST/LATER, plan tags milestones RISKY/ROUTINE, and each phase warns when
  an earlier artifact was edited after later phases depended on it.
- **Non-functional requirements in the workflow** — spec now asks about
  security/reliability/performance/observability requirements up front
  (tagged SEC#/REL#) instead of catching them only at review time; build
  enforces test-first ordering and a failure-path test for tagged
  milestones; review adds a third RELIABILITY subagent.

### Fixed

- `kritya` vs `kritya --provider <name>` now consistently pick the right
  provider/model.
- An empty-bodied 404 from the provider is retried instead of losing the
  turn.
- `sandboxExec` now defaults to `"strict"` on Windows, since there's no
  sandbox binary there to back `"auto"`/`"always"` — a flagged command
  previously ran unprotected.

### Changed

- CI now tests Node 22.x and 24.x on Ubuntu; the macOS leg was dropped
  (10x the cost of Linux) — `src/shell/sandbox.ts`'s `sandbox-exec` path
  has no CI coverage as a result and needs manual/macOS testing for changes.

## [0.7.0-beta] — 2026-08-12

### Added

- **NeMo Switchyard provider** — `--provider switchyard` (or `/provider
switchyard` mid-session) routes each turn across multiple NVIDIA models
  instead of one fixed model, using
  [NeMo Switchyard](https://github.com/NVIDIA-NeMo/Switchyard). kritya
  manages the `switchyard-server` sidecar itself — generating its config,
  launching it on a free port, and waiting for it to be ready — so there's
  nothing to run separately. Routing classifies each request and picks
  between Nemotron 3.5 Lightning and Nemotron 3 Ultra per turn; if the
  sidecar's own retries are exhausted, kritya falls back to three more
  curated models called directly (Switchyard has no built-in cross-model
  fallback). The status line shows which model actually served each turn.
  See `docs/CONFIGURATION.md#nemo-switchyard`.
- **Two models in the curated registry** — `nvidia/nemotron-3.5-lightning-30b-a3b`
  (now the default) and `meta/muse-glimmer-30b`, both with a 128k context
  window. As always, newer IDs can be added via `customModels` in
  `~/.kritya/config.json` rather than waiting on a release.
- **Mermaid flowcharts render as ASCII trees** — a ```mermaid block in an
  answer is drawn in the terminal instead of being printed as raw source, and
  the system prompt now steers diagram requests into the chat rather than
  into a written file.

### Changed

- **`npm audit` in CI runs behind a reviewed, expiring allowlist** — npm can
  only suppress findings by severity, so a single unfixable advisory would
  otherwise force the choice between a permanently red build and lowering the
  gate for every future high-severity finding. `scripts/check-audit.mjs`
  suppresses individual advisories by GHSA id and still fails on everything
  else at high or above; each entry in `scripts/audit-allowlist.json` records
  why the vulnerable code path is unreachable and carries an expiry date that
  fails the build once passed. The gate fails closed — npm reporting its own
  failure (a missing lockfile, an unreachable registry) as well-formed JSON
  is treated as an error, not as "no vulnerabilities".
- **The `deepwiki` and `context7` MCP servers are no longer configured by
  default** — every exposed tool's schema is sent on every request, so two
  servers nobody explicitly asked for cost tokens on each turn.

### Security

- **Sandbox, permission rules, secrets, and workspace trust hardened** — adds
  a `"strict"` sandbox mode that refuses to run rather than falling back
  unsandboxed; stops redirection and background operators from bypassing
  shell allowlist rules; blocks writes anywhere under `.git` (not just
  `.git/config`), closing a hook-based code-execution path; strips auth
  tokens, secrets, passwords, and AWS credentials from the environment shell
  commands inherit; rejects numeric and encoded IP forms in `fetch_url` and
  covers more private ranges; gates `KRITYA.md` and workspace skills behind
  workspace trust so an untrusted checkout can't inject prompt content; adds
  danger patterns for data exfiltration and `eval`/base64-based evasion;
  randomizes and locks down the macOS sandbox profile temp file; and blocks
  more sensitive file patterns (kube config, docker config, `.ppk`, `.jks`,
  `.gitconfig`).
- **`shell` refuses commands that name a sensitive file** — output redaction
  only caught known secret _patterns_ after a command ran, so `cat .env` could
  still leak a value in a shape the matcher didn't recognize (a
  `DATABASE_URL`, say). The filename check that already gates
  `read_file`/`write_file` now runs against the command up front.

## [0.6.0-beta] — 2026-07-29

### Added

- **Agent Skills** — kritya now supports the open Agent Skills format. Drop a
  `SKILL.md` file (with `name` and `description` frontmatter fields) in
  `.kritya/skills/<name>/` and the agent picks it up automatically: a
  lightweight name-and-description listing goes into the system prompt so
  the model knows the skill exists, and it loads the skill's full
  instructions on demand through a new `load_skill` tool — along with the
  contents of any bundled `scripts/`, `references/`, or `assets/`
  directories the skill ships alongside its `SKILL.md`. Skills are also
  scanned from `~/.kritya/skills` as a user-global root (project skills win
  on a name collision), can opt out of discovery with `disabled: true`, and
  the frontmatter parser now accepts quoted values (so a description
  containing a colon, like "Use when: doing X", no longer breaks the
  `key: value` split) and YAML's folded (`>`) and literal (`|`) block
  scalars for a longer multi-line description. A new `kritya skills [dir]
[--json] [--validate]` subcommand lists project vs. user-global skills,
  shows why any skill was skipped, and lets CI fail fast on a malformed one.
- **Electron desktop app** — `electron/` wraps the same agent core in a
  cross-platform GUI (`npm run electron:dev` / `electron:build`). The
  renderer has UI parity with the terminal client: live usage/retry status,
  a Stop/Resume control backed by the same kill switch, the running task
  checklist, real Markdown rendering, and plan/dry-run/accept-edits mode
  toggles.
- **OTLP telemetry export** — the local-only tracer/meter can now also
  export to a real OpenTelemetry Collector: set `KRITYA_OTEL_ENDPOINT`
  (optionally with `KRITYA_OTEL_HEADERS`) and spans and a new set of metrics
  (`kritya.tool.duration_ms`, `kritya.tool.calls`, `kritya.turn.duration_ms`
  — counters and histograms via a new `Meter`, mirroring the existing
  `Tracer`) are shipped as OTLP/HTTP JSON. `docs/observability.md` documents
  a Docker-free local pipeline (`observability/`) — Collector → Phoenix
  (traces) + Prometheus/Grafana (metrics) — installable as plain binaries.
  This is opt-in and off unless `KRITYA_OTEL_ENDPOINT` is set; see the
  Privacy note below.
- **MCP spec 2026-07-28 alignment** — protocol version bumped, plus three
  new server-initiated capabilities: `sampling/createMessage` (a server can
  ask kritya to run a completion against your configured model, gated by
  the same permission prompt as a tool call, with a "yes, always this
  session" option), `elicitation/create` (a server can ask the user a short
  structured question — boolean, string, or enum fields — surfaced as a new
  prompt phase/component), and per-server `"consent": "always-confirm"` to
  require approval for every call from a server regardless of its
  `readOnlyHint`. Both sampling and elicitation are declined automatically
  in headless/non-interactive mode.
- **MCP Tasks extension** — a server whose long-running tools (a CI
  pipeline, a batch job, a human approval step) support the [Tasks
  extension](https://modelcontextprotocol.io/extensions/tasks/overview) can
  opt in with `"tasks": true`; kritya then polls a returned task handle in
  the background instead of blocking, with the spinner growing a live
  status suffix. A task's own `input_required` step is answered the same
  way a direct `elicitation/create` request would be; anything else is
  cancelled with an error naming what it needed. The poll loop is
  abort-aware (an Esc/kill interrupts the sleep immediately rather than
  waiting out the interval), sends `tasks/cancel` on abort instead of
  orphaning the task server-side, clamps `pollIntervalMs` to `[250ms, 60s]`
  to prevent a busy-poll on a bad value, and errors by name on an
  unrecognized task status instead of looping forever. Off by default, same
  reasoning as `consent`: a server has no grounds to return a task the
  client never said it could handle.
- **`onToolProgress`** — `ToolDef.execute` can now report incremental
  progress text through `ToolExecutor`, which is what the Tasks extension's
  live spinner status is built on.

### Changed

- **A tool call reports its result instead of dumping the top of it** — every
  call cost four or five lines: three lines of raw output plus a truncation
  note, whether or not those lines told you anything. The first three
  filenames of a listing don't; the count does. Read-only tools now describe
  what they produced — `✓ List src/ui — 14 entries`,
  `✓ Grep /stringWidth/ in src — 15 matches in 4 files` — and Ctrl+O still
  expands the real output. `shell` keeps its preview, since there the output
  is the answer, and a failed call now shows eight lines rather than three:
  a failure is when the detail is worth the rows. `write` says nothing under
  its own line any more (`✓ Write scratch.txt (20 bytes)` followed by "Wrote
  scratch.txt" was the same sentence twice); `edit` reports its replacement
  count inline.
- **Model-facing scaffolding stays out of the preview** — the
  `<<<external_untrusted_content>>>` fence around web and MCP results is an
  instruction about how the _model_ should treat what follows, and it was
  taking the first line of every search preview. Provider citation markers
  like `【1†L1-L4】` now render as `[1]`.
- **The task checklist is the width of its tasks**, not of the terminal.
- **A silent command says so on its own line** — `✓ Run: … — no output` rather
  than a preview line reading `(no output)`.
- **Node 22 is now the minimum** (`engines: >=22`). Node 20 reached end of life
  in April 2026, so CI no longer tests it and the package no longer claims to
  support it. The matrix is Ubuntu on 22 and 24, with Windows and macOS pinned
  to 22 — the per-OS code paths only ever run on their own runner, so that job
  is the one place they meet the oldest Node we support.
- **Dependency upgrades**: `openai` 4.104.0 → 6.49.0 (no code changes needed),
  `pdfjs-dist` 4.10.38 → 6.1.200 (`PDFDocumentProxy.destroy()` moved to
  `PDFDocumentLoadingTask`, `readPdf()` updated accordingly), `string-width`
  7.2.0 → 8.2.2, and `react`/`@types/react`/`ink` bumped together to v19/v7
  (Ink 6+ requires React ≥19). TypeScript held at 6.0.3 since
  `typescript-eslint` doesn't yet support TS 7.
- **Internal: `loop.ts`, `App.tsx`, `useAgent.ts`, and `client.ts` split into
  focused modules** — each had grown to cover several unrelated concerns.
  Tool-call permission gating/execution moved out of `loop.ts` into
  `toolExecutor.ts`; stdio/HTTP transport and JSON-RPC plumbing moved out of
  `client.ts` into `transport.ts`; `useAgent.ts`'s kill-switch, usage/budget,
  and session-resume state each became their own hook; `App.tsx`'s
  tool-output preview, transcript-item renderer, and status bar moved into
  their own files. No behavior change — verified against the full test suite
  after each extraction.

### Fixed

- **A long answer no longer prints twice** — Ink erases its live region by
  rewinding a line count, which can only reach what is still on screen. Once a
  streaming answer grew taller than the terminal, the erase silently came up
  short and stranded a partial copy in the scrollback; the finished message
  then printed below it, so the reply appeared twice, spliced mid-sentence at
  the seam. The live view now shows the tail that fits the viewport (reopening
  a code fence it was cut inside of), and the whole answer prints once when the
  turn ends. The height of that tail is measured with the same word-wrapping
  the renderer uses: dividing character count by column count assumes words can
  break mid-word, which under-counts every wrapped paragraph by a row and left
  exactly one stranded line behind — the same bug, shrunk from pages to a
  sentence fragment.
- **A failed command shows a red ✗** — `shell` resolves on a nonzero exit
  instead of throwing, since the model needs the output either way, but that
  also meant `cat missing-file` was reported to the user with a green check.
  Tools can now declare that output they returned normally still represents a
  failure.

- **Tool output previews are readable again** — `read` numbers its lines with a
  tab, which the terminal took to the next 8-column stop, so every preview of a
  file opened with a ragged gap eating a quarter of the width. Tabs are now
  expanded, indentation every line shares is dropped, and lines are clipped
  with `…` rather than wrapped, so a three-line preview occupies three lines.
- **A repeated tool call no longer repeats its output** — a model that reads
  the same file six times still gets six lines (hiding calls would misreport
  what it did), but the identical preview is printed once.
- **Code blocks are the width of their code** — the frame stretched to the
  terminal's full width, so a two-line snippet drew a box across the screen.

- **HTML entities are decoded** — a model that wants to show a `|` inside a
  table cell has to write `&#124;`, and the terminal printed that literally.
  Numeric and common named entities are now decoded after the markup is parsed
  (so `&#42;` can't turn itself into emphasis) and never inside a code span.
  Anything unrecognised, `R&D` included, is left exactly as written.
- **Long URLs break after a separator** — a URL too long for the terminal was
  cut at whatever character landed on the boundary, mid-segment. It now prefers
  the last `/`, `-`, or `?` on the line when one is close enough to the edge.
- **Narrow terminals stop stacking tables that would have fit** — the grid was
  abandoned below a fixed 60 columns, which threw away perfectly readable
  two-column tables of short cells. The decision now weighs what the table
  actually needs against the width available.

- **Tables render as tables** — the markdown renderer knew about code fences,
  headers, bullets, and inline code, and passed everything else through as
  plain text. A table was just a long string, so Ink wrapped it at the
  terminal's width and the columns dissolved into pipe soup. Tables are now
  parsed (a delimiter row is required, so prose containing a pipe is left
  alone) and laid out to fit the terminal: cells wrap _inside_ their column,
  which is what keeps the row from wrapping. Column alignment comes from the
  delimiter row, `<br>` inside a cell becomes a line break, widths are measured
  in display columns so emoji and CJK line up, and under 60 columns — or past
  five columns — each row degrades to a labelled block instead of an
  unreadable grid. While streaming, a table whose delimiter row hasn't arrived
  yet is held back rather than shown as raw pipes for a moment.
- **Emphasis is no longer printed as asterisks** — `**bold**`, `*italic*`, and
  `[text](url)` are parsed everywhere (headers, bullets, quotes, table cells)
  by one shared inline pass, which is also what measures table columns against
  what is displayed rather than the source. `2 * 3`, `a*b`, and glob patterns
  like `**/*.ts` stay literal.
- **Quotes, rules, and wrapped lists** — `>` quotes render dimmed with a gutter
  that survives wrapping, `---` draws a rule across the terminal, and a list
  item that wraps now indents its continuation under the text instead of
  falling back to column zero. Numbered lists get the same treatment as
  bullets, which they previously had none of.
- **No more stray space at the start of a wrapped line** — every block now
  wraps through kritya's own pass rather than Ink's, which carried the space it
  broke on to the front of the next line. It showed up on any paragraph long
  enough to wrap.
- **PDF tools work on Windows again** — the standard-font path passed to
  `pdfjs-dist` came from `fileURLToPath`, which returns backslash-separated
  paths on Windows; `pdfjs-dist`'s own reader does a literal `endsWith("/")`
  check that backslashes fail. Paths are now normalized to forward slashes.
- **Electron: Stop button no longer hangs** — pending `requestPermission`
  promises sat in a global map with nothing to settle them on kill or window
  teardown, so a tool call awaiting a permission decision hung forever if the
  user hit Stop or closed the window mid-prompt. They're now rejected as "no"
  on both paths. Closing a window also now engages the agent's kill switch
  before teardown (it previously only rejected pending prompts, leaving an
  in-flight call with no pending prompt free to keep running against a
  disposed session), and the process-wide background-process/LSP-server
  managers are only torn down once no window has an active session left, so
  closing or switching the provider of one window no longer kills background
  shells/LSP servers belonging to other open windows.
- **OTLP trace/span ids are hex, not base64** — verified against a real OTel
  Collector + Phoenix: base64-encoded ids were accepted (`200
partialSuccess`) but silently dropped before reaching Phoenix. OTLP JSON's
  `TraceId`/`SpanId` fields are the one carve-out from the general
  protobuf-JSON bytes-as-base64 rule.
- **`otlpSink` no longer throws out of `Span.end()`** — it was the only
  tracer sink without its own try/catch, so an encoding failure would
  propagate synchronously into the agent loop instead of degrading silently
  like the other sinks.

### Security

- **SSRF: redirect hops in `fetch_url` are re-validated** — a public URL
  could 302 to a private/metadata address and bypass the guard, since only
  the initial target was checked. The response body is also now truncated
  while streaming rather than fully buffered first, closing a memory-exhaustion
  path via a large or slow-lying response.
- **SSRF: DNS rebinding closed** — `fetch_url` and the MCP client's URL guard
  now re-validate the _resolved_ address (not just the literal hostname)
  before the initial request and after every redirect hop; the MCP guard
  also now rejects `https` URLs pointing at private/internal/metadata
  addresses, not just plain-`http` ones.
- **SSRF: IPv4-mapped/compatible IPv6 bypass fixed** — the private/loopback
  classifier matched IPv6 addresses by crude string-prefix checks, missing
  IPv4-mapped (`::ffff:169.254.169.254`), deprecated IPv4-compatible
  (`::10.0.0.1`), and non-canonical long-form (`0:0:0:0:0:0:0:1`) addresses —
  any of which could reach a private/loopback/metadata address through the
  `fetch_url` and MCP SSRF guards. Replaced with a real IPv6 parser that
  expands `::` compression and embedded IPv4 tails before classifying.
  Found by automated security review.
- **Electron IPC hardened**: `kritya:load-session`'s `filePath` is now
  validated against the session's own workspace directory (was an
  arbitrary-file-read via path traversal); `kritya:start`,
  `kritya:switch-model`, `kritya:switch-provider`, `kritya:prompt`, and
  `kritya:permission-response` now validate argument type/shape.
- **Secret-path scanner catches the prefixed form** — the shell-output
  secret scanner required a word boundary before phrases like
  `api_key`/`secret`/`password`, which skipped the common prefixed form
  (`OPENAI_API_KEY=`, `DB_PASSWORD=`) that `.env` files and `cat .env`
  actually produce.

## [0.5.0] — 2026-07-22

### Added

- **Per-tool time limits** — `ToolDef.execute` has always taken an abort
  signal, but only three of kritya's tools honored it, and the loop awaited the
  call without racing it. A tool that hung hung the whole turn, and neither Esc
  nor the kill switch could free it, since both work by aborting a signal
  nothing was listening to. Any tool call now has 120 seconds
  (`toolTimeoutSeconds` in config.json; 0 disables) before it's abandoned and
  reported to the model as a failure it shouldn't blindly retry. Tools that
  enforce their own deadline — `shell`, subagents, MCP calls — opt out via
  `ToolDef.timeoutMs = 0` and keep theirs. This rescues asynchronous hangs
  only: a tool spinning the CPU synchronously blocks the event loop, so the
  timer cannot fire, and abandoning is not cancelling — a tool that ignores its
  signal keeps running in the background.
- **A crash no longer takes the terminal and the session with it** — an
  unhandled rejection anywhere terminated the process without firing `"exit"`,
  which is where every cleanup path hangs off: background dev servers, MCP
  stdio children, and LSP servers all outlived the session, and Ink left the
  terminal in raw mode with the cursor hidden, so the shell underneath was
  unusable until the user blind-typed `reset`. kritya now catches
  `uncaughtException` and `unhandledRejection` in both interactive and headless
  mode, shuts those children down, restores the terminal, and prints the
  transcript path with the `-c` command to resume.
- **Stream idle timeout** — a provider that accepted the connection and then
  went quiet left the turn hanging indefinitely with a live spinner: the
  request had succeeded, nothing threw, and the retry loop was never reached.
  Requests now carry a whole-call ceiling, and the gap between streamed chunks
  is bounded separately at 60 seconds — the two catch different failures, since
  an overall timer tight enough to notice a stall would cut off legitimate long
  answers. A stall aborts the dead stream and retries.

- **MCP prompts and resources** — kritya implemented one of the protocol's
  three server primitives. A server's prompts now appear as slash commands
  named `/<server>-<prompt>`, with argument hints and autocomplete, so a Linear
  server can contribute `/linear-triage` without the user writing a command
  file; they are matched after built-ins and user command files, so a server
  cannot redefine `/plan`. A server's resources appear as `@mcp:<server>/<name>`
  attachments alongside file mentions. Both are labelled as external content
  when handed to the model, since a server authored them. Neither is requested
  from a server that doesn't advertise the capability.
- **`roots/list`** — kritya advertised no client capabilities and dropped every
  server-to-client request on the floor, so a filesystem-style server had no way
  to learn where the workspace was and fell back to whatever its own config
  guessed. kritya now declares the `roots` capability and answers with the
  workspace. Other server requests get a proper "method not found" error rather
  than silence, so a server can tell an unsupported client from a hung one.
- **Per-server tool allow/deny** — a server's entire tool list was exposed
  unconditionally, and every exposed tool's schema is sent on every request, so
  a 100-tool server cost tokens each turn and buried the handful of tools that
  mattered. `"tools": { "allow": [...], "deny": [...] }` on a server entry now
  limits what's exposed, matched against the server's own tool names with `*`
  wildcards; `deny` wins over `allow`, and an absent `allow` means everything.
  `/mcp` reports how many tools a server's config held back. The filter is part
  of the trust fingerprint, so relaxing `allow` from `["search"]` to `["*"]`
  re-asks rather than inheriting the earlier approval.
- **`/mcp trust` and `/mcp trust revoke <name>`** — the per-server allowlist
  could only ever be appended to. Since approval is matched by config
  fingerprint across every workspace, an entry for a server you'd stopped using
  silently re-approved it the next time any repo declared the same config, and
  the only way out was hand-editing the store. Approvals can now be listed and
  withdrawn. `/mcp remove` also withdraws the approval of the server it
  removes, and its message for a project-declared server now points at
  `/mcp trust revoke`, which is the only way to stop one loading without
  editing the repo.
- **MCP tool annotations are honored** — every MCP tool was hardcoded as
  requiring approval, which prompted on pure lookups (a docs fetch, an issue
  search); approval fatigue is what trains people to accept without reading, so
  the blanket prompt made the prompts that matter less effective. It also had a
  consequence nothing surfaced: subagents are only handed tools that don't
  prompt, so no MCP tool was ever available to any subagent. Tools a server
  marks `readOnlyHint` (and not `destructiveHint`) now run without a prompt and
  reach subagents. Their output is still wrapped as untrusted content.
- **`cwd` for stdio MCP servers** — a server was launched in whichever
  directory kritya was started from, so a filesystem-style server configured
  with a relative root (`server-filesystem .`) scoped itself to the home
  directory under `cd ~ && kritya ~/projects/app` instead of the project.
  Servers now default to the workspace root, and `cwd` overrides that (resolved
  against the workspace, so a checked-in `.mcp.json` stays portable). `cwd` is
  part of the per-server trust fingerprint: widening a server's directory
  re-asks for approval instead of inheriting the old one.

- **OAuth 2.1 for remote MCP servers** — HTTP servers previously got only the
  static `headers` from config, which meant every hosted MCP server (Linear,
  Notion, Sentry, GitHub, Atlassian) was unreachable, since they all require
  OAuth with dynamic client registration and PKCE. kritya now implements the
  full flow: a `401` is parsed for its `WWW-Authenticate` challenge, the
  protected-resource (RFC 9728) and authorization-server (RFC 8414) metadata are
  discovered, the client registers itself dynamically (RFC 7591) as a public
  client, and the user approves in a browser via authorization-code + PKCE
  (RFC 7636) with the redirect captured by a one-shot loopback listener on
  `127.0.0.1` (RFC 8252). Tokens are bound to the server with `resource`
  (RFC 8707) and stored in `~/.kritya/mcp-auth.json` at `0600` with the same
  Windows-ACL hardening as the rest of `~/.kritya`; expired access tokens
  refresh on `401` and the request is retried, with concurrent refreshes
  serialized so a burst of parallel connects can't invalidate each other's
  grant. A server needing a login is reported as `needsAuth` rather than as a
  failure, and no browser ever opens during startup.

- **`/mcp` subcommands** — `/mcp add <name> <url>` (or `-- <command…>` for
  stdio), `/mcp remove <name>`, `/mcp login <name>`, `/mcp logout <name>`, and
  `/mcp code <name> <code>` for headless/SSH sessions where the loopback
  redirect can't be reached. Adding, removing, or logging in attaches and
  withdraws that server's tools in the running session — no restart. `/mcp add`
  refuses plain-HTTP URLs (localhost excepted). `/mcp logout` reports revocation
  and local deletion separately, so a server without a revocation endpoint is
  never described as fully signed out. Bare `/mcp` remains available while the
  kill switch is engaged; its mutating subcommands do not.

- **Project-declared servers confirm before an account login** — a server from
  the workspace's `.mcp.json` was written by whoever wrote the repo, so
  `/mcp login` on one requires an explicit `--yes` before it can open a consent
  screen against the user's real account. Servers in the user's own
  `~/.kritya/config.json` sign in without the extra step. This is narrower than,
  and additional to, the existing per-server trust gate.

- **Kill switch** — `Ctrl+K` (or `/kill [reason]`) is a session-wide emergency
  stop. It aborts the in-flight model stream, any running tool, and every
  subagent, then refuses all further work — new turns, tool calls, compaction,
  and agent-driving slash commands — until `/kill off` releases it. Enforcement
  lives in the agent loop rather than the UI, gated ahead of plan mode, deny
  rules, allow rules, and accept-edits, so no mode or rule can let a tool
  through while it's engaged; a single shared switch covers subagents, which
  run as separate agents. Engaging and releasing it are recorded in the audit
  log, and blocked tool calls appear there with the new `kill-switch`
  permission source. Session-only: a restart comes up in the normal state.

- **Audit log + OpenTelemetry tracing (local-only)** — every permission
  decision and tool execution is now recorded to an append-only, tamper-evident
  audit trail under `~/.kritya/audit/<session>.audit.jsonl`, separate from the
  session transcript: each entry captures the tool, a one-line summary, the
  verdict (allowed/denied), its source (deny-rule, allow-rule, always-allow,
  accept-edits, interactive, plan-mode, or read-only), and the execution
  outcome and duration. Entries are hash-chained, so editing or deleting any
  line is detectable (`AuditLog.verify`). Auditing is on by default; set
  `KRITYA_AUDIT=off` to disable it. Additionally, the tool loop can emit
  OpenTelemetry-shaped spans (one per turn, one per tool call, nested) for local
  inspection — set `KRITYA_OTEL=file` (default path
  `~/.kritya/telemetry/<session>.otel.jsonl`), `console`, or `both`; override
  the path with `KRITYA_OTEL_FILE`. Both are fully local — no external service,
  collector, or network is involved. Spans use OTel field names so a real OTLP
  exporter can be added later without changing the loop.
- **Staged new-project workflow** — creating a new project now runs through
  four phases, each producing a durable artifact under `docs/<name>/` and
  hard-stopping for your approval before the next: **brainstorm**
  (`docs/<name>/brainstorm.md`), **plan** (`docs/<name>/plan.md`), **spec**
  (`docs/<name>/spec.md`), then **build** (the code). The agent drives this
  automatically when you ask it to build something new — it tracks the current
  phase in `.kritya/project.json` and resumes there across sessions — but you
  can also step through it by hand with the new `/brainstorm <idea>`, `/spec`,
  and `/build` commands. The plan phase reuses plan mode: `/plan` on an active
  project designs the architecture read-only, with a narrow exception that lets
  it write Markdown planning docs under `docs/` while application code and shell
  stay blocked.
- **Checkpoint / rewind** — `/checkpoint <name>` saves a named point in the
  session (run `/checkpoint` with no name to list saved ones), and
  `/rewind <name>` rolls both the conversation and the files back to that
  point together. Where `/undo` steps back file changes one turn at a time,
  `/rewind` restores the transcript and the working tree to a chosen moment in
  one step. Checkpoints are in-memory for the current session; rewinding files
  reuses the existing undo stack, so each reverted turn stays individually
  redoable.

### Fixed

- **`/undo` no longer deletes a file instead of restoring it** — the undo
  stack learned what kritya had written only from a file-watcher event, which
  assumed every write produces one. macOS coalesces FSEvents and can drop the
  event for a write landing just after the watch is registered; when the event
  for kritya's own write went missing, the baseline stayed at "this file did
  not exist", so a later hand-edit was checkpointed against that null and
  undoing it removed the user's file. kritya now re-reads the file itself once
  its own write settles rather than waiting to be told. Caught by the macOS CI
  runner.
- **Writes can no longer leave a file cut in half** — `fs.writeFile` truncates
  the target before filling it back in, so a crash, the kill switch, a full
  disk, or a power cut in that window destroyed the file, with the original
  surviving only in the memory of the process that just died. Every write now
  goes to a sibling temp file that is renamed over the target, which is a
  single filesystem operation: readers see the whole old file or the whole new
  one. Symlinks are still followed rather than replaced, the original's
  permissions are preserved (a renamed-in file would otherwise silently lose a
  script's executable bit), and on Windows a rename blocked by another process
  holding the file open falls back to writing in place rather than failing.
  Applied to `write_file`, `edit_file`, notebooks, documents, LSP renames, and
  `/undo`'s own restore; the session store's private copy of this logic was
  replaced by the shared one. There is deliberately no `fsync`: the hazard
  closed here is truncation, not power loss.
- **Compaction failure no longer destroys the turn** — summarizing older
  history is reached almost exclusively when things are already going badly, so
  the summarization call failing aborted the turn at exactly the point the user
  most needed it to survive. A failure now degrades to a mechanical record of
  the dropped span — which files were touched, which commands ran — labelled as
  not being a summary so the model doesn't trust it as one. Cancellation still
  propagates.
- **A prompt too large for the context window is recovered, not fatal** —
  auto-compaction fired on the prompt size a provider _reported_, always one
  request behind, so a single large tool result could push the next request
  past the window; the resulting error is a hard 400 that no retry fixes.
  kritya now estimates the request before sending and compacts pre-emptively,
  and a context-overflow rejection is caught, compacted, and re-sent once. The
  token estimate that drives the context meter on providers that don't report
  usage was also replaced: it now accounts for tool-call payloads and charges
  an attached image a flat cost instead of counting its base64 data URL, which
  made one small image look like 150,000 tokens.
- **More network failures are retried, and `Retry-After` is honored** — the
  retry classifier recognized four errno codes, missing undici's `UND_ERR_*`
  family (what Node's own fetch reports on flaky connections),
  `ERR_STREAM_PREMATURE_CLOSE`, `ECONNREFUSED`, `EPIPE`, causes nested one
  level down, the SDK's own connection-error classes, and HTTP 408. Backoff
  also ignored the provider's `Retry-After`, so kritya could wait less than a
  rate limiter asked and spend the next attempt against the same closed window
  — which is how a four-attempt budget evaporates in two seconds on a free
  tier.
- **`web_search` had no timeout** — the Tavily call was a bare `fetch` with no
  signal, so a socket that never answered hung the tool indefinitely. It is now
  bounded at 30 seconds, which is needed independently of the per-tool limit
  above because `/web-search` calls it outside the agent loop.
- **Non-text tool results are no longer discarded** — every content block that
  wasn't plain text became the literal string `[image content]`, throwing away
  three things that carry real payload today. `structuredContent` (the
  machine-readable result, spec 2025-06-18) is now used when a tool returns no
  text blocks; resources the server embedded in the response are inlined
  instead of dropped; `resource_link` blocks name their target; and images and
  audio become placeholders that state their media type and size rather than a
  bare `[image content]`. A text block still wins over `structuredContent`,
  since servers that provide both send the same data twice.
- **The new-MCP-server prompt is per server** — it approved every pending
  server declared by a workspace as one batch, so a branch adding a good server
  and a hostile one offered only "both" or "neither" — and someone who wanted
  the good one took both. Each server is now presented and decided on its own,
  with a marker on remote endpoints, since those send requests and any token
  you hold off the machine.

- **MCP redirects no longer carry credentials off-origin** — HTTP requests used
  `fetch`'s default redirect handling, which re-sends every header, including
  `Authorization`, to whatever `Location` names. A compromised server, or anyone
  able to rewrite a plaintext hop, could point that at their own origin and
  collect the token. Redirects are now handled explicitly and refused when they
  leave the origin.
- **The `https://` requirement covers all three config sources** — `/mcp add`
  refused plaintext remote servers, but a server hand-written into
  `~/.kritya/config.json` or a repo's `.mcp.json` bypassed that check entirely
  and would POST a bearer token in the clear. The check now runs where every
  source converges, at connect time. Loopback stays exempt.
- **MCP tool names can no longer collide or overflow** — name sanitizing is
  lossy, so `my.tool` and `my-tool` both became `mcp_<server>_my_tool` and one
  silently shadowed the other. Separately, OpenAI-compatible endpoints cap
  function names at 64 characters and reject the _entire_ request when any name
  exceeds it, which presented as an inexplicable model failure rather than an
  MCP one. Colliding and over-long names now get a deterministic hash suffix.

- **Cross-platform CI verification**: CI now runs the full test suite on
  Windows and macOS runners (in addition to Ubuntu 18.x/20.x/22.x), not just
  Linux, so the "works on Windows and macOS" claim is actually checked rather
  than assumed. This surfaced two real bugs the expanded matrix caught:
  - `npm test` passed a glob (`dist/test/*.test.js`) to `node --test`. Node's
    own CLI glob matching only exists on Node 22+, so on Node 18/20 (used by
    macOS/Windows in CI and still within `engines.node`) it was treated as a
    literal, nonexistent path and failed outright. Fixed with
    `scripts/run-tests.mjs`, which enumerates compiled test files with
    `fs.readdirSync` and passes them to `node --test` as explicit paths —
    verified against Node 18, 20, and 22.
  - `prettier --check .` flagged nearly every file on Windows, because
    GitHub's Windows runners check out git text files as CRLF by default,
    which Prettier (LF) then sees as unformatted. Fixed by adding
    `.gitattributes` (`* text=auto eol=lf`) so checkout normalizes to LF on
    every OS.
  - Background processes (`shell` tool with `background: true`) failed to
    start on Windows: `background.ts` manually built a `cmd /c` argument
    array, and Node's array-based quoting for `cmd.exe` mis-parses commands
    that themselves contain quotes (e.g. `node -e "..."`). Fixed by spawning
    with `shell: true` and the full command as one string — the same
    pattern the regular `shell` tool already uses via `exec()` — so Node
    picks correct per-OS shell quoting instead of us reimplementing it.

### Added

- **Repo map** (`repo_map` tool): a cheap, whole-repository structural
  skeleton — source files ranked by importance, each with its class/function/
  type signatures but no bodies — so the agent can orient itself in an
  unfamiliar or large codebase without reading files just to discover where
  things live. Symbol extraction is regex/heuristic-based (no language server
  to spawn, no native parser dependency, runs in one pass), covering the
  mainstream languages (TS/JS, Python, Go, Rust, Java, Kotlin, C#, C/C++, Ruby,
  PHP, Swift, Scala); files in unsupported languages are simply omitted rather
  than producing noise. Output is bounded (files scanned, symbols per file, and
  total length are all capped) so it never blows up on a huge monorepo, and it
  honors `.krityaignore`. Read-only, so subagents get it too. This is the
  low-cost half of semantic codebase navigation — no embeddings, no index to
  keep in sync, no code leaving the machine.

- **Mid-session provider failover**: a new `/provider` command lists every
  configured provider and lets you switch (`/provider openai`) without losing
  the conversation — only the underlying HTTP client is swapped, history and
  undo state are untouched. When a request exhausts its retries (429/5xx with
  exponential backoff, already automatic), kritya now surfaces this as a
  distinct error and suggests a configured fallback provider; headless mode
  does the same via `--provider`.

- **Session crash-safety**: the task-checklist sidecar and a resumed
  session's seed file are now written atomically (tmp-file + rename), so a
  crash mid-write can't corrupt them. Append-per-turn session files already
  degrade gracefully (a truncated last line is skipped, not the whole
  session) — now documented and covered by tests.

- **Prompt-caching awareness**: the system prompt is reordered for cache
  stability — stable content first (identity, tool rules, style), then
  project memory (KRITYA.md), with volatile sections (environment, workspace
  listing, git status, plan mode) last, so a changed git status no longer
  invalidates the provider's cached prefix for the whole prompt. The provider
  client now reads `prompt_tokens_details.cached_tokens`; `/cost` reports
  cached tokens and hit rate per model, the statusline shows the session
  cache-hit percentage, and headless `--output json` includes
  `usage.cachedPromptTokens`. An optional `pricing.<model>.cachedInput` rate
  (USD/1M) prices cache hits at the discounted rate and reports the savings.

- **LSP integration**: three new read-only tools — `lsp_definition`,
  `lsp_references`, and `lsp_diagnostics` — give the agent semantic code
  navigation and type-error feedback from real language servers
  (TypeScript/JavaScript via `typescript-language-server`, Python via
  `pyright`, Go via `gopls`, Rust via `rust-analyzer`, C/C++ via `clangd`).
  The client is a dependency-free JSON-RPC-over-stdio implementation; servers
  are detected per file type, spawned on first use, kept warm across turns,
  respawned if they crash, and reported with an install hint when missing.
  Queries wait for the server's initial project indexing (via
  `workDoneProgress`) so cross-file results are never silently incomplete.

## [0.4.0] — 2026-07-17

### Security

- **Workspace trust gate**: a cloned repo's `.kritya/settings.json` could
  otherwise self-grant allow rules or run hooks the moment `kritya .`
  launches there. Workspace-level allow rules and hooks now require explicit
  trust (prompted on first launch, hash-pinned in `~/.kritya/trusted.json`)
  before taking effect; deny rules and the global `~/.kritya/settings.json`
  are unaffected.
- **Sandbox escape via symlinks fixed**: `resolveSafe` now resolves symlinks
  (and the nearest existing ancestor, for not-yet-created files) before
  checking containment, closing a path where a symlink inside the workspace
  pointing outside it let `edit_file`/`write_file`/`read_file` escape the
  sandbox.
- **Secret-path denylist**: reads and writes of likely-secret paths
  (`.env*`, `.git/config`, `*credentials*`, `*secret*`, private keys) are now
  blocked inside `resolveSafe`, regardless of allowlist rules, closing a gap
  where a prompt-injected agent could read `.env` and exfiltrate it via shell
  or web search.
- **Destructive-command detection hardened**: `classifyDanger` now also
  catches long-form flags (`rm --recursive --force`, `git clean --force`,
  `chmod --recursive 777`, `chown --recursive`), not just short-form
  clusters like `-rf`. Documented in `SECURITY.md` that this remains a
  regex-based backstop, not a hard guarantee — `$(...)`/`eval`/base64
  obfuscation can still evade it.

### Added

- **`.krityaignore`**: gitignore-style patterns in the workspace root are now
  honored by `glob`, `grep`, and the `@`-file-mention list, in addition to the
  hardcoded `node_modules`/`.git` exclusion.
- **Diff-aware shell permission prompts**: the `shell` tool now previews a
  `git diff --stat` (plus the capped diff) before permission is granted for
  commands that mutate git state (`checkout`, `reset`, `commit`, `merge`,
  `rebase`, `stash`, `clean`, `rm`, `mv`, `restore`, `add`, etc.), matching
  the diff preview already shown for file edits.
- **GitHub Actions CI**: build, lint, format:check, and test now run on
  Node 18.x/20.x for every pull request targeting `main`.

### Changed

- Auto-compaction no longer stalls at 0% context usage when a provider omits
  usage stats on streamed responses; falls back to a size-based token
  estimate. Reasoning deltas are now read from both `reasoning_content`
  (NVIDIA/DeepSeek) and `reasoning` (OpenRouter and others). Sampling params
  (`temperature`, `top_p`, `max_tokens`) are now overridable — or omittable
  via `null` — per provider in config, instead of hardcoded.
- The version string is now read from `package.json` at runtime instead of
  being hardcoded separately in the CLI banner and the MCP client handshake.
- `listSessions` no longer JSON-parses every message in a transcript just to
  build a resume preview; it stops at the first real user message and counts
  lines cheaply instead.
- Fixed `web_search`'s `max_results: 0` being silently treated as "omitted"
  and defaulting to 5.
- Internal: slash-command dispatch extracted from `App.tsx` into a typed
  command registry (`src/commands/registry.ts`), and agent-turn state
  (transcript, streaming, permissions, cost, resume) extracted into a
  `useAgent` hook, so both are unit-testable independent of the UI.
- Internal: added test coverage for `ProviderClient.chatOnce`'s streaming
  tool-call assembly (multi-chunk arguments, out-of-order chunk indices,
  usage presence), fixed pre-existing prettier violations, made the test
  runner's file glob shell-expanded for Node 18.x CI compatibility, and
  added a `test:watch` script (via `tsx`, no compile step) for faster local
  iteration.

### Removed

- Dropped legacy compatibility shims kept during the code-cli → kritya
  rename: the `NvidiaClient` export alias, the `CODECLI.md` project-memory
  fallback (use `KRITYA.md`), and the `~/.code-cli/config.json` legacy config
  path (use `~/.kritya/config.json`).
- Removed dead code (`resolveApiKey`, `loadAllowRules`) superseded by
  `resolveProvider` and `loadRules`.

## [0.3.0] — 2026-07-17

### Added

- **Multi-provider support.** Any OpenAI-compatible endpoint works: NVIDIA
  (default), OpenAI, OpenRouter, Groq, DeepSeek, Mistral, Together, and Ollama
  are built in. Select with `--provider` or `provider` in config; add your own
  under `providers`.
- **Plan mode** (`/plan`): a read-only mode where the agent investigates and
  proposes a plan; writes, edits, and shell are blocked until you turn it off.
- **Subagents** (`spawn_agent` tool): dispatch a focused, read-only
  investigation to a fresh context that returns only its findings, keeping the
  main conversation lean.
- **Hooks**: user-defined shell commands that run on `preToolUse` (can block),
  `postToolUse`, and `stop` events, configured in `settings.json`.
- **MCP client**: launch Model Context Protocol servers over stdio and expose
  their tools to the agent (`mcpServers` in config).
- **Custom slash commands**: drop a markdown file in `.kritya/commands/` and it
  becomes a `/command`.
- **Redo** (`/redo`) to reapply an undone change; undo is now multi-level.
- **Image attachments**: `@screenshot.png` sends an image to vision-capable
  models.
- **`/diff`** shows the cumulative git diff of the session's changes.
- **Deny rules** and path-glob rules in `settings.json` (e.g.
  `deny: ["write_file(.env*)"]`); deny always wins over allow.
- **Destructive-command guard**: commands like `rm -rf`, `git push --force`,
  and `curl | sh` always prompt with a warning, even when allowlisted.
- **Input history** (↑/↓), a **verbose output toggle** (Ctrl+O), an
  **elapsed-time** and **plan-mode** indicator in the status line, and a
  **terminal bell** when input is needed or a turn finishes.
- **Word-level diff highlighting** in the permission preview.

### Changed

- Retries on transient provider errors (429/5xx) now use exponential backoff
  with a visible status note.
- `edit_file` falls back to whitespace-tolerant line matching when an exact
  match isn't found, reducing failed edits from weaker models.
- Auto-compaction uses the model's real context window from a registry.
- The per-request step limit is configurable (`maxSteps`) and stops gracefully.
- The provider client is now provider-agnostic (`ProviderClient`).

## [0.2.0]

- Initial public feature set: streaming tool-call loop, permissions with
  allowlists, sessions and resume, auto-compaction, `/undo`, background
  processes, git awareness, `@`-mentions, project memory, web search.
