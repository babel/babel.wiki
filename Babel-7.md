Follow:

- https://github.com/babel/babel/milestone/9

We will turn everything below into issues (if there isn't anything below this it's because I made issues for them already).

## Breaking changes
- [ ] Drop node < 4
  - babylon: fix hacks for rollup which is node < 4 https://github.com/babel/babylon/pull/190/files
- remove add-module-exports plugin (was added when using Babel 6 on Babel)
- legacy decorators -> decorators
- check old babel options?
  - passPerPreset?