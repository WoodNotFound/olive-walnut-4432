# 投稿说明

[English](CONTRIBUTING.md) | 简体中文

**已经开放投稿**。每个插件都由人来审查，可能要几天。Athena 里现在还看不到社区插件。

插件可以给 Athena 加工具、在聊天软件里加一个机器人、接入一家厂商的模型，或者接入一个数据源的账号。四类都收。动手之前先看三点：

- 是不是已经有做同一件事的插件？有的话，最好去改进那一个。
- 只是地址不同、接口和 OpenAI 一样的厂商，用官方的 **OpenAI-compatible** 插件就能接入。单独做一个插件，应该比它多做些事。
- **高风险的插件暂时收不了**：带可执行程序、运行命令、自己读写用户的文件，或者控制浏览器的都算。这样的插件要两个维护者审查，现在只有一个。

已发布的插件有安全问题，见 [SECURITY.zh_CN.md](SECURITY.zh_CN.md)。

## 写插件

需要 Node.js 24 和 pnpm。先 fork 这个仓库，把你的 fork 克隆下来，在里面建一个分支。每个 PR 都要有自己的分支，而且要从本仓库最新的 `main` 建，不是你的 fork 里的 `main`：

```bash
git remote add upstream <本仓库的地址>
git fetch upstream
git switch --no-track -c <分支> upstream/main
```

地址在本仓库页面上绿色的 **Code** 按钮里，不要用你的 fork 的地址。

然后复制一个模板：

```bash
pnpm install
mkdir -p plugins/<作者>
cp -R templates/tool plugins/<作者>/<名字>
```

模板有 `tool`（工具）、`im-bot`（IM 机器人）、`model`（模型）和 `source`（数据源）。`<作者>` 是你的 GitHub 用户名，用小写；`<名字>` 只能有 `a-z`、`0-9` 和 `-`。要改哪些地方、怎么跑测试、怎么在 Athena 里试用，都写在文件夹里的 `GUIDE.zh_CN.md`。最后把两份 GUIDE 从你复制的那份里删掉。

