Right now it's mostly the same as last year: https://github.com/babel/babel/wiki/Google-Summer-of-Code-2017-Proposals

- Finish up large proposals for TC39 (Decorators, etc)
  - Goal is that a high quality, finished transform would be finished so that people in the community at large can use Babel for those proposals in production.
- Create a smoke testing tool for babel as mentioned in https://github.com/babel/babel/pull/7192/files#diff-38574c080d4e2eb38c49b86e6588ad98R115, https://github.com/babel/babel/issues/6134
  - The goal would be that it would run periodically on top libraries/tools and at least before release to prevent regressions.
  - It should be easy to add new projects, and maybe see if it can be parallelized.
- Expand upon our debugging/teaching tools like https://github.com/boopathi/babel-time-travel
  - We should rebuild it per PR and create better visualizations. This one will require some work beforehand and more details for this to be accepted since it's open ended.
- Lebab: convert https://github.com/lebab/lebab into a Babel project.