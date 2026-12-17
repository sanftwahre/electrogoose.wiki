**Electro Goose** is a keyboard-first file manager built with Rust and GPUI.
Keep a local folder in one pane and an SFTP folder in another, or use Media
Mode to pick photos and videos for an album.

[Run on macOS](https://github.com/sanftwahre/electrogoose#run-on-macos) · [User guide](https://github.com/sanftwahre/electrogoose/blob/main/docs/guides/usage.md) · [Keyboard shortcuts](https://github.com/sanftwahre/electrogoose/blob/main/docs/features/shortcuts/README.md)

![Local folders beside a remote folder and its SSH terminal](https://raw.githubusercontent.com/sanftwahre/electrogoose/main/assets/electro-goose-window.png)

## Try a split view on macOS

1. Open a local folder with a sample file, then press **⌥⌘→** to add a workspace on the right.
2. In the right pane, press **⌘L**, enter a different folder path and press **Return**.
3. Press **⌥←** to return to the first pane. Select a file and press **⇧F8** to review the destination. Press **Esc** to cancel or **Return** to copy.
4. Open **Operations** with **⌘J** to see the result in either workspace.

With two workspaces, **F8** copies immediately to the other folder, even
when its tab is minimized. Use **⇧F8** whenever you want to check the path first.
Hold **Fn** if the function row controls media playback.

## Walkthroughs

- [Compare two folders](https://github.com/sanftwahre/electrogoose/wiki/Compare-two-folders) before copying missing files.
- [Work over SSH](https://github.com/sanftwahre/electrogoose/wiki/Work-over-SSH) to browse a server, open a shell and troubleshoot a transfer.
- [Build a photo album](https://github.com/sanftwahre/electrogoose/wiki/Build-a-photo-album) while keeping the originals in place.

## Reference

| I want to… | Start here |
| --- | --- |
| Restore a layout for each project | [Save and reopen workspaces](https://github.com/sanftwahre/electrogoose/blob/main/docs/guides/usage.md#save-and-restore-a-layout) |
| Search a folder tree by name or pattern | [Find files and folders](https://github.com/sanftwahre/electrogoose/blob/main/docs/guides/usage.md#find-files-and-folders) |
| Connect to a server | [Open an SFTP workspace](https://github.com/sanftwahre/electrogoose/blob/main/docs/guides/usage.md#remote-workspaces) |
| Run a shell in the folder I'm browsing | [Logs and terminal](https://github.com/sanftwahre/electrogoose/blob/main/docs/guides/usage.md#logs-and-terminal) |
| Check a partial upload or retry a transfer | [Manage transfers](https://github.com/sanftwahre/electrogoose/blob/main/docs/guides/usage.md#manage-transfers) |
| Sort photos and videos into an album | [Media Mode](https://github.com/sanftwahre/electrogoose/blob/main/docs/guides/usage.md#media-mode) |

## Get help

Press **⇧⌘P** to find a command by name. Press **⌥⌘K** to see or change
your shortcuts. If something breaks, [check existing issues](https://github.com/sanftwahre/electrogoose/issues)
and remove private paths and server details from any screenshots or logs you share.
