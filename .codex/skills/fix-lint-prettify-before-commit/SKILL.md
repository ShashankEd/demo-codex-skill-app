---
name: fix-lint-prettify-before-commit
description: On request, fix linting and prettify issues before committing code changes.
---

# Skill Instructions
Here you define step-by-step how ChatGPT should handle the task.

## Rules

- Run `npm run prettier-check` first.
- If the Prettier check fails, run `npm run prettify` and then rerun `npm run prettier-check` until it passes.
- Check whether the project defines a `lint` script in `package.json` before running any lint command.
- If `npm run lint` is not defined, stop and tell the user that linting is not configured for this repository yet.
- If `npm run lint` exists, run it.
- If the lint command fails because ESLint cannot find a configuration file, stop and tell the user that the project needs an ESLint config file such as `.eslintrc.json` or `eslint.config.js` before linting can work.
- If the lint check fails for actual code issues, run `npm run lint-fix` and then rerun `npm run lint` to confirm it passes.
