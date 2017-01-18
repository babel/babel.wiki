## https://github.com/babel/babel/milestone/9

Possible changes that aren't already issues in the above milestone.

## Changes
- babylon: fix hacks for rollup which is node < 4 https://github.com/babel/babylon/pull/190/files
- use yarn in the repo
- legacy decorators -> decorators
- check old babel options?
  - passPerPreset?
- fix babel-register cache key issues?
  - move register cache file location to `./node_modules/.cache/babel-register`?
- switch to the same testing framework after (babylon, babel, babel-eslint, etc)
- use lerna's independent mode, drop explicitUpdatesOnly flag
- what to do about babel 5 options?
- use preset-env + node 4 to compile?

## ?

- using npm scoped pkgs?? `@babel/core` etc vs `babel-core`
- move out flow from react-preset?

## Ideas
- auto pr a repo to update it to 7.0 and then show the diff in the output build? (should be the same)

## Branching/Versioning
- create 7.0 branch and change PRs to base off of that
- merge all the V7 stuff into the 7.0 branch and occasionally `git merge master` to pull in anything that has landed on master recently
- start a 6.x branch once we switch master to be 7.x (make 6.x patch if necessary, but 7.x should be an easy upgrade)