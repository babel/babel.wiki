Follow:

- https://github.com/orgs/babel/projects/2
- https://github.com/babel/babel/milestone/9

We will turn everything below into issues

## Breaking changes
- [ ] Deprecate/remove [babel-plugin-transform-class-constructor-call](https://github.com/babel/babel/tree/master/packages/babel-plugin-transform-class-constructor-call) and [babel-plugin-syntax-class-constructor-call](https://github.com/babel/babel/tree/master/packages/babel-plugin-syntax-class-constructor-call).
  - Proposal dropped in [2016-01-28 tc39 meeting](https://github.com/rwaldron/tc39-notes/blob/master/es7/2016-01/2016-01-28.md#progress-review-callable-class-constructors-allen)
- [ ] Flow AST changes
 - https://github.com/babel/babel/issues/4722
- [ ] Drop node < 4
  - transform-unicode-property-regex https://github.com/babel/babel/pull/3683
  - https://github.com/babel/babylon/pull/243
  - String.fromCodePoint  https://github.com/babel/babylon/pull/243
  - babylon: fix hacks for rollup which is node < 4 https://github.com/babel/babylon/pull/190/files
  - remove stage-4 features from stage-4 https://github.com/babel/babel/pull/3554
  - possibly remove `babel-runtime` for Map/Set/Symbol usage?
    - This could fix a lot of size-on-disk issues; if it can't be removed, consider
      publishing a `babel-runtime-internal` during the transition so modules can dedupe
- [ ] generator
  - Make https://github.com/babel/babel/pull/3547 default
- remove add-module-exports plugin (was added when using Babel 6 on Babel)
- [ ] polyfill - remove old stuff https://github.com/babel/babel/blob/master/packages/babel-polyfill/src/index.js