## Topics

> From https://babeljs.io/blog/2016/12/07/the-state-of-babel

- [Make your town topic](#make-your-own-topic)
- [Create Babel parser/transform plugins for proposals in TC39](#create-babel-parsertransform-plugins-for-proposals-in-tc39)
- [REPL Examples](#repl-examples)
- [Make ASTExplorer Standalone](#make-astexplorer-standalone)
- [Rewrite Lebab as a Babel preset](#rewrite-lebab-as-a-babel-preset)
- [Babel Minify](#babel-minify)

### Make your own topic

If you choose this, you'll need to have pretty extensive knowledge of Babel and it's usage. We expect a detailed plan of how this will be accomplished (milestones, times). You can ask us about it and we can give you feedback and help you tweak it if it seems to be of interest for the project.

### Create Babel parser/transform plugins [for proposals in TC39](https://github.com/tc39/proposals) 

#### Background

[TC39](https://github.com/tc39) stands for Ecma International, Technical Committee 39: it's the committee that makes JavaScript.

Babel uses [TC39's concept of stages](http://babeljs.io/docs/plugins/#stage-x-experimental-presets-) to categorize its experimental plugins. Users should be able to easily use features before they are all implemented in browsers in [stage 4 of the TC39 process](https://tc39.github.io/process-document/).

Babel is fundamental in the process given its place in the ecosystem: it is significantly easier for a developer to update a `.babelrc` file than a browser flag and much faster to write a Babel plugin than to implement the feature natively in the browser. This is the core of Babel.

But the proposals process involves significant iteration: proposals can change in syntax or even get dropped. Because TC39 meets every 2 months, plugins should be updated as least as often as each change in stage so that users can be in sync.

> Early feedback to the proposal champion and committee is extremely valuable although it is recommended to use Stage 0/1/2 features with caution.
> Although companies like Facebook take advantage of these kinds of features, they have created codemods to allow easy change.

There a a few parts to creating a transform for Babel which are described in the [wiki post](https://github.com/babel/babel/wiki/Adding-a-new-Proposal-to-Babel) if it's a new plugin.

If it's an existing plugin, we would just need to update the relevant packages according to the new spec.

#### Proposals that need to be updated

> For an example of what a transform looks like, check out any folder named `babel-plugin-transform-x` inside the  [packages/](https://github.com/babel/babel/tree/master/packages) folder.
> Example with arrow functions: https://github.com/babel/babel/blob/master/packages/babel-plugin-transform-es2015-arrow-functions/src/index.js

- [transform-decorators](http://babeljs.io/docs/plugins/transform-decorators): This is currently at Stage 1 but the proposal is at Stage 2.
    - https://github.com/babel/babel/issues/2645 
- [transform-async-generator-functions](http://babeljs.io/docs/plugins/transform-async-generator-functions/) needs to be updated to Stage 3 spec from Stage 2.
- [transform-object-rest-spread](http://babeljs.io/docs/plugins/transform-object-rest-spread): 2 reported spec bugs + a few other bugs.
    - https://github.com/babel/babel/issues/4371
    - https://github.com/babel/babel/issues/4464 (PR opened: https://github.com/babel/babel/pull/3675)
    - https://github.com/babel/babel/issues/4647
    - https://github.com/babel/babel/issues/4867

#### Proposals that are not implemented

> Some of these might be implemented or in progress before then

- [new.target]: https://github.com/babel/babel/issues/1088
- [Private Fields](https://github.com/babel/babel/issues/4408)
- [Null Propagation Operator](https://github.com/babel/babylon/issues/328)

#### Required/Recommended skills

- Written a Babel plugin before: maybe on http://astexplorer.net/.
- Have a good understanding of JavaScript to implement all of this given this is a Node project and a tool to transform JavaScript.
- Would be nice: Have read [the spec](https://tc39.github.io/ecma262/) - you will also get help from the proposal authors and the Babel team with this.
- Familiarity with Babel code base, but you will definitely get help on how the codebase is structured, the APIs you can use, how to write tests, how to setup the environment, etc.

#### Mentors

- Henry Zhu [@hzoo](https://github.com/hzoo)
- Logan Smyth [@loganfsmyth](https://github.com/loganfsmyth)
- Andrew Levine [@drewml](https://github.com/drewml)
- Sven SAULEAU [@xtuc](https://github.com/xtuc)

### REPL Examples

> Relevant issue: https://github.com/babel/babel.github.io/issues/59

The Babel website has a REPL where you can try Babel in the browser. It would be great if we could add a dropdown for examples of code that Babel can transform. It's easy to just have a few hardcoded examples but it would be a good opportunity to teach people JavaScript and best practices through this tool.

Ideas:

- Take examples from http://babeljs.io/learn-es2015/
- Take examples from real world code
- Figure out how to get examples from our unit tests!

#### Required/Recommended skills

- Pretty good understanding of JavaScript
- Interest/knowledge of HTML/CSS/design since this is affecting our website: https://github.com/babel/babel.github.io/blob/master/repl.html

#### Mentors

- Henry Zhu [@hzoo](https://github.com/hzoo)
- Logan Smyth [@loganfsmyth](https://github.com/loganfsmyth)
- Andrew Levine [@drewml](https://github.com/drewml)
- Brian Ng [@existentialism](https://github.com/existentialism)
- Sven SAULEAU [@xtuc](https://github.com/xtuc)

### Make ASTExplorer Standalone

> This one may be up in the air but there are many improvements to the tool in general that would help our project: https://github.com/fkling/astexplorer/issues/166, https://github.com/fkling/astexplorer/issues/165

[ASTExplorer](http://astexplorer.net/) is a useful tool to understand an AST structure as well as create a Babel plugin. By doing this we can embed it into the Babel website, and maybe even replace the current REPL.

> Relevant Issue: https://github.com/fkling/astexplorer/issues/70

#### Required/Recommended skills

- Pretty good understanding of JavaScript
- Interest/knowledge of HTML/CSS/design since this is affecting our website: https://github.com/babel/babel.github.io/blob/master/repl.html
- Experience with React/Redux (since ASTExplorer is written with this)

#### Mentors

- Henry Zhu [@hzoo](https://github.com/hzoo)
- Logan Smyth [@loganfsmyth](https://github.com/loganfsmyth)
- Andrew Levine [@drewml](https://github.com/drewml)
- Brian Ng [@existentialism](https://github.com/existentialism)
- Sven SAULEAU [@xtuc](https://github.com/xtuc)

### Rewrite Lebab as a Babel preset

> Relevant issue: https://github.com/lebab/lebab/issues/138

[Lebab](https://lebab.io/) is Babel backwards. It does the opposite of Babel: convert your ES5 source code into ES6. In this sense, it's a codemod so that you don't have to manually convert your own older legacy ES5 code into ES6 and above.

Because Babel supports this sort of transformation with the help of a tool called [Recast](https://github.com/benjamn/recast), Lebab could technically be a Babel preset.

### Background

A `codemod` is a tool-assisted code modification; a fancy find-and-replace.

If you wanted to change `merge({})` to `Object.assign({})` (and maybe later [object rest](https://github.com/sebmarkbage/ecmascript-rest-spread)) you might do a regex replace. But you don't want to replace the other parts of the code that also might be called `merge` such as imports/exports, strings, comments, and local variables. To do it safely you'll want something more powerful that only changes the specific code you need.

Although Babel already handles transforming code into other code, it doesn't really care about the styling of the input code as a compiler. After using Babel with its default options to do a codemod, `git diff` looks really messy.

Enter [Recast](https://github.com/benjamn/recast): a tool that preserves the formatting of unmodified code while also pretty-printing any new AST nodes.

![recast](https://cloud.githubusercontent.com/assets/588473/16584612/04a82078-428b-11e6-9f79-a665eef848ea.gif)

> In the screenshot above, the top-left pane is the input code and the bottom-right pane is the output code after the babel plugin is run. In this case it's preserving the whitespace of the input code when possible.

By passing in [Recast](https://github.com/benjamn/recast) in the options, Babel can power the future of codemods.

`.babelrc`

```js
{
  "parserOpts": {
    "parser": "recast"
  },
  "generatorOpts": {
    "generator": "recast"
  }
}
```

Run the relevant Babel transform(s) on the source code and overwrite it:

```sh
babel src -d src
```

This feature was just made possible so we're looking forward to making it easier to use and seeing the transformations it can enable. Check out the [6.16.0 blog post](https://babeljs.io/blog/2016/09/28/6.16.0#new-feature) for more info!

Other relevant projects: [JSCodeshift](https://github.com/facebook/jscodeshift), [js-codemod](https://github.com/cpojer/js-codemod)

#### Required/Recommended skills

- Pretty good understanding of JavaScript
- Understanding of Babel plugins/API

#### Mentors

- Henry Zhu [@hzoo](https://github.com/hzoo)
- Logan Smyth [@loganfsmyth](https://github.com/loganfsmyth)
- Andrew Levine [@drewml](https://github.com/drewml)

### Babel-Minify

Babili aka Babel-Minify is a JavaScript source code minifier that aims to minify JavaScript features as and when they land in the language. 

Project Location: https://github.com/babel/babili

#### 1. Integration with babel-preset-env

Issue/Discussion: https://github.com/babel/babili/issues/428

[babel-preset-env](https://github.com/babel/babel-preset-env) can automatically determine the Babel plugins and polyfills you need based on your supported environments. It uses [compat-table](https://github.com/kangax/compat-table)'s data to determine the browser support and periodically generates the mapping between browsers and plugins. You can read more about it [here](https://github.com/babel/babel-preset-env#how-it-works).

Currently in Babili, for example, we assume the target to be ES5 whenever we create new functions or variables. And this creates plain functions(`function(){}`) where we could have created an ES2015 arrow function(`()=>{}`) which is shorter. This is safe to do ONLY when the user explicitly passes an option from which we are able to infer that we can use arrow functions.

Extrapolating this, we need to detect every feature in ES2015 and above before we make an optimization that creates this code. So, the idea here is to use `babel-preset-env`'s data to construct an option([same as babel-preset-env's options](https://github.com/babel/babel-preset-env#options)) for the babili preset and use this data to determine whether a particular feature can be used in one of babili's plugins.

##### Required/Recommended skill set

- Good understanding of JavaScript

#### 2. Babili Cli

Issue/Discussion: https://github.com/babel/babili/issues/429

##### Required/Recommended skill set

- Good understanding of JavaScript
- Knowledge about NodeJS APIs

#### Mentors

- Boopathi Rajaa [@boopathi](https://github.com/boopathi)
- Henry Zhu [@hzoo](https://github.com/hzoo)