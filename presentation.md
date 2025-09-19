<div class="frame">

### What is Jujutsu

- A git ui

  - Backwards compatible with most git features

  - You can use it with github

  - Your coworkers won't know you're using

- A different way of thinking about version control

- A fusion of the best of Git, Mercurial, Sapling, Fig, and its own take
  on things

</div>

<div class="frame">

### Git Paradigm

- Commit as the atomic unit (ignore blobs, no one cares about them)

- Commit IDs change constantly

- Branches are "cheap" (compared to SVN)

- Rebasing is expensive

- Work, stage, commit, repeat

- Stash if you need to do something else but don't want to commit

</div>

<div class="frame">

### jj Paradigm

- Change as the minimum unit of work

  - Changes can have internal history (evolog)

  - Change ids don't change

- Branches don't exist. We have bookmarks

- Bookmarks are even cheaper than git

- Rebasing is virtually free

- Work, Describe, Commit

- No stashes, changes can be slung around for free

</div>

<div class="frame">

### New Repos (or old ones brought to jj)

<div class="center">

<img src="images/new.png" style="width:70.0%" alt="image" />

</div>

- Creates a new git repo, with a .jj/ folder

- If you run this in an existing git repo, it just adds the .jj/ folder

- Still a git repo under the hood, git commands still work

</div>

<div class="frame">

### Basic workflow

- Create an empty change (if you don't have one already)

  - jj new

- Do work

- Describe what you've done, and create a new empty change for next time

  - jj commit

  - jj describe && jj new

</div>

<div class="frame">

### The log

- More useful than git log

- jj log

  <div class="flushleft">

  <img src="images/log.png" style="width:70.0%" alt="image" />

  </div>

- Shows change id (with unique prefix), author, time, commit sha, and
  description

</div>

<div class="frame">

### My git workflow (squash)

- Create a bunch of changes, maybe not all related

- If I have to step away, just make WIP commits and leave notes to
  myself

  - Don't use git stash for anything other than an escape hatch in bad
    rebase/merge

- When finished with a feature/story/whatever, split into discrete
  commits, either by resetting to start of branch OR by interactive
  rebase

- Commits are generally sequential, regardless of the dependence of one
  commit on another

</div>

<div class="frame">

### That same workflow in jj

- Create a bunch of changes, maybe not all related

- If I have to step away, do nothing, as my changes are already stored
  in a change. Maybe run jj describe to leave notes to myself

- When finished with a feature/story/whatever, use jj split to split up
  a change into logical changes

  - I made a script that recursively invokes jj split --interactive
    until there's nothing left in the head change

- Use jj rebase to move commits around, reordering, parallelizing, and
  serializing where needed

</div>

<div class="frame">

### Rebasing in git

- There will be conflicts

- You have to solve the conflicts right now

- Solving these conflicts can be very complicated, and you can have
  knock-on downstream conflicts from your resolutions

- You have to explicitly start and end the rebase

</div>

<div class="frame">

### Rebasing in jj

- Basically free

- You can move changes, bookmarks, whatever, all over the place

- Tools allow you to do most of it without a weird text editor like git
  rebase --interactive requires

  - Put this change before/after that one

  - Put this change and all children here

- When you get conflicts, you have conflicts. They just sit there, red,
  telling you you need to fix them, but you can do that whenever.

  - You can even pile new work up on top of conflicting changes

  - Your code probably wont compile but you're not stopped from working
    on it

</div>

<div class="frame">

### Working with other people

- jj bookmarks map 1:1 to git branches

- A single change in jj can have multiple bookmarks associated with it

  - This makes git visualizations go wild, as they don't know how to
    display it, but everything still works

- You can track bookmarks to remote bookmarks, and when local/remote
  diverge (or multiple remotes diverge) you get indications of such

- You don't have to create branches for every change you want to push up

</div>

<div class="frame">

### Anonymous branches

- jj lets you push any change to a remote git forge (GitHub, etc) as an
  anonymous branch

  - It generates a branch name, typically something like
    push-oxwsponsvltkuntnutsvoslrkmopwnqt

  - This is the change id for that change

- Solves the naming problem

- Good for one-offs

- Good for stacked PRs

</div>

<div class="frame">

### Stacked PRs

- Breaking up larger change into associated smaller changes

  - Any smaller changes can be merged together as needed

  - Whole change wont land till everything merges

- Terrible GitHub support

  - Tools like Graphite

  - Doing it in git is painful due to tons of rebases

  - PR bases will change constantly, depending on where in the stack is
    merged

- Decent support in other forges

  - Tangled.sh has first class stacked PRs (and jj support)

  - GitLab has some stacked PRs

  - Gerrit has always done this

</div>

<div class="frame">

### Stacked PRs in jj

- jj doesn't actually have anything specific for sacked PRs

- Generally you'd make a stacked PR with each change between the base
  and the head as its own PR

  - Can do multiple changes in a stacked PR, but requires more input

- Tools like jj-stack handle the automation, but the plumbing isn't as
  complex as git-based tools

- Free rebases are the key to stacked PRs

</div>

<div class="frame">

### Extra: Megamerge

- Apply a change to all your bookmarks at once

  - Not copies of a change, a single change with multiple ancestors

- Bookmarks can continue on their own way afterwards

- Can be used to merge a bunch of separate bookmarks into a single new
  one

</div>
