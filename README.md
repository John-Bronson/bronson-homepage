# Astro Starter Kit: Basics

```sh
npm create astro@latest -- --template basics
```

[![Open in StackBlitz](https://developer.stackblitz.com/img/open_in_stackblitz.svg)](https://stackblitz.com/github/withastro/astro/tree/latest/examples/basics)
[![Open with CodeSandbox](https://assets.codesandbox.io/github/button-edit-lime.svg)](https://codesandbox.io/p/sandbox/github/withastro/astro/tree/latest/examples/basics)
[![Open in GitHub Codespaces](https://github.com/codespaces/badge.svg)](https://codespaces.new/withastro/astro?devcontainer_path=.devcontainer/basics/devcontainer.json)

> 🧑‍🚀 **Seasoned astronaut?** Delete this file. Have fun!

![just-the-basics](https://github.com/withastro/astro/assets/2244813/a0a5533c-a856-4198-8470-2d67b1d7c554)

## 🚀 Project Structure

Inside of your Astro project, you'll see the following folders and files:

```text
/
├── public/
│   └── favicon.svg
├── src/
│   ├── layouts/
│   │   └── Layout.astro
│   └── pages/
│       └── index.astro
└── package.json
```

To learn more about the folder structure of an Astro project, refer to [our guide on project structure](https://docs.astro.build/en/basics/project-structure/).

## 🧞 Commands

All commands are run from the root of the project, from a terminal:

| Command                   | Action                                           |
| :------------------------ | :----------------------------------------------- |
| `npm install`             | Installs dependencies                            |
| `npm run dev`             | Starts local dev server at `localhost:4321`      |
| `npm run build`           | Build your production site to `./dist/`          |
| `npm run preview`         | Preview your build locally, before deploying     |
| `npm run astro ...`       | Run CLI commands like `astro add`, `astro check` |
| `npm run astro -- --help` | Get help using the Astro CLI                     |

## 👀 Want to learn more?

Feel free to check [our documentation](https://docs.astro.build) or jump into our [Discord server](https://astro.build/chat).

## TODO

### Bugs
- [ ] Bat crashes when the player has collected every coin: `findClosestCoin()` returns `undefined` and `getPathfindingStep()` dereferences it. Guard it and fall back to random movement or the stairs.
- [ ] `findBlankPosition()` can spin forever if entities ever fill every walkable tile — add a max-attempts guard.

### Code quality
- [ ] `Bat.getStepToStairs()` uses the module-level `bat` instead of `this.x`/`this.y`.
- [ ] `takeDamage()` implementations are `console.log` placeholders — implement real damage or drop the abstract method.
- [ ] Rename the `GameEngine` instance property `GameState` so it doesn't shadow the `GameState` enum.
- [ ] Remove the stale "extra keypress is needed after endgame" TODO in `game.ts` (fixed in ebad57f).
- [ ] Set up type checking: `npm install -D @astrojs/check typescript`, add a `"check": "astro check"` script, and run it in CI/pre-commit.

### Optional
- [ ] `src/assets/skull_logo.png` is referenced nowhere — delete it or use it.
- [ ] Commented-out GitHub link in `Splash.astro` — delete or restore.
- [ ] Flatten the nested `@media` queries in `Splash.astro` for readability.
