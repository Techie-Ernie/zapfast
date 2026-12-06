# This copy of ZapFast

A modified copy of [crmne/zapfast](https://github.com/crmne/zapfast) (MIT),
with a WhatsApp-style look, a Locked chats row, a resizable and pop-out video
call picture, a choice of pin lengths and colour options. The built-in updater
is off, since it would replace this copy with the original.

## Install a release

You need x86_64 Linux with glibc 2.35 or newer, the PipeWire and ALSA
libraries, and a Wayland or X11 desktop. This repository is private, so sign in
to GitHub first (`gh auth login`, or your browser).

If ZapFast is running, quit it and back up your data:

```sh
zapfast quit
tar czf ~/zapfast-backup.tar.gz -C ~ .local/share/zapfast .config/zapfast
```

Skip both commands if you have never run ZapFast on this computer. The backup
holds your chats, so keep it private.

Then, in a terminal:

```sh
mkdir zapfast-install
cd zapfast-install
gh release download --repo Techie-Ernie/zapfast --pattern 'zapfast-*'
sha256sum -c zapfast-*.sha256
tar xzf zapfast-*.tar.gz
cd zapfast-*-x86_64-linux
packaging/install-user.sh ./zapfast
```

Without `gh`, download the `.tar.gz` and `.sha256` files from the
[latest release](https://github.com/Techie-Ernie/zapfast/releases/latest) into
an empty folder and start at `sha256sum`. Stop if that check does not print
`OK`.

This installs for your user only: the program as `~/.local/bin/zapfast`, with a
launcher entry and icon under `~/.local/share`. Open ZapFast from your
application launcher. If you also have a system package of ZapFast, typing
`zapfast` in a terminal may still run that one; run `command -v zapfast` to
see which.

## Update

The built-in updater is off. To update, repeat the steps above with a new,
empty folder.

## Uninstall

Turn off starting ZapFast at login if you enabled it, quit ZapFast, then:

```sh
rm ~/.local/bin/zapfast
rm ~/.local/share/applications/zapfast.desktop
rm ~/.local/share/icons/hicolor/scalable/apps/zapfast.svg
```

Your chats and settings stay in `~/.local/share/zapfast` and
`~/.config/zapfast`.

## Build from source

Install [rustup](https://rustup.rs) and the build dependencies. On Arch:

```sh
sudo pacman -S --needed base-devel alsa-lib pipewire clang libxkbcommon wayland cmake perl
```

On Debian 13, Ubuntu 24.04 or newer:

```sh
sudo apt install build-essential pkg-config cmake perl clang libclang-dev libasound2-dev libpipewire-0.3-dev libxkbcommon-dev libwayland-dev libgl1-mesa-dev
```

Then:

```sh
gh repo clone Techie-Ernie/zapfast -- --branch whatsapp-ui
cd zapfast
cargo build --release --locked
packaging/install-user.sh
```

rustup picks up the compiler version in `rust-toolchain.toml`. Quit and back up
as above before installing over a copy you have used.

## Make a release

Push a tag starting `wa-v` from a commit on `whatsapp-ui`:

```sh
git tag wa-v2
git push origin wa-v2
```

The **Fork release** workflow formats, lints and tests it, builds in Debian 12
and publishes the archive with its checksum. The original project's workflows
are disabled on this repository.
