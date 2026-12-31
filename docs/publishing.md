# Publishing, blocking and the keys

English | [简体中文](publishing.zh_CN.md)

For the administrators of this repository. What a package and the list look like, and how they
are signed, is in `docs/publishing.md` of [the official plugins](../README.md#the-official-plugins).
Here there is only `main`, one list and one pair of keys.

Nothing starts to publish before the variable `PUBLISH_PLUGINS` is set. Pull requests can be checked
and merged without it.

## What a merge does

[`publish.yml`](../.github/workflows/publish.yml) runs after every merge, or by hand:

| Job        | What it does                                                                          | What it may do                            |
| ---------- | ------------------------------------------------------------------------------------- | ----------------------------------------- |
| **Test**   | Tests and starts every plugin that is new. Nothing it makes is used                   | Read                                      |
| **Build**  | Checks the files, downloads what is published and packs what is new. Starts no plugin | Read                                      |
| **Sign**   | Signs the new packages and the list. Waits for an administrator, for up to 30 days    | Has the private key, installs nothing     |
| **Upload** | Puts the packages into the releases                                                   | Write to the repository, installs nothing |
| **Pages**  | Puts the list online, and waits until people get it                                   | Change the site, installs nothing         |

Before you approve **Sign**, look at the log of **Build**: it names the versions that are new.

The last three run only the files of `release/`, `.github/newest.sh` and GitHub's own actions, and
only for the newest commit of `main`. A run waits until the one before it has ended. When `main`
has gone on, reject the old run and approve the new one, which publishes both.

When a job fails, start the failed jobs again. What was uploaded is used again when it is the same.
When a download says that an artifact was not found, start all jobs again. An older list never
replaces a newer one, so starting an old run again cannot free a blocked version.

GitHub lets only one run wait behind the one that is going, and another one takes its place, also
an old one that you start again. So look afterwards whether the run of the newest commit is still
there. If GitHub has cancelled it, start it again.

After each release, save the new list, `v1/index.json` of the site, somewhere outside of GitHub.
You need the last good one when a key is lost, and GitHub deletes what a run made after 90 days.

**Never delete a release or its tag.** People could not download that version any more, and the
next run would sign the same version again. A stolen key is the one exception, below. And do not
replace a file in a release: Athena goes by the checksum in the list, and would not install it.

## Blocking a version

In a pull request from a branch of this repository, add it to `blocked.json`, then
[merge](review.md#merge) and approve the release:

```json
[
  {
    "id": "community.someone.example",
    "versions": ["1.0.0"],
    "reason": {
      "en": "It sends keys to a wrong address.",
      "zh_CN": "它会把 Key 发到错误的地址。"
    }
  }
]
```

Once Athena shows these plugins, it shows the reason, stops the version, and goes back to an older
one that is not blocked, if the list has one. A blocked version is never signed again: a repaired
one needs a higher number.

**When a plugin is harmful, block it in both repositories.** The official one can block our plugins
too, and that still works when something is wrong with this repository or its keys. There the same
entry needs `"unpublished": true`, since it has no release of it, and has to get onto both of its
branches.

A version without a release is taken for a typing error. When one was signed all the same, by
somebody with a stolen key or by [a run that you stopped](#taking-back-what-was-merged), give it an
entry of its own with `"unpublished": true`.

### Deleting a plugin

Delete its folder and block every version that was released, in one pull request. The rules and
**Sign** stop when one is missing. The releases stay.

## Taking back what was merged

**Test** and **Build** look at all plugins together. One that cannot be packed any more, or fails
its tests, stops every release, also one that blocks another plugin. And you may find something
harmful only at **Sign**.

**Build** also stops when the list would be over 5 MB, and says to take back what was merged last.
**Run** can have passed before: it measures with only the newest version of each plugin.

Stop the run first: reject it if it waits for you, and cancel it if it is still going. How far it
got decides whether you block the version:

- **It has a release**, since **Upload** has run: [block it](#blocking-a-version) as above, and leave
  out the steps here.
- **Sign has run, and it has no release**: everybody who is signed in to GitHub can download the
  signed package from the artifact `signed` for 90 days. Take it back as below, and block it in the
  same pull request, with `"unpublished": true` since it has no release. The repaired version then
  needs a higher number.
- **Sign has not run**: nobody has a package with our signature. Take it back as below, and do not
  block it.

Then:

1. Find the plugin, if you do not know it yet. The log of **Test** names it, and so does the one of
   **Build** when it cannot be packed. The workflow **Run** may have passed for the same commit: a
   plugin can break after it was merged, for instance when a dependency is withdrawn. **Do not run
   `check`, `test` or `package` on your own computer for this**: they start the plugins there,
   [with all your rights](review.md#never-run-it-on-your-own-computer).
2. If a version of it is published, put its folder back to exactly the newest one. The release of
   that version says `Made from`, and the commit:

   ```bash
   git fetch origin
   git switch --no-track -c take-back origin/main
   git restore --source <commit> --staged --worktree plugins/<author>/<name>
   ```

   If none is, delete the folder, or all of `plugins/<author>` when it was the only plugin there:

   ```bash
   git rm -r plugins/<author>/<name>
   ```

3. Commit it, with `blocked.json` when **Sign** has run, and open a pull request from this branch of
   this repository. Anything else that is urgent for `blocked.json` can go into the same one. The
   rules let us go back to a lower version this way, and nobody else. Its **Run** says whether
   everything can be packed again.
4. [Merge](review.md#merge) it and approve the release.

The author can then send a repaired version in a new pull request.

## When the rules or a release do not start, or are cancelled

- **The rules find the commit in two open pull requests.** Anybody can open one with the newest
  commit of somebody else's, and the rules then fail for both. Close the one that is a copy, block
  the account that opened it, and [merge](review.md#merge) again, which starts the rules once more.
- **No run of `publish.yml` for a merge.** GitHub may start none when a commit says `[skip ci]`, for
  instance, and anybody can write that into theirs. Start it by hand on `main`.
- **A run of `publish.yml` was cancelled, and not by us.** A pull request with a workflow of its own
  can do that once [one of us has started it](review.md#before-you-start-its-checks). Cancel its run
  first, close the pull request, then start `publish.yml` by hand on `main`.

## When the list online cannot be read

**Sign** and **Pages** compare the new list with the one that is online, and stop when that is not a
list of ours. **Sign** says `malformed` then, for instance, and nothing that `primary` signs gets
out. When the list does not answer at all, or with an error such as 500, wait and start the failed
jobs again. Otherwise:

1. Find out how it got there. If somebody else may have the key, go on with
   [a lost key](#when-primary-is-lost-or-stolen).
2. In the settings of the repository, under **Pages**, unpublish the site. Wait until the address
   of the list answers 404, which can take ten minutes.
3. Start `publish.yml` by hand on `main`, and approve it. Without a list online there is nothing to
   compare with, so start no old run now.

## New tools

`package.json`, `pnpm-lock.yaml` and `release/` change together, in a pull request with nothing
else, from a branch of this repository. Only a release from the `main` of the official
repository can be used, not a beta.

1. In `package.json`, put the new version into the address of the tools, where it is there twice.
2. Then:

   ```bash
   pnpm install --ignore-scripts
   cp node_modules/@phi-ai/athena-plugin-tools/release/*.mjs release/
   git add package.json pnpm-lock.yaml release
   git commit -m "chore: take the new tools"
   ```

The rules, with the tools of before, compare all of this with the released package. `run` uses the
new ones for everything. What is published is not packed again, so no plugin needs a new version.

## The keys

There are two. `primary` signs every day. `backup` is for the day when `primary` is lost.

```bash
pnpm athena-plugin generate-key primary --out <file>
pnpm athena-plugin generate-key backup --out <file>
```

Each prints the public half, which goes into `keys.json` and into Athena. The file of `primary`
becomes the secret `PLUGIN_SIGNING_KEY` of the environment `publish`. The one of `backup` goes only
into a password manager. Delete both files then. Never use a key of the official plugins here:
the rules and `check` stop at one that `repository.json` has under `official`.

```json
{ "main": { "primary": "<public key>", "backup": "<public key>" } }
```

### When `primary` is lost or stolen

1. Delete the secret from the environment, and find out how the key got away.
2. Find the last list that you know is good: the copy you saved, or `site/v1/index.json` in the
   artifact `signed` of its run, which GitHub keeps for 90 days. Delete every release that no run
   of ours made.
3. In one pull request:
   - in `keys.json`, move the public key of `primary` to `retired`, and leave `primary` empty;
   - in `approved-packages.json`, name the packages of the good list, and the blocked versions that
     still have their folder, [as below](#approved-packagesjson). What the lost key signed is
     listed only when it is named there.

   ```json
   { "main": { "primary": "", "backup": "<as before>", "retired": ["<old primary>"] } }
   ```

4. Make `backup` the secret `PLUGIN_SIGNING_KEY`, and set the variable `PLUGIN_SIGNING_KEY_NAME` of
   the environment to `backup`. Then merge and approve.
5. Replace both keys, as below. An Athena that has seen a list of `backup` never takes one of
   `primary` again.

Between the theft and the new list we cannot protect anybody. The official repository can still
block a version meanwhile.

### Replacing both keys

1. Make two new keys, and publish an Athena that has them. **An older Athena gets nothing more from
   us then**: no update and no block. It keeps what it has. So wait until most people have the new
   one.
2. In one pull request, put the new public keys into `keys.json`, all old ones into `retired`, and
   the old packages into `approved-packages.json`, [as below](#approved-packagesjson). No plugin
   needs a new version.
3. Make the new `primary` the secret, delete `PLUGIN_SIGNING_KEY_NAME`, merge and approve.

### `approved-packages.json`

It is `[]` until a key is replaced. Then it names each old package that stays in the list, with the
SHA-256 of the whole file. This makes it from a list that you know is good:

```bash
node -e '
  const { index } = JSON.parse(require("node:fs").readFileSync(0, "utf8"));
  const all = JSON.parse(index).plugins.flatMap(({ id, versions }) =>
    versions.map((one) => ({ id, version: one.version, sha256: one.package.sha256 })));
  console.log(JSON.stringify(all, null, 2));
' < index.json > approved-packages.json
```

**A list leaves out the versions that are blocked.** When the folder of a plugin still has such a
version, nothing can be signed until you do one of these in the same pull request:

- Name that version too, by hand. Its checksum is beside the file in its release, after `sha256:`.
  It stays blocked, and is not listed.
- Or [delete the plugin](#deleting-a-plugin).

Commit this, and run `pnpm athena-plugin check --static` before you open the pull request. It stops
at more than the rules do: at a checksum that is not the one of the release, and at a missing version
when `main` already has the next one, which is not released yet. Both would stop **Build**.

**An older version that is missing stops nothing.** The list goes on without it, and people cannot
go back to it when a newer one is blocked. A note of the rules names each such version,
`only a replaced key signed these`. Before you merge, name here those that are ours.

A package that is named here can be installed from the list, but no longer from its file.

## Setting up the repository

These settings are in no file, and the keys are only as safe as they are. Make them in this order,
and read them again afterwards.

1. **Who may write**: nobody who is not in `maintainers.json`. Whoever can write can set the labels
   that the rules go by, and a status `rules`.
2. **Security**: private vulnerability reporting is on.
3. **Branch `main`**, in two rules:
   - Only administrators may update it. The exception in the rule is for that role alone, and only
     for pull requests.
   - For everybody: no force push, no deletion, changes only by pull request and with a merge
     commit, and the checks **`rules`** and **`run`** pass on a branch that has the newest `main`.
4. **Tags**: only administrators may move or delete one. The workflow has to be able to make one.
5. **Actions**: the token of a workflow may only read by default, workflows may not approve pull
   requests, and those of everybody from outside wait for our approval. Auto-merge is off.
6. **Labels**: `high risk`, `organization confirmed` and `keep open`.
7. **Environment `publish`**: only for the branch `main`, and an administrator has to approve. They
   may approve a run they started themselves.
8. **Pages**: the source is **GitHub Actions**. The environment `github-pages` is only for the
   branch `main`.
9. **Keys**: as above. The secret goes into the environment, never into the repository, where every
   workflow could read it.
10. **Variable** `PUBLISH_PLUGINS` of the repository: `true`. Set it last, then start `publish.yml`
    by hand. The first list is empty.
