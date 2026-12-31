# Reviewing and merging

English | [简体中文](review.zh_CN.md)

For whoever of us reviews a plugin, and for its author, who can read here what we look for.

What the workflow **Rules** finds needs no person. This is about the rest. **Athena enforces none
of this list.** Whoever installs a plugin takes the risk, and the [README](../README.md) tells
them so. We only decide what we sign.

## Never run it on your own computer

A plugin can do whatever the person who starts it can do. On your computer `gh` is signed in as an
administrator, so a plugin could merge and publish there. That is also so when it is on `main`
already, and when you repair one that nobody looks after. So with somebody else's plugin:

- do not check out its branch, and do not open its folder in an editor or with other tools. Read it
  on GitHub, or with the commands below, which only show it;
- do not install its packages;
- do not run `pnpm athena-plugin check`, `test` or `package`, which install and start it. Let the
  workflow **Run** do that: it has no key, and may write nothing.

To repair a plugin, edit its files on GitHub, in a branch of this repository, and open a pull
request. **Run** then tests it.

What this page and [publishing.md](publishing.md) tell you to run starts no plugin.
`check --static` is one of these: it only reads the files.

## Before you start its checks

The workflows of a pull request from outside wait until one of us starts them, again after every
push and after **Update branch**, also when you started the ones before. Look at **Files changed**
first, each time.

