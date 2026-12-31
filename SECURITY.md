# Security

English | [简体中文](SECURITY.zh_CN.md)

## Reporting a problem

Use **Report a vulnerability** on the [Security tab](../../security) of this repository. Do not
open an issue or a pull request for it, and never send a real key.

Tell us the plugin and its version, what happens, and how to repeat it.

## What we can do

A plugin runs inside Athena and can do what Athena can do. When a published version is harmful,
we name it in `blocked.json` and publish the list again. Athena does not show these plugins yet. Once
it does, it reads the list when it starts and once a day, and stops a version that is blocked.

## What the signature says

Every package and the list are signed with Ed25519. A right signature says that we published this
package and that nobody changed it since. It does not say that the plugin has no faults: we read
it before, and we can miss something.

The keys are not those of the official plugins, and are for plugins of the community alone. The
public ones are in `keys.json`, and will be in Athena once it shows these plugins. The private
`primary` key is only in the environment `publish` of this repository, which an administrator opens
for each release. The `backup` key is not on GitHub at all. How they are used, and what happens when
one is lost, is in [docs/publishing.md](docs/publishing.md).
