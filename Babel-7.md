## https://github.com/babel/babel/milestone/9

We will turn everything below into issues (if there isn't anything below this it's because I made issues for them already).

## Breaking changes
- [ ] Drop node < 4
  - babylon: fix hacks for rollup which is node < 4 https://github.com/babel/babylon/pull/190/files
- use yarn in the repo
- legacy decorators -> decorators
- check old babel options?
  - passPerPreset?

## Branching/Versioning
- create 7.0 branch and change PRs to base off of that
- merge all the V7 stuff into the 7.0 branch and occasionally `git merge master` to pull in anything that has landed on master recently
- start a 6.x branch once we switch master to be 7.x (make 6.x patch if necessary, but 7.x should be an easy upgrade)