# Intel Mac builds

This fork walks with [zeronsh/zeron](https://github.com/zeronsh/zeron), with
what an Intel Mac needs on top. `intel-mac-sync.yml` runs every hour:

| Branch | Follows | Then |
| --- | --- | --- |
| `main` | zeronsh/zeron's `main`, commit by commit | nothing is built |
| `intel-mac` | each zeronsh/zeron release (`vX.Y.Z`) | the push builds and publishes the Intel app |

`intel-mac.yml` builds `intel-mac` as it is, in four jobs: the engine, the app
and the tests build side by side on three Intel runners, each with its own
Rust cache (saved only when its job succeeds), then `package` makes the
bundle. It publishes an `intel-vX.Y.Z` release and moves the `intel-feed`
release that installed Intel apps update from. A build that fails is run again
by the next sync, up to three times per commit; a dictation UI test that runs
out of time on the slow Intel runner is also retried once inside the build.

Local dictation is upstream's, unchanged. Its speech engine (transcribe.cpp)
is built from source and skips the Metal GPUs of Intel Macs, which lack what
its kernels need, so models run on the CPU. Cohere Transcribe is much slower
there than Parakeet Ultra.

## What this fork changes

Keep it small, so merges stay clean:

- `crates/update`: the compiled update feed (`ZERON_RELEASE_FEED`), the
  download page (`ZERON_LATEST_RELEASE_PAGE`, this fork's releases instead of
  upstream's arm64 ones), and no update offered when a release lacks this
  Mac's app. Kept apart from upstream's lines, with their tests beside them.
- `crates/cli/src/update_cli.rs`: one line, the download page.
- `.github/workflows/intel-mac.yml`, `intel-mac-sync.yml`, this document and
  `scripts/intel-macos-signing.sh` (with its test). The workflows and this
  document are on both `main` and `intel-mac`; keep them alike. `main` needs
  `intel-mac.yml` too: GitHub only starts a workflow by hand from the default
  branch's copy.

Upstream's own workflows are disabled in this fork, and the sync disables any
new one that arrives.

## When a merge conflicts

The sync then fails, names the conflicting files and pushes nothing for that
branch (a conflict on `main` doesn't hold back `intel-mac`). Merge by hand:

```sh
git remote add upstream https://github.com/zeronsh/zeron.git  # once
git fetch upstream --tags

git switch intel-mac
git merge vX.Y.Z            # the newest release; resolve, commit
git push origin intel-mac   # builds and publishes

git switch main
git merge upstream/main     # resolve, commit
git push origin main
```

## Developer ID signing and notarization

In this fork's **Settings → Environments → apple-release**, add these secrets:

| Secret | Value |
| --- | --- |
| `MACOS_CERT_P12` | Base64 of a `.p12` export containing a valid **Developer ID Application** certificate and its private key. |
| `MACOS_CERT_PASSWORD` | The password used to export that `.p12`. |
| `AC_API_KEY_P8` | The complete PEM text of the App Store Connect API `.p8` key. |
| `AC_API_KEY_ID` | That API key's Key ID. |
| `AC_API_ISSUER_ID` | Its Issuer ID. |

The certificate requires Apple Developer Program access. An Apple Development
certificate or a public certificate without its private key cannot replace it.
Use GitHub's secret settings or `gh secret set --repo JulioAkaminee/zeron
--env apple-release NAME`; do not put the values in source files or logs.

The `package` job imports the identity into a temporary keychain and checks
notary authentication before packaging. The existing macOS packaging script signs
the engine and app, submits the app and DMG to Apple, and staples the tickets.
The Intel workflow then checks Gatekeeper acceptance and both tickets before
publication. A final step restores the keychain list and deletes the temporary
keychain and API key, including after a failed build.

With none of the five secrets configured, automatic releases continue with
ad-hoc signing and release notes say so. A partial or invalid configuration
fails before packaging. `require_signing=true` also fails if the secrets
are absent; it never silently produces an ad-hoc build.

## Validate without replacing a published version

Run `intel mac` with `build_only=true` to run the Intel dictation checks and
produce a DMG, app tarball and checksums as workflow artifacts. This leaves
the releases and update feed untouched. Also set `require_signing=true` when
validating Apple credentials and notarization.

Only a run with `build_only=false` publishes to the release and feed. A
previously downloaded app does not gain these changes until a new build is
installed; preparing the workflow does not sign existing release assets.

Local workflow checks:

```sh
python3 scripts/tests/test_intel_macos_signing.py
actionlint .github/workflows/intel-mac.yml
```

The signing tests simulate macOS tools to cover credential checks and cleanup.
Actual Developer ID signing and Apple acceptance must pass on the Mac runner.
