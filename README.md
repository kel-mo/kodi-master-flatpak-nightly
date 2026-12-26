# kodi-master-flatpak-nightly

Kodi master as a flatpak, built every night for x86_64 and arm64, and a quick
way to build a Kodi PR for both.

It builds the `xbmc-master` branch of
[kel-mo/tv.kodi.Kodi](https://github.com/kel-mo/tv.kodi.Kodi/tree/xbmc-master)
with Kodi moved to the head of master. That branch carries no patches that are
waiting to go into Kodi, and the only binary add-on it builds is
inputstream.adaptive, from its `Q` branch.

The build itself is described in
[kodi-piers-flatpak-nightly](https://github.com/kel-mo/kodi-piers-flatpak-nightly),
which holds the shared workflow. A change to that workflow on main reaches
these nights too.

## Build a PR

Run the workflow from the Actions tab with the number of an open xbmc PR for
master. The PR is merged into the newest master commit, and the run fails
early if it conflicts. A PR build starts from the last night's cache and never
saves its own.

## Install a build

Each run keeps `tv.kodi.Kodi-xbmc-master-<kodi>-<arch>-repo` for seven days,
with `-pr<number>` after `xbmc-master` for a PR. `<arch>` is `X64` or `ARM64`.
Unzip the download, then:

```
tar -xf kodi-repo.tar
flatpak remote-add --user --no-gpg-verify kodi-master "$PWD/repo"
flatpak install --user kodi-master tv.kodi.Kodi//xbmc-master
flatpak run --user tv.kodi.Kodi//xbmc-master
```

A PR build installs as `tv.kodi.Kodi//pr<number>`. All of them use the same
`~/.var/app/tv.kodi.Kodi` as any other Kodi flatpak, and Kodi master can
upgrade its databases, so back that folder up first.

## Good to know

Both architectures share this repo's 10 GB cache.

GitHub turns off scheduled workflows in a public repo after 60 days without
activity. If the nightly stops, enable it again from the Actions tab.
