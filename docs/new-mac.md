# Moving the maintainer setup to a new Mac

The code is on GitHub. This page lists what is not: the secrets, the test
VMs and the benchmark account, in the order to set them up. It is for the
maintainer's Mac; a contributor only needs the build steps in
[README.md](../README.md).

## 1. Tools and the repo

1. Follow "Build it on a Mac" in [README.md](../README.md): Xcode Command
   Line Tools, Homebrew, Node, Rust (the repo pins its own version in
   `rust-toolchain.toml`) and the brew tools.
2. Install Lume (the VMs) with its installer from
   [trycua/cua](https://github.com/trycua/cua) (`libs/lume`), and
   `brew install gh`, then `gh auth login`.
3. Clone `vocetlabs/dictation-app` and `vocetlabs/dictation-bench`.
4. In `dictation-app`, once per clone and once per Mac:

   ```sh
   scripts/install-hooks.sh     # push guard and gate
   scripts/make-dev-cert.sh     # local signing certificate
   npm ci
   scripts/gate.sh              # should pass before anything else
   ```

5. Agent logins: Claude Code, Codex, Orca and Gemini (`agy`).

## 2. Secrets (the owner moves these by hand)

None of these are in the repo, and agents never read them. Move them with
Keychain Access, AirDrop or a USB drive, never through GitHub, chat or email.

| Secret | Where it lives | How to move it |
| --- | --- | --- |
| Updater signing key and its password | Login Keychain, services `dictation-app-updater-key` and `dictation-app-updater-password` | Add both from the owner's backup ([releasing.md](releasing.md#the-update-key-done-by-the-owner-2026-11-02)). Losing it means no tester can update. |
| Developer ID certificate | Login Keychain (My Certificates) | Import the `.p12` backup, then check with `security find-identity -v -p codesigning` ([releasing.md](releasing.md#1-the-certificate)). |
| Notarisation profile `vocet-notary` | Login Keychain | Run `xcrun notarytool store-credentials vocet-notary ...` again ([releasing.md](releasing.md#2-the-notarisation-credential)). |
| PostHog key and Sentry DSN | Login Keychain, `dictation-app-posthog-key` and `dictation-app-sentry-dsn` | `security add-generic-password ... -w` ([releasing.md](releasing.md#the-telemetry-keys-owner-once)). |
| OpenRouter key for evals | Login Keychain, `com.dictationapp.eval` / `openrouter-api-key` | Add it again, or make a new key. |
| VM ssh key | `~/.ssh/dictation_vm_ed25519` (and `.pub`) | Copy both files; `chmod 600` the private one. |

Check before the first release: `scripts/release.sh <version>` (the dry run)
names any item that is missing before it builds.

## 3. Test VMs

The e2e tests clone `dictation-vm` and `dictation-vm-2` from the golden
image `dictation-vm-golden` ([tests/e2e/README.md](../tests/e2e/README.md)).

- Fastest: copy the golden image folder (`~/.lume/dictation-vm-golden`,
  about 22 GB) to the same path on the new Mac. The test runs clone the
  others from it.
- Then run `E2E_VM=dictation-vm scripts/e2e-main.sh <sha of main>` once and
  check it passes.

## 4. Benchmark account

Timed benchmark runs use a separate Standard macOS user, `vocetbench`, on a
quiet machine. Create the user again and set up `dictation-bench` in it as
its README describes. Copy `dictation-vm-bench` only if you still need it.

## 5. Before the old Mac is wiped

- No local-only branches: `git branch -vv` shows none ahead of `origin`.
- Every milestone spec is on `main`.
- The local models in `~/Library/Application Support/com.dictationapp.desktop/models`
  are on Hugging Face (`vocetlabs/orukqwen-asr-1.7b-gguf`) or are downloaded
  again by the app.
