[My .gitconfig](https://github.com/hildevestol/style-guides-and-resources/blob/master/.gitconfig)

Other commands I don't always remember and have to look up:
* `git remote prune origin` Prune all unreachable objects from the object database [Documentation](http://git-scm.com/docs/git-prune)
* `git push -u` Push with upstream
* `git remote rename origin destination` Rename remote

It is possible to have **multiple .gitconfigs**. You can use `includeif` in `.gitconfig` and then create multiple other files that is included based on a path of a project

```
[includeIf "gitdir:~/personal/"]
  path = ~/.gitconfig-personal
[includeIf "gitdir:~/work/"]
  path = ~/.gitconfig-work
```

se more at https://www.freecodecamp.org/news/how-to-handle-multiple-git-configurations-in-one-machine/

## Rebase
Ok, I know there is a big debate going on about rebase.. but sometimes rebase makes sense!

### Squashing commits
http://gitready.com/advanced/2009/02/10/squashing-commits-with-rebase.html

````
$ git rebase -i HEAD~4

pick 01d1124 Adding license
pick 6340aaa Moving license into its own file
pick ebfd367 Jekyll has become self-aware.
pick 30e0ccb Changed the tagline in the binary, too.

# Rebase 60709da..30e0ccb onto 60709da
#
# Commands:
#  p, pick = use commit
#  e, edit = use commit, but stop for amending
#  s, squash = use commit, but meld into previous commit
#
# If you remove a line here THAT COMMIT WILL BE LOST.
# However, if you remove everything, the rebase will be aborted.
#

pick 01d1124 Adding license
squash 6340aaa Moving license into its own file
squash ebfd367 Jekyll has become self-aware.
squash 30e0ccb Changed the tagline in the binary, too.
````

## Some nifty helpers

* .gitignore ignored?  =>  http://stackoverflow.com/questions/11451535/gitignore-not-working
* branch awareness in Ubuntu basch terminal => https://github.com/jimeh/git-aware-prompt