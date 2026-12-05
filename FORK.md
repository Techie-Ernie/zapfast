# This copy of ZapFast

A modified copy of [crmne/zapfast](https://github.com/crmne/zapfast) (MIT),
with a WhatsApp-style look, a Locked chats row, a resizable and pop-out video
call picture, a choice of pin lengths and colour options. The built-in updater
is off, since it would replace this copy with the original.

## Install a release

Download the archive and its `.sha256` file from this repository's Releases
page into one folder, then:

```sh
sha256sum -c zapfast-*.tar.gz.sha256
tar xzf zapfast-*.tar.gz
cd zapfast-*-x86_64-linux
packaging/install-user.sh ./zapfast
```

This installs to `~/.local` for your user only. Quit a running ZapFast first
(`zapfast quit`), and back up `~/.local/share/zapfast` and `~/.config/zapfast`
before moving between this copy and the original.

## Make a release

Push a tag starting `wa-v` from a commit on `whatsapp-ui`:

```sh
git tag wa-v2
git push origin wa-v2
```

The **Fork release** workflow formats, lints and tests it, builds in Debian 12
and publishes the archive with its checksum. The original project's workflows
are disabled on this repository.
