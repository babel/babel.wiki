[v7.0.0-alpha.15](https://github.com/babel/babel/releases/tag/v7.0.0-alpha.15)

Didn't update our own app for a while. When updating found a regression from https://github.com/babel/babel/pull/5891 and fixed in https://github.com/babel/babel/pull/6052

**LESSON(s)**: Setup infra to run smoke/integration tests to catch bugs earlier (against a large codebase, other projects, and Babel itself). Also smaller issue: if iterating over an array expression, remember to have a test case for arrays with holes (`[a ,, b]`)

[v6.18.1](https://github.com/babel/babel/releases/tag/v6.18.1)

> https://github.com/babel/babel/commit/1a974e58d0a79c93c10f468b4b30a30a44aa7332

Publish happened without compiling any packages (I must of tried to skip steps in the build process and it ended up deleting the `lib/` without rebuilding). Can prevent this by adding a script to check the presence of `lib/` before publishing?

[v6.16.2](https://github.com/babel/babel/releases/tag/v6.16.2)
 - [#4603](https://github.com/babel/babel/pull/4603) Make `babel-helper-remap-async-to-generator` backwards compatible with babel 6.15 and lower

Did not catch this in reviewing the bigger PR [#3473](https://github.com/babel/babel/pull/3473).

**LESSON**: Be cognizant of changing public export signature (or make it backwards compatible) since many people are pinning to a specific version of another package and only updating one of them at a time. This may be easier to not notice in a monorepo.

[v6.16.1](https://github.com/babel/babel/releases/tag/v6.16.1)
 - [#4591](https://github.com/babel/babel/pull/4591) `babel-runtime` was removed from `babel-plugin-transform-regenerator`

I was removing a bunch of unused packages. I accidentally remove babel-runtime at the time since I forgot it's not specifically required (of course we use "transform-runtime" in our own babel config so it would compile to use babel-runtime and it would end up as the module not being able to be found since it wasn't in the dependencies. The reason it wasn't caught (even on npm 2) is because babel-runtime is also a top level dependency in the top package.json.

**LESSON**: be careful about removing babel-runtime in general (and make sure the compiled output isn't using it). Remember that with a weird babel transform, dependencies may only be used *after* compiling (specific to transform-runtime).

RESULT: this won't be a problem with Babel 7 since we are removing babel-runtime/transform-runtime from the Babel build process given we are dropping Node 0.10/0.12.