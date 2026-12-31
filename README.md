# Athena community plugins

English | [简体中文](README.zh_CN.md)

This is the home of plugins for Athena that are made by the community.

**Open for submissions.** Send your plugin as a pull request: [Contributing](CONTRIBUTING.md) says
how. A person reviews each one, and that can take some days.

Athena does not show these plugins yet.

## Before you install one

- A plugin runs inside Athena and can do what Athena can do. It may use the network by itself.
- A data source or a bot is given the key or token of your account, since it makes its own
  requests with it. Athena tells you before you install.
- We read every version before it is published, and our signature says that nobody changed it
  since. We can still miss something, so **you install a plugin at your own risk**. Look at who
  made it, and at what its introduction says about cost and data.
- No update is installed by itself. You decide on each one.

When something is wrong with a plugin, tell its author in an issue here. When it is dangerous,
[tell us in private](SECURITY.md).

## What is here

```text
├── plugins/<author>/
│   ├── owners.json          who may change the plugins in this folder
│   └── <name>/              one plugin, with its own dependencies
├── templates/               plugins to copy: a tool, an IM bot, a model provider, a data source
├── docs/                    how we review and publish
├── release/                 the steps that sign and publish, from the package of the tools
├── maintainers.json         who we are, for the rules
├── blocked.json             versions Athena must stop running
├── keys.json                the public keys of our signature
└── approved-packages.json   only used after a key was replaced
```

- [Contributing a plugin](CONTRIBUTING.md)
- [What a review looks at, and merging](docs/review.md)
- [Publishing, blocking and the keys](docs/publishing.md)
- [Reporting a security problem](SECURITY.md)

## The official plugins

Athena's own plugins, the guides for each kind of plugin, and the SDK are in
[the repository of the official plugins](https://github.com/WoodNotFound/dusty-saddle-3001).

## License

[Apache License 2.0](LICENSE). A dependency in a package has its own license, which is in the
package. The names and icons of the services belong to their owners.
