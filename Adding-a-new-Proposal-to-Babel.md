// move to a document in the repo

> Example that adds syntax, addition to preset https://github.com/babel/babel/pull/4699
> Adding generator/types support: https://github.com/babel/babel/pull/4945/files

- [ ] Add a syntax Package:
  - [ ] name: `babel-plugin-syntax-name`, readme
- [ ] Add a transform package:
  - [ ] name: `babel-plugin-transform-name`, readme
  - [ ] add exec/fixture tests for the transform
- [ ] Add to babel-types
  - [ ] add to the spec: https://github.com/babel/babylon/blob/master/ast/spec.md
  - [ ] create/modify AST Nodes in https://github.com/babel/babel/blob/master/packages/babel-types/src/definitions (probably experimental)
  - [ ] make sure that you can create that node (like creating a DOM node)
  - [ ] add a test for those
- [ ] Add to babel-generator
  - [ ] In the folder https://github.com/babel/babel/tree/master/packages/babel-generator/src/generators
  - [ ] Basically make sure Babel can printer back the same code (non-transformed)
- [ ] Add a page to the babeljs.io docs
  - [ ] add to the list http://babeljs.io/docs/plugins/#transform-plugins-experimental
  - [ ] make a new page
