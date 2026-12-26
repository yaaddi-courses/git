# Options you will meet in everyday commands

**Covers:** -p, -u, --continue, --ff-only, --recurse-submodules, --bare, --depth, .gitattributes

## Small switches, real effects {#overview}
A Git command often changes its behaviour with a short switch or a long option. You do not need to memorise every one. It is enough to recognise the common ones and to read what they do before you run them. This article walks through eight that appear in the course, each with the command it belongs to.

## -p {#p}
With `git log`, the option `-p` adds the changed lines under each commit. The plain log tells you who, when and why. With this option you also see what. Combine it with `-n 1` to look at just the latest commit.

## -u {#u}
The meaning depends on the command. In `git push -u origin feature`, it records the remote branch your branch tracks, so later pushes need no arguments. In `git stash -u`, it also sets aside new files that Git does not track yet.

## --continue {#continue}
A rebase, merge or cherry-pick stops when it meets a conflict. After you edit the files and stage them, this option tells Git to carry on. Its partner, `--abort`, gives up and returns to the starting point.

## --ff-only {#ff-only}
A fast-forward moves a branch straight ahead. With this option, `git pull` or `git merge` does that and nothing else. If both sides have new commits, the command fails and leaves your branch alone, so you can decide what to do.

## --recurse-submodules {#recurse-submodules}
A plain clone leaves submodule folders empty. Cloning with this option fills them at the commits the parent repository recorded.

## --bare {#bare}
A bare repository holds the history and no working files. Servers often use one as the shared copy that everyone pushes to and fetches from.

## --depth {#depth}
A clone normally brings the whole history. With `--depth 1` it brings only the newest commit, which is quicker for a build machine that just needs the files.

## .gitattributes {#gitattributes}
This file, kept in the repository, sets rules for matching paths. Git LFS writes its patterns there, so everyone who clones gets the same rules.

## A worked example {#example}
You set up a project that includes a shared library and some video files.

```bash
git clone --recurse-submodules https://example.com/team/app.git
cd app
git switch -c add-intro
git lfs track "*.mp4"
git add .gitattributes intro.mp4
git commit -m "Add intro video"
git push -u origin add-intro
git log -p -n 1
```

The clone brings the library with it. The new pattern goes into `.gitattributes`, which is committed along with the video. The push sets the upstream, and the last command shows the changed lines of your commit, where you can see that the video is stored as a small pointer. Next time, a plain `git push` is enough on this branch.

## A common mistake {#mistake}
A common slip is assuming a letter means the same thing everywhere. `-u` for a push and `-u` for a stash are different. When unsure, read the help for that command, for example `git help stash`, before you run it.

## Key points {#key-points}
- An option changes what one command does, and the same letter can differ between commands.
- `--continue` carries on after a conflict, and `--ff-only` refuses anything but a fast-forward.
- `--recurse-submodules`, `--bare` and `--depth` shape what a clone contains.
