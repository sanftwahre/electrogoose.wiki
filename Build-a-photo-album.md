Use Media Mode to pick favorites from a local folder while leaving your
original photos and videos in place.

1. Press **⇧⌘M** and open your photos in **Source** on the left.
2. Press **⇧⌘P**, run **Choose Destination Folder** and pick a different folder, such as `Weekend picks`. Check the path above **Destination**.
3. Use **↑** and **↓** in Source to review the files. Press **F** to toggle Cinema Mode.
4. Press **F8** to copy a favorite and advance to the next media file. In Media Mode, F8 always copies from Source, even when Destination has focus.
5. Press **⇧⌘M** again to return to your regular workspaces.

## What happens to a duplicate?

Suppose you pick `lake.jpg` and the album already contains that name.

| Album contents | Result |
| --- | --- |
| The two files have identical bytes | The selection advances without creating a copy or an undo entry. |
| The two files differ | The existing photo stays in place. The new copy gets the first available numbered name, starting with `lake_1.jpg`. |

## Undo a pick on macOS

**F7** moves the last eligible media copy and any generated video JSON file
to Trash after verifying the outputs. Check the last successful copy first.
If you just skipped an identical photo, F7 can still undo the **previous**
pick. The undo history lasts for the window session and excludes ordinary
workspace copies.

[Video and Compy settings](https://github.com/sanftwahre/electrogoose/blob/main/docs/guides/usage.md#compy-video-settings) · [Copy and undo details](https://github.com/sanftwahre/electrogoose/blob/main/docs/features/media/copy.md) · [Wiki home](https://github.com/sanftwahre/electrogoose/wiki)
