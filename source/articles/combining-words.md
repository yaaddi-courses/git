# The words of combining and labelling work

**Covers:** merge, merge commit, conflict, conflicts, rebase, stash, tag, tags

## Bringing work together {#overview}
Work often happens on more than one line at once, and Git has short words for joining it, parking it and naming it. Here they are in plain language.

## Merge {#merge}
To merge is to bring the commits of another branch into the one you are on, with `git merge`.

## Merge commit {#merge-commit}
A merge commit has two or more parents. Git makes one when both branches have new commits, to record that the two lines were joined.

## Conflict {#conflict}
A conflict happens when two changes touch the same lines and Git cannot choose. You edit the file, stage it and finish the job.

## Conflicts {#conflicts}
Conflicts can appear during a merge, a rebase or a cherry-pick. `git status` lists the files that still need you.

## Rebase {#rebase}
To rebase is to replay your commits on top of another commit, which gives a straight history. Do it only with commits you have not shared.

## Stash {#stash}
The stash is a shelf for uncommitted changes. `git stash` puts them there and `git stash pop` brings them back.

## Tag {#tag}
A tag is a name fixed to one commit, such as `v2.0`. It does not move when you commit.

## Tags {#tags}
Tags mark releases. A plain `git push` does not send new ones, so push them by name or with `git push --tags`.

## A worked example {#example}
You finish a feature while a colleague updates `main`.

```bash
git switch main
git merge feature
git tag v1.1
git push origin main v1.1
```

Both branches had new commits, so Git makes a merge commit. If you had both changed the same line, Git would report a conflict and wait while you fix the file, run `git add` and commit. Then the tag names the result as version 1.1, and the push sends both the branch and the tag. Had an urgent task arrived halfway through your work, `git stash` would have parked the unfinished edits until you were ready again.

Which word you need depends on the question you have. If you want another branch's work in yours, merge or rebase. A merge keeps the shape of history, with its two lines and the point where they meet. A rebase rewrites your commits so the history reads as one line, which is why it belongs to work nobody else has yet.

If you only want to set work aside, the stash is enough, and it is meant to be short lived. If you want to remember an exact state, such as what you shipped on Friday, use a tag. A branch would move with your next commit, while the tag stays where you put it. Check your tags with `git tag`, and check what is parked with `git stash list`. Both lists cost nothing to read and save you from guessing.

## A common mistake {#mistake}
A common slip is treating a conflict as a failure. It is a question from Git, and you can always cancel a merge with `git merge --abort`.

## Key points {#key-points}
- Merge joins branches; rebase replays commits.
- A conflict needs your decision.
- The stash parks changes, and tags name commits.
