Follow:

- https://github.com/orgs/babel/projects/2
- https://github.com/babel/babel/milestone/9

We will turn everything below into issues.

## Breaking changes
- [ ] Drop node < 4
  - babylon: fix hacks for rollup which is node < 4 https://github.com/babel/babylon/pull/190/files
  - remove stage-4 features from stage-4 https://github.com/babel/babel/pull/3554
  - possibly remove `babel-runtime` for Map/Set/Symbol usage?
    - This could fix a lot of size-on-disk issues; if it can't be removed, consider
      publishing a `babel-runtime-internal` during the transition so modules can dedupe
- [ ] generator
  - Make https://github.com/babel/babel/pull/3547 default
- remove add-module-exports plugin (was added when using Babel 6 on Babel)
- [ ] polyfill - remove old stuff https://github.com/babel/babel/blob/master/packages/babel-polyfill/src/index.js