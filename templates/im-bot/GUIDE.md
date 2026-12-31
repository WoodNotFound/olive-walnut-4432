# Start from this template

English | [简体中文](GUIDE.zh_CN.md)

An IM bot plugin lets a person talk to Athena in a chat app. This one is a whole bot for an app
that does not exist, with a stand-in of that app in its test.

This guide is for you, the author. Delete `GUIDE.md` and `GUIDE.zh_CN.md` from your copy.
`README.md` is something else: the introduction people read in Athena before they install.

## What to change

1. **The folder.** Copy this one to `plugins/<author>/<name>/`. `<author>` is your GitHub user
   name in lower case; `<name>` has only `a-z`, `0-9` and `-`.
2. **The id,** in `athena-plugin.json`: `community.<author>.<name>`, with the names of the two
   folders. Choose well, it can never change: what people save is kept under it.
3. **What it is called:** `meta.name` and `meta.summary`.
4. **What the plugin does:**
   - `contributes.imChannels`: `hosts` has every host the bot connects to. Then the `fields` people
     fill in, the hint for pairing, and the words for each of the `problems`. The channel gets no
     `id`: it has the plugin's.
   - `src/index.ts`: the address in `client`, what an `Update` looks like, and how the app takes
     messages, buttons and files.
   - `src/index.test.ts`: `platform` answers as the app does.
5. **The words and the picture:** `README.md`, `README.zh_CN.md` (or delete it) and
   `icon.svg`. The icon here is only a placeholder: put your own in its place.

The icon is `icon.svg` or `icon.png`, only one of them, smaller than 64 KB, and is shown on white.
An SVG has its `width` and `height` as plain numbers, no script, no `style` attribute, and nothing
from outside of it. Between all numbers of a path is a space or a comma, or macOS cannot draw it.
`pnpm athena-plugin check` says what is wrong with one.

`docs/im-bot-plugins.md` in the repository of the official plugins says what each field means. The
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