When it touches anything outside of `plugins/`, do not start them. The rules refuse it anyway, and a
changed workflow could do anything with the time of our runners. It could also cancel a release of
ours that is running, as soon as you start it, and nothing in our workflows prevents that. If it
happened, see [publishing.md](publishing.md#when-the-rules-or-a-release-do-not-start-or-are-cancelled).

`run` starts the plugin, so read the code before that too, for what is plainly malicious.

When there is nothing to start, the newest commit may say `[skip ci]`: GitHub then starts neither
`run` nor the rules. [Our command to merge](#merge) starts the rules itself, but without `run` it
cannot merge. Press **Update branch**, or ask the author for a new commit without these words.

## Read the plugin

Note the full number of the commit that you read. You need it to merge.

```bash
git fetch origin pull/<number>/head
git rev-parse FETCH_HEAD
git diff origin/main...FETCH_HEAD
```

### The notes of the rules

The log of **Rules** can have notes, also when it passed. Look at each one, for instance:

- `new in pnpm-lock.yaml: leaf@1.0.1`, or `pnpm-lock.yaml brings 2 packages: good, leaf` for a first
  version. These are the packages to look up, as [below](#the-lockfile).
- `plugins/someone/owners.json: someone has the number 99 there, and the one we know has 1`. The list
  has a name that we know, and gives the plugin to somebody else. Do not approve it like that.

### Every plugin

1. It sends requests only to the addresses that its introduction names, and a key only to the
   service it belongs to. A plugin may use the network directly, and Athena stops none of it: only
   reading the code shows where a request goes.
2. It does not read the person's files, conversations or the data of other plugins. If it has to,
   the introduction says so.
3. No code is made unreadable, downloaded and then run, or changes itself.
4. Every new dependency is needed, and is what it says, also one that only
   [the lockfile](#the-lockfile) names.
5. The introduction says what it costs and where the data goes.
6. Large files are in `assets.json`, with where they come from. A program among them is a high
   risk.
7. What changes something is `"effect": "write"`, also when it only marks something as read. A
   `write` that can reach other people needs the person's consent, so nothing in the code may do
   it on the side.
8. There is no plugin for the same thing already. If there is, ask the author first to improve
   that one. For a model provider that only has another address, suggest the official
   **OpenAI-compatible**.
9. Its name and icon do not pretend that the service itself, or we, made it. The notes of the
   rules name official plugins with a name that is close.
10. For a new version: what people saved can still be read. If not, it needs a new major version,
    which no check sees.
11. No name of a model is in the code: they come and go, so the vendor is asked for them. One that
    has to be there is in `src/data/`, with the reason.
12. In `owners.json` only the number counts. The rules compare those of the author and of us. Look
    the others up at `https://api.github.com/users/<login>`.

### The lockfile

`pnpm-lock.yaml` is as good as code. It decides which packages get into the plugin, and one changed
line can put another one in the place of a package that everybody knows. This shows what is new in
it, for a new version:

```bash
git diff --text -U20 origin/main:plugins/<author>/<name>/pnpm-lock.yaml FETCH_HEAD:plugins/<author>/<name>/pnpm-lock.yaml
```

For a first version, put `origin/main:templates/<template>/pnpm-lock.yaml` in the first place. You
have to be able to explain each line with a `+` in these two parts:

- **`packages`**: each of these is installed when the plugin is packed, and can get into it, also
  when `package.json` does not name it. Look it up on npm: is it needed, is the name spelled right,
  and is it what it says? Only what begins with `@phi-ai/` is not there: it is ours, and the rules
  look at where it comes from.
- **`snapshots`**: below each package is what it uses. Is the version in the range that the package
  asks for? Its `package.json` says that, which npm shows under **Code**. Look twice at
  `name: other@version`, which has another name behind the colon: the package gets `other` whenever
  it asks for `name`.

**Run** stops when a package gets something that its own `package.json` does not ask for, and the
rules stop when nothing uses a package that is there. Neither looks at the range, or knows whether a
package is needed and what it does.

### A data source

It is given the keys and tokens of the account itself. Four things only a person can see:

1. An action with `"reachesOthers": false` really sends nothing to others, tells them nothing and
   invites nobody. Athena does not ask the person each time before such an action: its automatic
   review looks at the call. Without this field, the person is asked.
2. The marks of `investigation` lead to what they say, and the ids are the same ones everywhere.
3. What is in `absent`, a conversation or an author, is really not there in this service.
4. The requests of a `read` action and of `identify` change nothing at the service. Many services
   use POST for reading too, so look at what the address does.

### An IM bot

1. It connects only to its `hosts`, and each of them belongs to the platform.
2. It uses the platform's official interface for bots, and never signs in as a person.
3. Who somebody is comes from the platform's fixed id, never from a name.

### What is left of a template

A plugin passes the checks with most of a template still in it. Look for it:

```bash
git grep -nE '[Ee]xample|示例|your-|Say what|在这里写|Todoist' FETCH_HEAD -- plugins/<author>/<name>
```

In a test `example.com` is right. In the manifest, the code, the icon and the introduction it is
not, and `Todoist` is only right in a plugin for Todoist. The other words can be right where they
are, so look at each. Look at the icon too: each template has one that stands for nothing.

## The risk, and the labels

| Risk   | What the plugin does                                                                                    | Who approves                 |
| ------ | ------------------------------------------------------------------------------------------------------- | ---------------------------- |
| Low    | It only asks fixed, public addresses                                                                    | One of us                    |
| Medium | It handles files or addresses that the person gives it, or writes to a service                          | One of us                    |
| High   | It brings a program, runs commands, reads or writes the person's files by itself, or controls a browser | Two of us, so not yet at all |

The author says the risk, and you decide. Only we can set these labels:

- **`high risk`**: the rules then ask for two approvals of us. As long as `maintainers.json` has
  one person, such a pull request cannot be merged. Always set it when there is a program in the
  plugin.
- **`organization confirmed`**: a first plugin may be in a folder that is not named after its
  author. Set it when the author has shown that they may speak for the organization, for instance
  because it says so on its own website or GitHub page.
- **`keep open`**: it is not closed when nothing happens.

Then approve on the page **Files changed**, with **Review changes**. An approval counts as long as
the plugin and its `owners.json` stay as they were in that commit. What we open ourselves, from a
branch of this repository, needs no approval.

## Merge

**Only with this command, never with the button on the web page.** You need
[`gh`](https://cli.github.com), signed in as an administrator, and `main` as it is now:

```bash
git switch main
git pull --ff-only
pnpm install --frozen-lockfile
pnpm athena-plugin merge --pr <number> --commit <the commit you read>
```

It starts the rules once more, waits for that run, compares what they saw with what there is now,
and merges this one commit. If anything is different, it stops and says what.

### When `main` has gone on

The rules want the newest `main` in the branch. Taking it in makes a new commit, and the command
refuses the one you read. Your approval still counts, as long as the plugin is the same:

1. Press **Update branch** in the pull request, or ask the author to do it.
2. Look at **Files changed** again, and start the checks.
3. Compare the new commit with the one you read:

   ```bash
   git fetch origin pull/<number>/head
   git rev-parse FETCH_HEAD
   git diff <the commit you read> FETCH_HEAD -- plugins/<author>/<name> plugins/<author>/owners.json
   ```

4. If the last command prints nothing, merge the new commit, which the second one has printed. If it
   prints something, read that and approve again first.

### Why not the button

The button does none of that, and what the page shows can be wrong:

- Somebody can withdraw an approval after the rules passed. On a pull request from a fork nothing
  starts them again, and the page still says that they passed.
- A pull request can take out the workflow that starts the rules, or add a job of its own that is
  called `rules`.
- The author can push between your last look and the click.

When it is merged, the release waits for an approval: [publishing.md](publishing.md).
