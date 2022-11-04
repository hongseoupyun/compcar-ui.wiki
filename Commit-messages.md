First line of the commit should be a headline containing the purpose of the change (if it doesn't fit in the first line, move the details into the body of the commit).

**TLDR: What and why must be in the commit message**

See https://tbaggery.com/2008/04/19/a-note-about-git-commit-messages.html.

# Enforcement

1. Run `./scripts/install-vim-git-commit-configs` (to get auto wrapping for subject and body line lengths in vim)
2. Use `npm run commit` in place of `git commit` to help yourself follow our git message conventions

- Messages should look like `type(scope[-subscope]): a short description`
  - type is something like `fix` or `feat` or `chore`
  - scope can be anything descriptive (ie. `core`, `develop`, `onboarding`, etc)
  - a full example: `fix(searchbar): modify searchbar design`
  - MAKE SURE your description describes the intent of your fix well (if it doesn't fit in the summary, add more content to the body)
- Keep the total number of chars under 50 (extra comments can go in the description instead)

>You can still use normal `git commit` if you know the conventions off the top of your head (ie. `git commit -m 'fix(searchbar): modify searchbar design'`)

# Notes

1. Loosely follows [Angular.js conventions](https://gist.github.com/brianclements/841ea7bffdb01346392c#git-commit-guidelines)
1. Linted via [commitizen](https://github.com/commitizen/cz-cli#commitizen-for-contributors) using the [conventional-changelog](https://github.com/commitizen/cz-conventional-changelog#cz-conventional-changelog) adapter
1. [commitlint](https://github.com/marionebl/commitlint#commitlint-) along with [husky](https://github.com/typicode/husky#husky) to ensure conventions are adhered to