# Start from this template

English | [简体中文](GUIDE.zh_CN.md)

A data source plugin lets a person connect an account, so that Athena can find things there and
change them. This one is for Todoist, a real service with a free plan: pack this folder as it
is, connect an account of yours, and see each part work before you change it.

This guide is for you, the author. Delete `GUIDE.md` and `GUIDE.zh_CN.md` from your copy.
`README.md` is something else: the introduction people read in Athena before they install.

## What to change

1. **The folder.** Copy this one to `plugins/<author>/<name>/`. `<author>` is your GitHub user
   name in lower case; `<name>` has only `a-z`, `0-9` and `-`.
2. **The id,** in `athena-plugin.json`: `community.<author>.<name>`, with the names of the two
   folders. Choose well, it can never change: what people save is kept under it.
3. **What it is called:** `meta.name`, `meta.summary` and `meta.category`. The
   category is `mail`, `files`, `communication`, `development` or `other`.
4. **What the plugin does:**
   - Everything about Todoist, which is only the example here.
   - `contributes.sources`: the `id`, which `src/index.ts` and the test use too, the `name`, what
     people fill in (`auth`), and the `actions`.
   - `toolSummary` is one line in English that says what the actions are for. At first the model
     sees only this, and it loads the actions when it needs them. The `description` of each action
     is for the model too, in English. People see its `title`.
   - `reachesOthers` and `investigation` of each action. Athena asks people less, or uses an action
     by itself, because of them: they have to be true for your service.
   - `src/index.ts`: the address in `API`, how it says who is there and why it refuses, and one
     function for each action.
   - `src/index.test.ts`: what the service answers.
5. **The words and the picture:** `README.md`, `README.zh_CN.md` (or delete it) and
   `icon.svg`. The icon here is only a placeholder: put your own in its place.

The icon is `icon.svg` or `icon.png`, only one of them, smaller than 64 KB, and is shown on white.
An SVG has its `width` and `height` as plain numbers, no script, no `style` attribute, and nothing
from outside of it. Between all numbers of a path is a space or a comma, or macOS cannot draw it.
`pnpm athena-plugin check` says what is wrong with one.

`docs/source-plugins.md` in the repository of the official plugins says what each field means. The
README of this repository links to it.

## Run the tests

You need Node 24 or later and pnpm. From the top of the repository, after `pnpm install` there:

```bash
pnpm athena-plugin test plugins/<author>/<name>
```

It copies the folder, installs what `pnpm-lock.yaml` names, starts the plugin and runs every
`*.test.ts`. No test asks a real service or has a real key: the test answers in its place. Write no
`await` before a `test(…)` at the top of a file: the file then never ends, and fails after five
minutes without saying why.

To try the plugin in Athena, pack it and install the file with **Settings → Plugins → Install
from File…**:

```bash
pnpm athena-plugin package plugins/<author>/<name>   # writes dist/<id>-<version>.athenapkg
```

## Check the types

The checks of this repository do not look at types, so do it yourself, in the plugin's folder:

```bash
pnpm install --ignore-workspace
pnpm exec tsc --noEmit --strict --skipLibCheck --target esnext --module preserve src/*.ts
```

The options are in the command because a plugin's folder may not have a `tsconfig.json`. The
`node_modules` this makes stays on your computer.

## Add a dependency

```bash
pnpm add --ignore-workspace --save-exact <package>
```

Keep `package.json` and `pnpm-lock.yaml` together: both change. Versions are exact, and one that
is less than a day old on npm is refused. When pnpm wrote a `pnpm-workspace.yaml` into the folder
for such a version, delete it and take an older one.

Scripts that a package brings for its install never run here. When pnpm ends with "Ignored build
scripts" and suggests `pnpm approve-builds`, the package is added all the same: approve nothing.

A package without a license file needs one in `licenses/<package>.txt`; packing says so.
