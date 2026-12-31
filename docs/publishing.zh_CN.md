# 发布、停用和钥匙

[English](publishing.md) | 简体中文

写给本仓库的管理员。安装包和列表是什么样、怎么签名，见[官方插件](../README.zh_CN.md#官方插件)仓库里的 `docs/publishing.md`（英文）。这里只有 `main` 一个分支、一份列表和一对钥匙。

没有设变量 `PUBLISH_PLUGINS` 时，发布不会开始，PR 照样可以检查和合并。

## 合并之后

每次合并后都会跑 [`publish.yml`](../.github/workflows/publish.yml)，也可以手动启动：

| 任务       | 做什么                                               | 权限                     |
| ---------- | ---------------------------------------------------- | ------------------------ |
| **Test**   | 测试并启动每个新的插件。它产生的东西都不会用         | 只读                     |
| **Build**  | 检查文件，下载已发布的包，打包新的。不启动任何插件   | 只读                     |
| **Sign**   | 给新的包和列表签名。要管理员批准才开始，最多等 30 天 | 有私钥，不安装任何东西   |
| **Upload** | 把安装包放进 Releases                                | 能写仓库，不安装任何东西 |
| **Pages**  | 把列表放到网上，等到用户读得到为止                   | 能改网站，不安装任何东西 |

批准 **Sign** 之前，先看 **Build** 的日志，里面写着有哪些新版本。

后三个任务只运行 `release/` 里的文件、`.github/newest.sh` 和 GitHub 自己的 action，而且只有 `main` 最新的提交才能继续。上一次运行结束之前，下一次会一直等着。`main` 又有了新提交时，拒绝旧的那次，批准新的，两次的内容会一起发布。

有任务失败时，重新运行失败的任务就行，已经上传的包只要内容相同就会接着用。如果下载时提示找不到产物，就重新运行全部任务。旧列表不会盖掉新的，所以重跑一次旧的发布，也不会把停用的版本放回来。

GitHub 只让一次运行排在正在进行的那次后面，再来一次就会顶掉它，重跑旧的也一样。所以重跑以后，要看一眼最新提交的那次还在不在；如果被 GitHub 取消了，就重新运行它。

每次发布以后，把新列表（网站上的 `v1/index.json`）存一份到 GitHub 以外的地方。钥匙丢了的时候，要用最后一份没问题的列表，而 GitHub 上的运行产物 90 天后就会删除。

**不要删除 Release 和它的标签**。删了以后，那个版本就下载不到了，而且下次运行会把同一个版本再签一遍。唯一的例外是钥匙被偷，见下文。也不要换掉 Release 里的文件：Athena 按列表里的校验值核对，换过的装不上。

## 停用一个版本

从本仓库的分支提一个 PR，写进 `blocked.json`，然后[合并](review.zh_CN.md#合并)并批准发布：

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

等 Athena 里能看到这些插件以后，它会显示原因，停下这个版本；列表里有没停用的旧版本时，会退回旧版本。停用过的版本不会再签名，修好以后要用更高的版本号。

**插件有害时，两个仓库的名单都要写**。官方仓库也能停用我们的插件，这样即使本仓库或它的钥匙出了问题，停用仍然有效。写在那边时要加上 `"unpublished": true`，因为那边没有它的 Release，而且那边的两个分支都要有。

没有 Release 的版本会被当成写错了。如果它已经签过名，不管是别人用偷来的钥匙签的，还是[被你中途停下的那次发布](#撤回已经合并的内容)签的，单独写一条，加上 `"unpublished": true`。

### 删除一个插件

在同一个 PR 里删掉它的文件夹，并停用所有发布过的版本。漏了一个，规则检查和 **Sign** 都会停下。Release 留着不动。

## 撤回已经合并的内容

**Test** 和 **Build** 会一起检查所有插件。只要有一个打不了包或者测试不通过，所有发布都会停下，包括用来停用别的插件的那次。也可能到了 **Sign** 这一步，才发现合并进来的内容有害。

列表会超过 5 MB 时，**Build** 也会停下，并让你撤回最后合并的内容。之前的 **Run** 可能是通过的，因为它只按每个插件的最新版本计算。

先停下那次运行：在等你批准就拒绝，还在跑就取消。要不要停用这个版本，看它跑到了哪一步：

- **它有 Release 了**，也就是 **Upload** 跑过了：照上文[停用](#停用一个版本)，不用做下面的步骤。
- **Sign 跑过了，它还没有 Release**：90 天内，任何登录了 GitHub 的人都能从产物 `signed` 里下载签过名的包。照下面的步骤撤回，并在同一个 PR 里停用它，因为没有 Release，还要加上 `"unpublished": true`。之后修好的版本要用更高的版本号。
- **Sign 没有跑**：没有人拿得到带我们签名的包。照下面的步骤撤回，不用停用。

然后：

1. 还不知道是哪个插件时，看 **Test** 的日志，里面有名字；打不了包的，**Build** 的日志里也有。同一个提交的 **Run** 流程可能是通过的，因为插件合并以后也会坏，例如它的某个依赖被撤下了。**不要为此在自己的电脑上运行 `check`、`test` 或 `package`**：它们会在你的电脑上启动插件，[你能做的事插件都能做](review.zh_CN.md#不要在自己的电脑上运行)。
2. 它有已发布的版本时，把文件夹恢复成和最新的已发布版本完全一样。那个版本的 Release 里写着 `Made from` 和提交编号：

   ```bash
   git fetch origin
   git switch --no-track -c take-back origin/main
   git restore --source <提交> --staged --worktree plugins/<作者>/<名字>
   ```

   从来没发布过的，删掉它的文件夹；如果作者只有这一个插件，就把 `plugins/<作者>` 整个删掉：

   ```bash
   git rm -r plugins/<作者>/<名字>
   ```

3. 提交，**Sign** 跑过的话要带上 `blocked.json`，然后从本仓库的这个分支提 PR。其他急着要写进 `blocked.json` 的内容也可以放在同一个 PR 里。这样退回较低的版本，规则只允许我们做。这个 PR 的 **Run** 会说明是不是都能打包了。
4. [合并](review.zh_CN.md#合并)并批准发布。

之后作者可以另提一个 PR，发修好的版本。

## 规则检查或发布没有开始，或者被取消时

- **规则检查说同一个提交在两个打开的 PR 里**。任何人都能用别人 PR 里最新的提交再开一个 PR，这时两个 PR 的规则检查都不会通过。关掉照搬的那个，屏蔽开它的账号，然后重新[合并](review.zh_CN.md#合并)，合并命令会再跑一次规则检查。
- **合并以后没有 `publish.yml` 的运行**。例如提交说明里写了 `[skip ci]`，GitHub 就可能不启动，而谁都能在自己的提交里这么写。在 `main` 上手动启动它。
- **`publish.yml` 的运行被取消了，而且不是我们取消的**。带着自己的流程的 PR，在[我们点了开始](review.zh_CN.md#点开始检查之前)以后就能做到。先取消它的运行，关掉这个 PR，再在 `main` 上手动启动 `publish.yml`。

## 网上的列表读不出来时

**Sign** 和 **Pages** 会把新列表和网上的那份比较，网上的不是我们的列表时就会停下，例如 **Sign** 会报 `malformed`。这时用 `primary` 签的任何内容都发不出去。如果只是连不上，或者返回 500 之类的错误，等一等再重新运行失败的任务。否则：

1. 查清楚它是怎么来的。如果钥匙可能在别人手里，按[钥匙丢了](#primary-丢了或被偷了)处理。
2. 在仓库设置的 **Pages** 里取消发布网站，等到列表的地址返回 404，可能要十分钟。
3. 在 `main` 上手动启动 `publish.yml` 并批准。网上没有列表就没有可以比较的，所以这时不要重跑旧的发布。

## 升级工具

`package.json`、`pnpm-lock.yaml` 和 `release/` 一起改，单独提一个 PR，不带别的改动，分支要在本仓库里。只能用官方仓库从 `main` 发布的版本，不能用 beta。

1. 在 `package.json` 里，把工具地址中的版本号换成新的，地址里有两处。
2. 然后运行：

   ```bash
   pnpm install --ignore-scripts
   cp node_modules/@phi-ai/athena-plugin-tools/release/*.mjs release/
   git add package.json pnpm-lock.yaml release
   git commit -m "chore: take the new tools"
   ```

规则检查用旧工具把这些内容和发布出来的包核对一遍，`run` 则全部用新工具跑。已发布的插件不会重新打包，所以都不用升版本。

## 钥匙

一共两把：`primary` 平时签名用，`backup` 留到 `primary` 丢了的那天。

```bash
pnpm athena-plugin generate-key primary --out <文件>
pnpm athena-plugin generate-key backup --out <文件>
```

每条命令会印出公钥，填进 `keys.json` 和 Athena。`primary` 的文件内容放进 `publish` 环境的 secret `PLUGIN_SIGNING_KEY`，`backup` 只放进密码管理器，然后把两个文件都删掉。不要在这里用官方插件的钥匙：`repository.json` 的 `official` 里有的，规则检查和 `check` 都不会放过。

```json
{ "main": { "primary": "<公钥>", "backup": "<公钥>" } }
```

### `primary` 丢了或被偷了

1. 从环境里删掉这个 secret，查清楚钥匙是怎么泄露的。
2. 找到最后一份确定没问题的列表：用你存的那份，或者那次运行的产物 `signed` 里的 `site/v1/index.json`，GitHub 保留 90 天。凡不是我们的流程发出来的 Release，都删掉。
3. 在同一个 PR 里：
   - `keys.json`：把 `primary` 的公钥移到 `retired`，`primary` 留空；
   - `approved-packages.json`：写上那份列表里的安装包，以及文件夹还在的停用版本，做法见[下文](#approved-packagesjson)。丢掉的钥匙签过的包，写在这里的才会留在列表里。

   ```json
   { "main": { "primary": "", "backup": "<不变>", "retired": ["<旧的 primary>"] } }
   ```

4. 把 `backup` 放进 secret `PLUGIN_SIGNING_KEY`，并把这个环境的变量 `PLUGIN_SIGNING_KEY_NAME` 设成 `backup`，然后合并、批准。
5. 按下文把两把钥匙都换掉。Athena 见过 `backup` 签的列表以后，就不会再认 `primary` 签的。

从钥匙被偷到新列表发出来，这段时间我们保护不了任何人。不过官方仓库仍然可以停用某个版本。

### 两把都换

1. 生成两把新的，发布一个带新公钥的 Athena。**旧版 Athena 从此收不到我们的任何东西**，包括更新和停用，已有的内容照旧。所以要等大多数人都换了新版再往下做。
2. 在同一个 PR 里，把新公钥填进 `keys.json`，旧的都放进 `retired`，并把旧的安装包写进 `approved-packages.json`，做法见[下文](#approved-packagesjson)。插件都不用升版本。
3. 把新的 `primary` 放进 secret，删掉 `PLUGIN_SIGNING_KEY_NAME`，合并、批准。

### `approved-packages.json`

没换过钥匙时是 `[]`。换了以后，要留在列表里的每个旧安装包都写在这里，带上整个文件的 SHA-256。用一份确定没问题的列表就能生成：

```bash
node -e '
  const { index } = JSON.parse(require("node:fs").readFileSync(0, "utf8"));
  const all = JSON.parse(index).plugins.flatMap(({ id, versions }) =>
    versions.map((one) => ({ id, version: one.version, sha256: one.package.sha256 })));
  console.log(JSON.stringify(all, null, 2));
' < index.json > approved-packages.json
```

**列表里没有停用的版本。** 如果插件的文件夹里还是停用的那个版本，就什么都签不了，要在同一个 PR 里做下面两件事中的一件：

- 把那个版本也手动写进来。校验值在它的 Release 里，在文件旁边，`sha256:` 后面的部分。它仍然是停用的，也不会出现在列表里。
- 或者[删除这个插件](#删除一个插件)。

提交以后、提 PR 之前，先运行 `pnpm athena-plugin check --static`。它会停下的情况比规则检查多：校验值和 Release 里的不一样，或者 `main` 上已经有了还没发布的下一个版本、却漏写了之前已发布的那个。这两种情况都会让 **Build** 停下。

**漏了更旧的版本，什么都不会停下**。列表里就没有这个版本了，新版本被停用时，用户也退不回去。规则检查的提示会写出每个这样的版本：`only a replaced key signed these`。合并之前，把其中我们自己的写进这里。

写在这里的包能从列表安装，但不能再从文件安装。

## 仓库的设置

这些设置不在任何文件里，而钥匙安不安全全靠它们。按顺序设，设完再逐条核对一遍。

1. **谁能写仓库**：只有 `maintainers.json` 里的人。能写仓库的人可以贴规则检查会看的标签，也可以写 `rules` 状态。
2. **安全**：打开私下报告漏洞（private vulnerability reporting）。
3. **`main` 分支**，分两条规则：
   - 只有管理员能更新。规则里的例外只给管理员这个角色，而且只限 PR。
   - 对所有人：不能强推、不能删除，只能通过 PR 和合并提交修改；分支要包含最新的 `main`，并通过 **`rules`** 和 **`run`** 两项检查。
4. **标签**：只有管理员能移动或删除，但流程要能新建。
5. **Actions**：流程的令牌默认只读，流程不能批准 PR，所有外部的人的流程都要我们批准才跑。关掉自动合并。
6. **PR 标签**：建好 `high risk`、`organization confirmed` 和 `keep open`。
7. **`publish` 环境**：只许 `main` 分支用，要管理员批准。管理员可以批准自己启动的那次。
8. **Pages**：来源选 **GitHub Actions**。`github-pages` 环境只许 `main` 分支用。
9. **钥匙**：见上文。secret 放在环境里，不要放在仓库里，否则每个流程都读得到。
10. **仓库变量** `PUBLISH_PLUGINS`：设成 `true`。最后再设，然后手动启动一次 `publish.yml`。第一份列表是空的。
