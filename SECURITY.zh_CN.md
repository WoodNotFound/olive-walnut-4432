# 安全

[English](SECURITY.md) | 简体中文

## 报告问题

请在本仓库的 [Security 页面](../../security)点 **Report a vulnerability**。不要为此提 issue 或 PR，也不要发送真实的 Key。

请写明是哪个插件、哪个版本、发生了什么，以及怎么重现。

## 我们能做什么

插件在 Athena 里面运行，Athena 能做的事它都能做。已发布的版本有害时，我们会把它写进 `blocked.json`，重新发布列表。Athena 里现在还看不到这些插件。等能看到以后，它启动时读一次列表，之后每天读一次，读到后就会停下被停用的版本。

## 签名说明什么

每个安装包和列表都用 Ed25519 签名。签名正确，说明这个包是我们发布的，之后没有人改过。它不说明插件没有问题：发布前我们读过代码，但也可能看漏。

这里的钥匙和官方插件的不同，只能签社区插件。公钥在 `keys.json` 里，等 Athena 里能看到这些插件时，也会放进 Athena。日常私钥 `primary` 只放在本仓库的 `publish` 环境里，每次发布都要管理员批准才能用。备用私钥 `backup` 不在 GitHub 上。钥匙怎么用、丢了怎么办，见 [docs/publishing.zh_CN.md](docs/publishing.zh_CN.md)。
