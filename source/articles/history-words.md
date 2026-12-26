# The words of saving work

**Covers:** commit, commits, staged, staging, tracked, untracked, snapshot, hash

## From a folder to a history {#overview}
A few words come up every time you save work with Git. Once they are clear, most messages Git prints become easy to read. Let's follow a file from your folder into the history.

## Commit {#commit}
A commit is one saved step in the history. It records the files as they were staged, who saved them, when, and a message. The same word is the verb: you commit your work with `git commit`.

## Commits {#commits}
A project's history is its commits, each pointing to the one before. You can read them with `git log`, compare any two, or go back to an older one.

## Staged {#staged}
A staged change is one you have added to the staging area. It will be part of the next commit, while other edits wait.

## Staging {#staging}
Staging is the act of choosing what goes into the next commit, usually with `git add`. It lets you save one topic at a time.

## Tracked {#tracked}
A tracked file is one Git already knows. Git notices when you change it.

## Untracked {#untracked}
An untracked file sits in your folder, but Git has never been told about it. It enters the history only after you add and commit it.

## Snapshot {#snapshot}
Each commit holds a snapshot: the state of all tracked files at that moment. Unchanged files are reused, so snapshots stay small.

## Hash {#hash}
A hash is an ID calculated from content. Git uses hashes to name commits, so two copies of a project agree on which commit is which.

## A worked example {#example}
You create `notes.txt` in a project.

```bash
git status
git add notes.txt
git commit -m "Add notes"
git log --oneline
```

At first `git status` lists the file as untracked. After `git add`, it is tracked and staged. After the commit, the history holds a new snapshot, and `git log --oneline` shows the start of its hash next to the message "Add notes". Edit the file again and `git status` reports it as modified but not staged. You decide when that edit joins the history, by staging it and committing once more. Two commits now tell the story in order, and either one can be looked at later.

It helps to picture three places. The first is your folder, where files are edited and may be tracked or untracked. The second is the staging area, a short list of what goes in next. The third is the history, where snapshots are kept under their hashes. A file moves from left to right, one deliberate step at a time.

That order gives you control. Suppose you fixed a spelling mistake and also started a new chapter. Stage only the fixed file and commit it with a message about spelling. The new chapter stays in your folder, not staged, until it is ready. A reader of the history then sees one topic per commit, which makes a mistake far easier to find and undo later.

## A common mistake {#mistake}
A common slip is thinking that saving a file in your editor saves it in Git. Git keeps a version only after you stage and commit it.

## Key points {#key-points}
- A commit is a snapshot with a message, named by a hash.
- Staging picks what goes into the next commit.
- New files are untracked until you add them.