每一类插件的详细说明，和[官方插件](README.zh_CN.md#官方插件)放在一起。

### 文件夹归谁

第一次投稿要带上 `plugins/<作者>/owners.json`，写明谁能改你文件夹里的插件：

```json
{ "owners": [{ "login": "someone", "id": 1234567 }] }
```

`id` 在 `https://api.github.com/users/<用户名>` 里能查到。只认这个数字：用户名可以放弃，之后别人就能注册。名单里必须有你自己。

文件夹也可以用 GitHub 组织的名字。名单里写的仍然是个人，我们会请你证明你能代表这个组织。

## 提 PR

先在插件的文件夹里自己检查类型，我们的检查都不看类型：

```bash
cd plugins/<作者>/<名字>
pnpm install --ignore-workspace
pnpm exec tsc --noEmit --strict --skipLibCheck --target esnext --module preserve src/*.ts
cd ../../..
```

`check` 读的是提交，所以接着先提交，再跑其余的检查：

```bash
git add plugins/<作者>
git commit -m "feat: add <名字>"
pnpm athena-plugin check
pnpm athena-plugin test plugins/<作者>/<名字>
git push -u origin <分支>
```

然后在 GitHub 上打开你的 fork，点 **Contribute** 和 **Open pull request**，从你的分支提到本仓库的 `main`。

一个 PR **只放一个插件，不改别的文件**；只有第一次投稿可以同时带上 `owners.json`。提 PR 时回答表格里的四个问题。你提交的内容按 [Apache License 2.0](LICENSE) 授权。

## 自动检查什么

每次推送以后，检查都要等我们点了才开始。提交说明里不要写 `[skip ci]`：这样 GitHub 一项检查都不会跑，我们也就合不了。

- **`rules`** 只读你的文件，不运行：谁能改什么、是不是只改了一个插件、id 和版本、依赖和锁文件、图标和文字、有没有像密钥的内容、名字和图标是不是和官方插件相同。有些改动[要升大版本](#什么时候要升大版本)。
- **`run`** 安装、打包、启动并测试插件，里面没有任何密钥。

在你的电脑上，`check` 和 `test` 会对你的插件做 `run` 做的全部检查，`check` 还会查 `rules` 的大部分内容。只有提了 PR 才查得到的是：

- 你能不能改这些文件，是不是只改了一个插件；
- `owners.json` 对不对；
- 有没有最新的 `main`，版本是不是比那里的高；
- 名字和图标是不是太像某个官方插件。

容易忽略的几点：

- 插件文件夹里的路径最长 180 个字符。
- 代码里不能有看不见的字符，也不能有改变文字方向的字符。要用就写成转义，例如 `\u200b`。
- 插件名字的同一个词里，不能混用字母长得像的不同文字。中间加空格或连字符：写 `Яндекс GPT`，不写 `ЯндексGPT`。
- `pnpm-lock.yaml` 只能由 pnpm 改。检查说它有问题时，先删掉它，再在插件的文件夹里运行 `pnpm install --ignore-workspace`，提交新生成的那份。只运行 `pnpm install` 修不好。
- 一个包只找得到它自己的 `package.json` 和你的 `package.json` 里写了的包。如果打包时停在某个依赖里，报 `Could not resolve …`，就是那个依赖漏写了要用的包：用 `pnpm add --ignore-workspace --save-exact <包名>` 把它加到你的插件里。

我们批准之前，`rules` 一直是红的，这不是你的错。点它旁边的 **Details** 能看到原因。如果它说你没有最新的 `main`，在 PR 里点 **Update branch**，或者自己合并本仓库的 `main`：

```bash
git fetch upstream
git merge upstream/main
git push
```

## 人看什么

我们会照着 [docs/review.zh_CN.md](docs/review.zh_CN.md) 里的清单读完全部代码。清单不长，动手之前先看一遍。Athena 不会强制执行清单里的内容，这是我们对自己签名发布的插件的要求。

批准只对当时看过的文件有效。之后又改了插件或 `owners.json`，我们要重新看。合并最新的 `main` 不影响批准。

## 要多久

现在只有一个人审查，没法保证时间。PR 里 25 天没有动静，会收到一次提醒，再过 7 天就关闭。推送提交或留言都会重新计算 25 天。如果是在等我们，留言说一声就行。

合并以后，发布还要我们再批准一次，然后插件就发布了。Athena 里现在还看不到它。

## 以后

- **再投一个插件，或者发新版本**：照上面新建一个分支。发新版本时，文件夹里有任何改动，哪怕只改文字，都要提高 `athena-plugin.json` 里的 `version`。每次更新都由用户自己决定。
- **改别人的插件**：直接提 PR，还需要名单里的一个人批准。
- **增减名单里的人**：由名单里的人提一个只改 `owners.json` 的 PR。
- **删除或改名**：提 issue 找我们。id 永远不变，用户保存的设置都记在它名下。

### 什么时候要升大版本

大版本就是从 `1.4.2` 升到 `2.0.0`。用户保存过或正在用的东西不再像以前那样有效，或者插件能做的事超出了用户同意过的范围，就要升。常见的有：

- 去掉了工具、操作、设置、设置里的某个选项或提供方，或者设置换了类型。
- 新加了必填的设置，原有的设置变成必填，或者工具、操作多了一个必填的输入。
- 新加了会改动内容的工具或操作（`"effect": "write"`），或者原有的变成了这样。
- Athena 从此可以自己使用某个工具或操作（`investigation`），或者用之前问得更少（`"reachesOthers": false`）。
- Key 发到了别的地址（`sendTo`），插件从此会直接拿到某个 Key，或者机器人多连接一个域名。
- 用户要重新连接数据源的账号。

修问题、改文字、新加不必填的设置，以及新加只读而且没有 `investigation` 的工具，都不用升。插件的种类不能改，升大版本也不行，例如不能把工具改成机器人。

检查只会写出它在 `athena-plugin.json` 里看得出来的改动：`…: this needs a new major version`。有两件事它看不出来，要你自己看：用户以前保存的内容还能不能读，工具或操作的输入有没有换类型。

### 没人维护的插件

插件已经不能用，或者有必须修的问题，而我们在 30 天里联系了名单里的人 3 次都没有回应，就算没人维护了。这时

- 我们自己提 PR 修，或者把愿意接手的人加进 `owners.json`。id 不变，用户的设置都在；
- 没有人接手，就删掉源码、停用它的版本。等 Athena 里能看到这些插件以后，它会告诉用户原因。

它不会变成官方插件：那样 id 就变了，设置和 Key 不会跟着走。
