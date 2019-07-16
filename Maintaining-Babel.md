# Maintaining
  
> Documenting our current process of doing issues, PRs, releases, changelogs, development, etc.

## Documentation

> TODO: Thinking/Attitude about it, etc

Lean toward code examples when possible with a short explanation
  
## Issues

### [Labels](https://github.com/babel/babel/labels)

- Use `beginner friendly` and `help wanted` labels for contributors!
- `area:` labels signify the kind of concept a issue is related to
- `pkg:` is used for specific packages
- `PR:` is used to categorize the PR for the [changelog](#changelog)
- Some labels are related to babel-bot:
  - `Needs Info` causes the bot to post a comment
  - `Has PR` when the bot detects a PR that references an issue

## Pull Requests

We prefer everyone make pull requests for all changes.

## Reviewers/Assignees

- TODO: Pinging people, assigning members, adding members, etc.

We don't want only a few people reviewing changes to the codebase! Let's try to bring in expertise on topics where possible!

If you're issue/PR is relevant to a specific area, we should ping the experts if they can provide feedback.

### Reviewing

- Checking style: We have a [.eslintrc](https://github.com/babel/babel/blob/7.0/.eslintrc) and an [ESLint Config](https://github.com/babel/eslint-config-babel). We'll use prettier for style fixes soon (also helps with parser issues since it uses Babylon as the parser). If a style change is necessary then you could bring up an issue in our config or prettier (or update those packages).
- Tests: All regressions/bug fixes should have tests.
- Docs: If a new option is added (or a breaking change), docs should be added to the README(s) and/or the [website repo](https://github.com/babel/babel.github.io).
- Changelog: should think about how we should write the changelog entry for a PR.

### Merging

2 thumbs/approvals for most PRs means it's good to merge.
If it's just a docs change you can ping someone for a look or just merge it.
For a smaller scope bug fix you can just get 1 core team member to approve.
If its a fundamental change, or changing something like babel-traverse which may affect many plugins (and maybe community plugins) we'll need to see more approvals.

If a PR has a release milestone, please wait to merge it until we decide to make that release. Instead, you should add the `PR: Ready to be Merged` label.

> For a documentation change (like a `.md` file), you can also add `[skip ci]` in the commit message before merging to prevent Travis from running for that PR. (Until we figure out how to do the automatic skip)

#### Merging strategy

We tend to use "squash merge" for any small changes (simple bug fix, docs change, etc)
I would suggest a regular merge commit if it's a PR with multiple authors or the commits are separated out that we want to keep it that way.

## Releases
  
As a mono-repo, we use [lerna](https://github.com/lerna/lerna).

At it's most basic level it does 2 things: link internal packages together and + help publish packages.

- Should check that we are able to publish all new packages (they need to have `publishConfig.access: "public"` in `package.json`)
- Also make sure you have permission to publish on the npm team and that you are logged in (run `npm whoami`)
- Make sure that you can publish to npm:
  - You need to have publish access to the npm team: you should check if you are listed as a "collaborator" at https://www.npmjs.com/package/@babel/core
  - You need to be logged in to the npm command line: run `npm whoami` and, if needed, `npm login`
- Check with `git remote` that origin points to your fork of the upstream branch
- Run `make new-version` to update the version.
  - Verify that the created commit is what is expected, if not may need to revert the commit and the tags as well.
- `make publish` will build, run tests, and publish to npm
- `git push` to `master`, and @babel-bot will generate the changelog
- Check if there are any new contributors: if so, thank them in the release notes!
- Tweet about the new release writing a short changelog, and retweet it with the @babeljs account
  - The tweet should contain a link to the GitHub release or to the release blog post (we usually write it for minor versions)
  - Example: https://twitter.com/NicoloRibaudo/status/1108112481816363010

## Changelog

At it's core we label each PR with a label in [our config](https://github.com/babel/babel/blob/02473a72c160545ed225482515b569d26fc41ea5/lerna.json#L4-L15) and the changelog uses those to categorize.
It's automatically generated when publishing a new release.

## Meta

### Automation
We're always interested in automation, so look out for ways where a bot could do something. Simply being aware of a manual/repetitive task that seems to always come up and calling that out helps too!

- Example: using [mention-bot](https://github.com/facebook/mention-bot) to get reviewers.
- Contribute ideas to https://github.com/babel/babel-bot

### Probot: Stale

> https://github.com/probot/stale#probot-stale

We are going to start using this integration to help manage issues/PRs; can read from the `.github/stale.yml` file to see the config. After x days it will add a stale label, and if no further activity occurs it will close it (unless there is a specific label to prevent that). If something is important then mark it with the `pinned` label. And later, users can search for `stale` to find older issues that were closed due inactivity.

### Analytics

Downloads/stars don't matter, but the health of the project does.