# Hjortron releases

**This repository holds signed releases of Hjortron, and the workflow that builds them.** The source is private. A Hjortron Pi and the Hjortron app on Windows download their updates from the releases here, and install only files signed with the release key below.

## The release key

```
bdXLxfX3NQQSHO+zCQBpV4+eJF0UK64/SzgNO/0YrKw=
```

**Don't trust this line alone.** Whoever controls this GitHub account can change it. The fingerprint to trust is the one in the owner's password manager. A Pi shows the fingerprint of the key it trusts on its Server page.

## What a release holds

| File | For |
|---|---|
| `hjortron_0.N.0_linux_arm64` | the Pi's server program |
| `hjortron-touch_0.N.0_linux_arm64` | the Pi's touch screen |
| `hjortron_0.N.0_windows_amd64.zip` | the Windows app, with its card writer |
| `hjortron-release.json` and `.sig` | what the Pi checks: the version, the commit, and each program's size and SHA-256 |
| `SHA256SUMS` and `.sig` | the SHA-256 of every file above, for the Windows app |

During a change of release key, `hjortron-release.json.sig.next` and `SHA256SUMS.sig.next` hold the signatures by the next key.

Each `.sig` is an Ed25519 signature of the file's bytes, in base64, made by `gunimsign` (github.com/marrasen/gunim). To check one by hand, with the public key in `key.txt`:

```sh
{ printf '\x30\x2a\x30\x05\x06\x03\x2b\x65\x70\x03\x21\x00'; base64 -d key.txt; } > key.der
base64 -d hjortron-release.json.sig > sig.bin
openssl pkeyutl -verify -pubin -keyform DER -inkey key.der -rawin -in hjortron-release.json -sigfile sig.bin
```

## How a release is made

1. The owner tags a commit on `main` of the private source, with a section for the tag in its `CHANGELOG.md`.
2. The owner starts **Actions → Release → Run workflow** here, with the version, a number alone such as `33`, and the commit they reviewed. The workflow makes the tag of it, `v0.33.0`. It refuses a tag that doesn't point at that commit, a commit not on `main`, and a tag with no section in `CHANGELOG.md`.
3. The workflow builds on GitHub's own runners, never on a runner of the owner's. The build job runs in the environment `source`, which holds only a read-only key to the source. The run check holds no secret. It checks that each program of a real release holds the public key in the variable `HJORTRON_KEY`, and the next key in `HJORTRON_NEXT_KEY` while that is set. The build checks the same. The publish job runs in the environment `release`, which holds the signing key and waits for the owner's approval, but only when it publishes: a dry run never enters `release` and never sees the key. It runs no code from the source: only `gunimsign`, at a version written in the workflow, built with a Go from go.dev that is checked against a SHA-256 written in the workflow. It checks each signature against `HJORTRON_KEY`.
4. The run waits on its page for the owner's **Approve**. Before approving, the owner checks the run's title, "Release VERSION from COMMIT". By then the build job has checked that the tag points at that commit on `main`. The run refuses a version that isn't above every release out already. Only then does the publish job get the key.
5. It signs the files, and publishes the release as the latest. Immutable releases then stop its files and tag from changing.
6. If the owner wants to check a release, they rebuild it on a PC of their own with `scripts/release-rebuild.sh v0.N.0` from the source, from a checkout they trust. It checks the signatures, lists the commits since the release before, then builds in a throwaway container with no login and must give the same bytes. The owner decided on 2026-12-13 not to run it for each release.

The build's own output never reaches the public log: a failed build says only that it failed. The log shows the tag, the commit, the Go version, and each file's size and SHA-256.

**While a run is under way,** the unsigned files pass from one job to the next as the run's artifact, which anyone signed in to GitHub can download. The last job, `cleanup`, deletes it as soon as the others end, whether they passed or failed. It holds no secret, and may only delete a run's files. If a run is cancelled before `cleanup` runs, GitHub deletes the artifact after a day.

## This repository's settings

- **Actions:** only actions created by GitHub, each pinned to a full commit (Settings → Actions → General). Workflow permissions: read repository contents, and GitHub Actions may not create or approve pull requests.
- **No self-hosted runner.**
- **Environment `source`:** holds the secret `SOURCE_DEPLOY_KEY`. Only `main` may use it.
- **Environment `release`:** holds the secret `HJORTRON_SIGN_KEY`. Only `main` may use it, and the owner is its one required reviewer: each run waits for the owner's **Approve** before the publish job gets the key. **Allow administrators to bypass** is off. During a change of key, also the secret `HJORTRON_SIGN_KEY_NEXT`.
- **Repository variable `HJORTRON_KEY`:** the release key's public half. The build and the publish job both read it.
- **Repository variable `HJORTRON_NEXT_KEY`,** only during a change of key: the next key's public half. Both the build and the publish job read it, so it belongs to the repository, not to an environment.
- **Ruleset on `main`:** no force push, no deletion.
- **Immutable releases:** on, so a published release's files and tag can't change, only be deleted.
