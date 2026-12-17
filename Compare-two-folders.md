Suppose you keep a project in `Drafts` and send finished files to `Delivery`.
You want to know which files are missing and whether two copies of
`brief.pdf` are byte-for-byte identical.

## Check the listings

1. Open `Drafts` on the left and `Delivery` on the right. You can also use a [connected SFTP folder](https://github.com/sanftwahre/electrogoose/wiki/Work-over-SSH) on one side.
2. Match the hidden-file settings in both panes. **⇧⌘.** toggles hidden items in the focused workspace.
3. In `Drafts`, press **⇧⌘P**, run **Compare Workspaces** and choose `Delivery`.
4. Review the names, types, sizes and modification times. If you see an incomplete listing warning, load the rest of the folder and compare again.

The comparison only reads the visible entries in each folder. To check
inside a matching pair of subfolders, open both subfolders and repeat.

## Check the bytes

Two files can have the same size and timestamp and still differ. Run
**Compare File Contents by SHA-256** from the palette to read and compare
same-size regular files. Look for **SHA-256 match** or **Different contents**
beside `brief.pdf`. **Could not verify** means the comparison failed.
Reading remote files over SFTP can take time. **Esc** cancels further work.

## Copy a missing file

Return to `Drafts`, select the file and press **⇧F8**. Check the path to
`Delivery` and press **Return**. Open **Operations** with **⌘J** to check
the result. If a file already occupies that name, the ordinary copy leaves
it in place. Choose another folder or rename the local source before retrying.

[Workspace copy shortcuts](https://github.com/sanftwahre/electrogoose/blob/main/docs/features/shortcuts/files.md#what-f8-does-while-browsing) · [Wiki home](https://github.com/sanftwahre/electrogoose/wiki)
