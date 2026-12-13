# scoop-heatsync

scoop bucket for [heatsync-tui](https://github.com/mellen9999/heatsync-tui) (terminal multichat) and [heatsync-chat](https://github.com/mellen9999/heatsync-chat) (desktop window): twitch, kick and youtube chat. windows 64-bit.

## install

```powershell
scoop bucket add heatsync https://github.com/mellen9999/scoop-heatsync
scoop install heatsync-tui
heatsync-tui --version
```

the desktop app:

```powershell
scoop install heatsync-chat
```

the exes aren't code-signed, so windows may say "protected your pc": more info, then run anyway. scoop checks each download against the sha256 in the manifest.

update: `scoop update heatsync-tui` (or `scoop update *`)

## maintainers

`heatsync-tui.json` is written by heatsync-tui's `packaging/taps.sh` at each release (`sh packaging/taps.sh push`). `checkver` + `autoupdate` still work for a bump by hand: `scoop checkver heatsync-tui -u`. every push runs `.github/workflows/test.yml`: each manifest's download is checked against its hash, and heatsync-tui must run and say its version.
