# nightly

Rolling development builds of the `main` branch of
[Ze](https://github.com/ze-software/ze), published at
<https://nightly.ze-software.net/>. The daily site holds only the latest build
and is overwritten each night: no GitHub Release or tag is made for it. When a
build should remain downloadable, `.github/workflows/prerelease.yml` saves an
unsigned GitHub Pre-release in this repository carrying both Linux archives and
the matching Ze source archive.

## What the site holds

| Path | Holds |
|------|-------|
| `index.html`, `index.json` | One entry per project: version, commit, build date and link |
| `ze/` | Ze's preview build of `main` under fixed names: `ze-linux-amd64.tar.gz`, `ze-linux-arm64.tar.gz`, the homepage router lab's stripped copy of the arm64 archive (`ze-linux-arm64-lab.tar.gz`, which only the lab downloads) and its two configs, the preview manifest, `build.json`, `SHA256SUMS` and a page describing the build |
| `router-lab/` | The emulator SDK and the image the homepage router lab loads, in one directory named by the lab build identity, with their licence and notice files, `build.json`, `SHA256SUMS` and a page |

Check a download before you unpack it:

```sh
curl -fsSO https://nightly.ze-software.net/ze/SHA256SUMS
curl -fsSO https://nightly.ze-software.net/ze/ze-linux-amd64.tar.gz
sha256sum --check --ignore-missing SHA256SUMS
```

The site is written by `third_party/unkernel/nightly.py` of the Ze commit
being built; Ze's `third_party/unkernel/README.md`, "Publish the nightly
site", describes every file. The repository holds only the workflows and this
README: the site is deployed as a GitHub Pages artifact, so no build output
is ever committed.

## How it is built

`.github/workflows/nightly.yml` runs once a day. It builds Ze when the tip of
`main` differs from the commit the live `ze/build.json` names, and the router
lab when its lab build identity (the checksums of the emulator runtime, the
image recipe and the launcher) differs from the live `router-lab/build.json`.
A project that is current, or whose build fails, keeps its live files, and a
failed build fails the run. When no project's files changed, the run deploys
nothing and says that the build is current.

Start a run by hand, for the tip of `main` or for a chosen Ze commit (its
full 40-digit id):

```sh
gh workflow run nightly.yml --repo ze-software/nightly
gh workflow run nightly.yml --repo ze-software/nightly -f commit=<full commit id>
```

GitHub disables a schedule after 60 days without activity in the repository;
a run started by hand re-arms it.

## Saved pre-releases

`.github/workflows/prerelease.yml` runs only when started by hand. It builds
and checks the Linux `amd64` and `arm64` preview archives from the chosen
`ze-software/ze` tag or commit (defaulting to `main`), packs the exact Ze
source tree with `git archive` into `ze-<version>-source.tar.gz`, and attaches
both binary archives, the source archive, `manifest.json`, and `SHA256SUMS` to
a new GitHub Pre-release (`--prerelease --latest=false`) in this repository.
Because the source archive travels with the binaries, saved snapshots remain
complete and repeatable even if `ze-software/ze` git history changes later.

```sh
gh workflow run prerelease.yml --repo ze-software/nightly
gh workflow run prerelease.yml --repo ze-software/nightly -f ref=<tag or commit>
```

## Who controls what the homepage runs

The homepage of <https://ze-software.net/> imports the router lab's SDK from
this site and boots its image, and the guest downloads Ze from it. The SDK
runs as script of the homepage's own origin. Whoever can change this site can
therefore change what runs in a visitor's browser: anyone with write access
to this repository (the workflow), anyone who can land a commit on Ze's
`main` (the code built and the publication script), and GitHub, which runs
the build and serves the site. The checksums detect a damaged download, not
a hostile build.
