This documents what `tcup` _will_ do, not what it actually does yet.  :)

# The competition

Primary git commands:

- git init
- git clone
- git add
- git remove
- git status
- git commit
- git branch
- git checkout
- git log
- git diff
- git show
- git pull
- git push
- git fetch
- git merge
- git remote
- git rebase
- git revert
- git reset
- git stash

## Goals

* Be 100% compatible with an arbitrary git repository.  Being less _functional_ is allowed (if we optionally rely on tcup-specific metadata, for example), but we should never be broken or outright useless.
* Be a 100% replacement for git.  It should be possible to do anything git can do, without even having git installed.
* Steer users towards doing the most useful thing.
* Try to avoid reusing common verbs with multiple meanings.
* Definitely try to avoid reusing git command names for different uses.
* Really, try to avoid Git's porcelain terminology. Look at how other VCSes work and try to map those onto git's plumbing concepts.
* Paired verbs should work in parallel ways.

## Particular git problems

* Weird subsyntax: push/pull, `git pull origin master` vs `git merge origin/master`
    * Even more of a problem: file-vs-commit-vs-branch is often ambiguous and requires a `--` somewhere.  Ideally, avoid ever allowing this to happen
* Awkward to programmatically get some simple things: current branch, list of changed files
* Some short options reused for different things, or not reused
* git doesn't try very hard to do something useful; e.g., `git add` with no args just prints an error
* Human-friendly questions that don't map well to the DAG are hard to answer
    * git doesn't remember where a branch "came from", making some history traversal particularly awkward
    * What branches have I published?  What can I safely rebase?
* stage vs cache vs index
* Multi-stage tasks (rebasing, merging) don't try very hard to stop you from doing unusual things 
* Too much overloading: `git reset`, `git checkout` each do half a dozen very different things
* Output is sometimes cryptic to the point of being line noise; e.g. the following useful exchange:

        eevee@jarooda ~/rc.git ⚘ git pull --ff-only
        remote: Counting objects: 38, done.
        remote: Compressing objects: 100% (33/33), done.
        remote: Total 33 (delta 21), reused 0 (delta 0)
        Unpacking objects: 100% (33/33), done.
        From git.veekun.com:rc
           de88fa2..f4ed310  master     -> origin/master
        Updating de88fa2..f4ed310
        Fast-forward
         .XCompose | 109 +++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++--------
         .ackrc    |   3 +++
         .vimrc    |  44 ++++++++++++++++++++++++++++++++++++++++----
         .zshrc    |  27 +++++++++++++++++++++------
         4 files changed, 165 insertions(+), 18 deletions(-)

    The first few lines tell me something is going on, but hell if I know what.  The diffstat is useful, but what I really wanted to know was just how many commits I got, and I'm not sure if any of these numbers tell me that.  Clearly fewer than 38.  Or 33.  21?

## Particularly problematic git commands

- `git rebase`
    - 'forward-port local commits blah blah blah'. it is too magical. split up this thing's many moods.
    - tcup squash rev..range; tcup stir up-to-rev (interactive rebase); tcup transplant... need i go on?
    - expand `tcup amend` to allow amending an arbitrary commit, so no need for "fixup!" silliness; lots of warnings of course
    - i can't change my mind on a `rebase -i` order partway through, after discovering that i put two commits in the wrong order, and have to start from scratch and recreate all my changes
        - for that matter, i wish i could see the reflog visually
    - wouldn't mind a visual representation of how the proposed stack together, either (detect how badly each might conflict?)
- `git revert`
    - annoying because every other VCS means 'give me a pristine copy of this file', not 'reverse this commit'
    - `git checkout` means multiple things and this is none of them
- `git reset`
    - this command apparently has erectile dysfunction - soft, mixed, hard???  it all makes sense if you read the manpage but the ultimate effects seem thoroughly unrelated

## Common tasks that aren't cleanly handled

