Quick Guide to do *proper* Pull Requests
========================================

- [ ] fork the project
- [ ] clone your forked project (to your desktop)
- [ ] add the _upstream_ project to your local clone

```
git remote add upstream https://github.com/pure-data/pure-data/
```
- [ ] start a _new_ branch for _each_ feature on top of `upstream/master`

```
git checkout -b fix-log-argument upstream/master
```
- [ ] commit your changes; **only** commit changes that are relevant for this specific feature/bugfix/...
- [ ] push the changes to a _separate branch_ on  _your fork_

```
git push --set-upstream origin fix-log-argument
```
- [ ] create a Pull Request via the webinterface
- [ ] in your local copy, switch back to `master`, and **do not touch** the feature-branch (`fix-log-upstream`) any more (unless you want to refine this very feature; e.g. you discovered that it broke things and you need to fix them; or improve the feature; the point is, that the feature-branch should only contain commits that are directly related to the feature)

```
git checkout master
```
- [ ] never ever continue working on unrelated things in that pull-request branch.

if you want to start another PR (for another feature)
- [ ] first make sure to update your local repository to have the current `upstream/master`.

```
git pull --all
```
- [ ] create a new feature branch from current `upstream/master`

```
git checkout -b fix-tan-argument upstream/master
```
