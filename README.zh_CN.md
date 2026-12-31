# Athena 社区插件

[English](README.md) | 简体中文

这里放的是大家为 Athena 写的插件。

**已经开放投稿**。提一个 PR 就能投稿，做法见[投稿说明](CONTRIBUTING.zh_CN.md)。每个插件都由人来审查，可能要几天。

Athena 里现在还看不到这些插件。

## 安装之前

- 插件在 Athena 里面运行，Athena 能做的事它都能做，也可以自己联网。
- 数据源和机器人插件会拿到你账号的 Key 或 token，因为请求由它们自己发出。安装前 Athena 会告诉你。
- 每个版本发布前我们都会读一遍代码；签名能证明发布以后没有人改过。但我们也可能看漏，**安装插件的风险由你自己承担**。安装前看看作者是谁，介绍里怎么写费用和数据。
- 更新不会自动安装，每一次都由你决定。

插件有问题，请在这里提 issue 告诉作者。有危险的问题，请[私下告诉我们](SECURITY.zh_CN.md)。

## 目录

```text
├── plugins/<作者>/
│   ├── owners.json          谁能改这个文件夹里的插件
│   └── <名字>/              一个插件，依赖也是它自己的
├── templates/               可以复制来改的模板：工具、IM 机器人、模型、数据源
├── docs/                    我们怎么审查和发布
├── release/                 签名和发布的步骤，来自工具包
├── maintainers.json         维护者名单，规则检查用
├── blocked.json             Athena 必须停用的版本
├── keys.json                我们签名用的公钥
└── approved-packages.json   换过钥匙以后才用得到
```

- [怎么投稿](CONTRIBUTING.zh_CN.md)
- [审查看什么，怎么合并](docs/review.zh_CN.md)
- [发布、停用和钥匙](docs/publishing.zh_CN.md)
- [报告安全问题](SECURITY.zh_CN.md)

## 官方插件

Athena 自己的插件、每一类插件的编写说明和 SDK，都在[官方插件的仓库](https://github.com/WoodNotFound/dusty-saddle-3001)里。

## 许可证

[Apache License 2.0](LICENSE)。安装包里的依赖各有自己的许可证，都附在包里。各服务的名称和图标归各自的所有者。
