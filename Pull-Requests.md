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


## simple bug-fixes

If you have want to fix a bug and the fix is simple (that is: the bug is *obviously* and undoubtedly a bug; the fix can be done in a few lines of code), it is most effective to create a PR against the `develop` branch (rather than the `master´ branch).
As a rule, the `master` branch is controlled by our [BDFL](https://de.wikipedia.org/wiki/Benevolent_Dictator_for_Life) [Miller Puckette](https://github.com/millerpuckette): he is the only one who will merge PRs into `master`, which is not done very often (during *merging season*, which is typically before a new release, every 6-12 months!).

OTOH, the `develop` branch is controlled by the "community maintainers", in order to ease the cognitive load during merging season (so the BDFL does not have to wade through zillions of small PRs, possibly having to deal with merge conflicts,...).
As such this `develop` branch contains only **curated, small, no-brainer changes** that can be easily merged into `master` at any time.

As a general rule-of-thumb we don't include changes to Pd-files in the `develop` branch, as it is just too easy to end up with unresolvable file conflicts.

If your fix falls into this category, please target the `develop` branch when creating a new PR (and ideally start from the `develop` as well, so the history stays somewhat linear). PRs for the `develop` branch are usually accepted much faster.

If you accidentally targeted the `master` branch instead of the `develop` branch, don't worry: this can be easily fixed afterwards.