* Do anything while I have work in progress
* Compare current branches to remotes (and possibly delete junk ones)
* I did this work on the wrong branch, oops!
* Have a stash per branch

## Steal from these

* [legit](http://www.git-legit.org/)


# tcup UI

## Basic workflow

### `tcup new`

Equivalent to `git init`.

Should also touch and stage a `.gitignore` file?

Should prompt for first-time setup if you don't have a `.gitconfig`?

### `tcup stage`

Adds files to the staging area.

With no arguments, should show a TUI for adding files and optionally breaking them down into patches.

Should refuse to stage conflicted ("unresolved"?) files containing conflict markers that we think we put there.

Should also refuse to stage ignored files.

`tcup stage -i` -- explicitly use interactive mode.

`tcup stage {files...}` -- stage named files, non-interactively.

`tcup stage -a` -- stage everything that's not ignored.

`tcup stage -k` -- stage everything that's already tracked.  (i.e., "known")

### `tcup unstage`

Opposite of `tcup stage`.  Like `git reset --mixed`.

### `tcup ignore`

Launches a TUI that looks through your untracked junk and helps you add stuff to your .gitignore so you never see it again?  Or maybe that should be part of a little crappy file-browser interface.

Should also do the Right Thing for ignoring already-tracked files, i.e. `--assume-unchanged` with some loud angry caveats.

### `tcup status`

Boring.

Should mention the state of the repo as well, i.e., if we're in the middle of a merge or a rebase.  (And from what to what.)  Avoid "not on any branch" if at all possible.

Should have batch and json modes; scraping this in git is a pain in the ass.

### `tcup commit`

Not too different from git.

`tcup commit -i` -- Do `tcup stage -i` and immediately prompt for a commit message.

## Reviewing changes

### `tcup log`

TUI kinda like `tig`'s log.

### `tcup diff`

Should show a _three-way diff_ of working tree, stage, and `HEAD`.

Should do something useful in the middle of a conflict.

`tcup diff {commit}` -- Equivalent to `git show {commit}`, which is different from `git diff {commit}`!  Use `tcup diff {commit}..` if you want the latter behavior.

`tcup diff {commits...}` -- Show a combined diff of all given commits stacked together, i.e., what you'd get if you rebased them together.


## Playing nice with others

### `tcup server`

Manage remotes.  `gh:` is recognized as a github pseudo-protocol.  `gh:foo` will try to find a project named "foo"; it should look through your own accounts first, then all non-forks, and give up if there are multiple matches.  (Also support bitbucket later.)

`tcup server github add gh:tcup` -- Register a new remote.  Note the `noun verb` syntax, different from `git remote`.  Also, this should perform an immediate fetch of the new remote.

`tcup server github default` -- Mark the server as the default for pushing and pulling.

### `tcup push`

Push this branch to its upstream.  If there's no upstream given, push to the default server, create the branch, and set that as the upstream.

TODO arguments etc

### `tcup pull`

TODO this is all up in the air; pushing and pulling are hard, suggestions welcome

Update this branch's upstream branch.  Update `HEAD` _iff_ it's pristine and fast-forwardable.

`tcup pull -a` -- Fetch from all servers.  Fast-forward all branches with upstreams, when possible.

`tcup pull [branch...]`
`tcup pull --from={remote} [branch...]`
`tcup pull [remote-branch...]`

TODO there's a problem here: `foo/bar` as a branch name might be a remote followed by a branch, or a branch name with a slash in it.

### `tcup sync [remote...]`

Try hard to make everything local and upstream match, pushing and pulling as necessary.  Fast-forwards only; don't try to merge or rebase.

Branches and servers should be markable as not-for-syncing-by-default.

### `tcup browse {url}`

TUI browser that allows examining any arbitrary repo, remote or not.

Should also have some scripting-friendly commands for examining particular objects one at a time.

TODO perhaps this should allow specifying an object as a start point?

### `tcup serve`

Launch an HTTP repository browser.  It should be super-cool, URL-compatible with gitweb (with redirects in ludicrous cases), able to run independently, and capable of being cloned directly.

## Branching

### `tcup branch`

List branches.  Should show their state, too: upstreams, whether they're behind, etc.  (XXX: Should listing be a separate `tcup branches` command?  Or perhaps something more flexible for examining the repo, even...?)

`tcup branch {name}` -- Create a new branch based on `HEAD` and check it out.

`tcup branch {name} from {commit}` -- Create a new branch based on an existing commit and check it out.  DO NOT set upstream.  (XXX: Seems this is a good candidate for `git reset --hard`, paralleling the below?  Ought to require a `-f` or something.)

`tcup branch {name} track {remote-branch}` -- Create a new branch from a remote branch (not an arbitrary commit!) and set its upstream.  Or, if the branch exists, set its upstream.

`tcup branch {remote-branch}` -- Shortcut for the above.

`tcup branch {name} rename {name2}`

`tcup branch {name} delete`

`tcup branch -i` -- TUI for examining branches.

### `tcup switch {branch}`

Check out the named branch.

TODO should we try to merge the stage and working area?  refuse if they would conflict?  require an option to do this?

TODO this should also be your `git reset --hard`, with some option that indicates "nuke everything"

## Unfucking things

### `tcup reverse {commit}`

Apply the inverse patch of `{commit}` to the current `HEAD`.

### `tcup amend`

`git commit --amend`, with the added benefit that you can pick an arbitrary commit to amend and `tcup` will replay everything after that. 

Like all history-modification commands, `tcup` should print a big scary warning and adamantly refuse to change history that it thinks has been published.

### `tcup pause`, `tcup resume`

Or: `tcup cover`, `tcup uncover`

Or `tcup restore` (Pi sez: "stash the current working copy of the files and bring the commit's version into the working copy")

Or: some other synonym

Spiritual equivalent to `git stash`.  Unsure how this should work, but I do know the following:

* Stashes should be associated with a _branch_.
* Stashes should be easy to inspect.
* Stashes should be easy to promote to "real" branches.
* It should be difficult to accumulate a ton of useless stashes.  (Perhaps show the number of stashes for a branch with `tcup status`.)

## Things we're missing

Everything git does that isn't covered above:

* Config.
* All the fiddly power of `git log`, most of which is probably not necessary in the immediate future.
* Full rebasing.  I can think of half a dozen ways this could be better than in git, but I don't know quite how it should look.  Maybe I should list the ways.
    * Conflicts are confusing; "us" and "them" are backwards from a merge.
    * `git` doesn't explain what it's doing along the way very well.
    * If you lose `git rebase`'s output while trying to fix conflicts, you might not even know what commit you're on.
    * git generally doesn't relate the progress of `rebase` to the original branches very well.
    * Transplanting looks really weird.
    * If you find a weird conflict in the middle of a complex `git rebase -i` and realize you want to, say, start over but with a minor addition, you have to make all your edits again.
    * There's no way to see what a rebase will do without actually doing it.
* Tags.
* Notes.
* Blame.  (I guess we can basically rip off `tig blame`.)
* Plumbing.  To be fair, the only plumbing I've ever really used is `for-each-ref`; most of git's is kind of useless.
* Submodules.  Which is okay, because they suck.  Maybe subtrees, or rig our own thing?
* Describe.  Perhaps should just be the default, baked into a lot of commands.
* Daemon.
* Email integration.
* Grep.  It's a neat tool in git, but I wish it were more powerful: for example, it's hard to get a list of all files known to git.
* Clean.
* Garbage collection, yeargh.  (Can we do partial collection more often?)
* `filter-branch`, the ultimate nuclear option.
* The reflog.  Ideally, make it unnecessary; `tcup undo`?
* Cherry-picking.
* Manual merges.  Oops.
* Import/export; perhaps not really our purview.  Would be nice to make svn imports DTRT more, though.
* Anything else?