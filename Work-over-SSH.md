Keep a local project on the left and its server on the right. The remote
workspace can browse files over SFTP and run a shell over the same SSH connection.

## Open the server

1. Press **⌥⌘→** to add a pane on the right. In that pane, choose **+ → SSH**.
2. Enter the host, port and username. Choose a password, SSH agent, private key or keyboard-interactive login.
3. Verify the host fingerprint with the server administrator before trusting a new key. If a familiar server presents a changed key, stop and verify the change.
4. Browse to a folder you can read. Press **Control + backtick** to open **Terminal** and run `pwd` to confirm the shell's working directory.

Hiding Terminal keeps the shell running. Browsing to a new folder leaves the
shell where it was. To start fresh in the new folder, finish any running work,
choose **Close** in Terminal and reopen it. Disconnecting ends the shell.

## Copy a file

Select a sample file on the sending side. Press **⇧F8**, check the receiving
folder and press **Return**. Open **Operations** with **⌘J** on either side.
Use the **•••** menu on a row to pause, resume or cancel that item.

## Troubleshoot a connection or transfer

| Symptom | What to check |
| --- | --- |
| An alias works in Terminal but fails here | Run `ssh -G alias` in Terminal and enter the resulting hostname and port. Electro Goose connects directly and ignores OpenSSH config, including jump hosts. |
| **No route to host** on a local network | On macOS 15 or later, check **System Settings → Privacy & Security → Local Network** for Electro Goose or its launcher. |
| Browsing works but Terminal fails | The server must allow interactive shells and provide `/bin/sh`. An SFTP-only account can still browse. |
| Downloads work but uploads fail | Check write access and ask whether the server supports `hardlink@openssh.com`. Uploads require this extension. |
| A folder upload stopped partway | Inspect the destination first. Completed files remain there. Copy missing items separately or use a fresh folder name. **Retry** reuses the original paths and can hit the same conflict. |

Open **Logs** with **⇧⌘L** for details. Remove usernames, hostnames, paths
and credentials before sharing an error report.

[Connection settings](https://github.com/sanftwahre/electrogoose/blob/main/docs/guides/usage.md#remote-workspaces) · [Transfer controls](https://github.com/sanftwahre/electrogoose/blob/main/docs/guides/usage.md#manage-transfers) · [Wiki home](https://github.com/sanftwahre/electrogoose/wiki)
