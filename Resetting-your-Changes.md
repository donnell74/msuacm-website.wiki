##Uhoh You screwed up and don't know how to fix your mistakes!
## What do I do?

### Saving current state
If you want to save your current branch's state before doing this (just in case), you can do: <br />
`git commit -a -m "Saving my work, just in case"` <br />
`git branch my-saved-work` <br />

### Grab the origin branch you want to revert back to
`git fetch origin/branchYouWant` <br />
`git reset --hard origin/branchYouWant` <br />

Now your work is saved on the branch "my-saved-work" in case you decide you want it back (or want to look at it later or diff it against your updated branch).