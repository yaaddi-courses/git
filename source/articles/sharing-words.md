# The words of sharing and looking around

**Covers:** clone, repo, upstream, pointer, detached HEAD, dry run, dry-run

## Copies, links and previews {#overview}
Git projects are shared between machines, and a handful of words describe the copies, the links between them and the safe ways to look before you act.

## Clone {#clone}
A clone is a full copy of a repository, history included. `git clone` makes one.

## Repo {#repo}
Repo is the everyday short form of repository: the project's files and their whole history.

## Upstream {#upstream}
The upstream of a branch is the remote branch it tracks. People also call the original project behind a fork upstream.

## Pointer {#pointer}
A pointer is a small reference to something else. A branch points to a commit, and `HEAD` usually points to a branch.

## Detached HEAD {#detached-head}
In a detached HEAD, `HEAD` points straight at a commit. You can look around, but new commits there belong to no branch until you create one.

## Dry run {#dry-run}
A dry run shows what a command would do and changes nothing. `git clean --dry-run` is a good habit before deleting.

## A worked example {#example}
You join a project and want to try an old version.

```bash
git clone https://example.com/team/app.git
cd app
git switch --detach HEAD~3
git switch -c try-old
```

The clone gives you the whole repo and a remote named `origin`. Switching with `--detach` puts you in a detached HEAD three commits back, where you can run the old code. Creating `try-old` gives that spot a branch, so any commit you make is kept. When the work is ready, `git push -u origin try-old` sends it and sets the upstream, and you can open a pull request from that branch.

The order of these steps is worth noticing. Looking comes first and changing comes second. A clone, a detached visit and a dry run cost nothing, because none of them alters work that others depend on. A push is the step that others can see.

Here is a second case. Your folder holds some build files that you no longer want. Run `git clean --dry-run -d` first, and Git lists what it would delete. Read the list. If a file on it matters, move it or stage it before you run the real command with `-f`. The preview takes a few seconds, while a deleted untracked file cannot be brought back by Git.

## A common mistake {#mistake}
A common slip is committing in a detached HEAD and switching away without creating a branch, which leaves the commit hard to find.

Another slip is mixing up the clone with the original. Commits you make in your clone stay there until you push them, so a colleague cannot see them yet.

If you are unsure where you are, `git status` answers it. It names the branch, or says that HEAD is detached, and it shows whether you are ahead of or behind the upstream. Reading those first lines before a push takes a moment and prevents most surprises.

## Key points {#key-points}
- A clone is a full copy; remotes are the copies you exchange work with.
- The upstream is the branch you track.
- Create a branch to keep work made in a detached HEAD.
