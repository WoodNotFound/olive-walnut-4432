# 从这个模板开始

[English](GUIDE.md) | 简体中文

工具插件让 Athena 多会做一件事。这个模板用用户的 Key，在一个并不存在的词典里查单词。

这份说明写给你，也就是插件作者。请从你复制的那份里删掉 `GUIDE.md` 和 `GUIDE.zh_CN.md`。`README.md` 是另一回事：它是用户安装前在 Athena 里看到的介绍。

## 要改哪些地方

1. **文件夹。** 把这个文件夹复制到 `plugins/<作者>/<名字>/`。`<作者>` 是你的 GitHub 用户名，用小写；`<名字>` 只能有 `a-z`、`0-9` 和 `-`。
2. **id。** 在 `athena-plugin.json` 里改成 `community.<作者>.<名字>`，和两层文件夹的名字一致。想好再定，以后不能改：用户保存的内容都记在它名下。
3. **名称。** 改 `meta.name`、`meta.summary` 和 `meta.category`。分类只能是 `search`（搜索与资料）、`content`（内容处理）、`life`（生活）、`development`（开发）或 `other`（其他）。
4. **插件做的事：**
   - `settings.apiKey`：Key 只会发到 `sendTo` 写的地址。服务不需要 Key 时，见下文。
   - `contributes`：`toolSummary` 用一行英文写明这些工具用来做什么。模型一开始只看得到这一行，需要时才加载工具。然后是 `tools`：每个工具的 `description` 也是给模型看的，用英文写，说明它返回什么；用户看到的是 `title`。
   - `src/index.ts`：每个工具注册一次（`api.tools.register`），名字和清单里的一样。
   - `src/index.test.ts`：服务会怎么回答。
5. **介绍和图标。** 改 `README.md`、`README.zh_CN.md`（不需要就删掉）和 `icon.svg`。现在的图标只是占位，请换成你自己的。

图标用 `icon.svg` 或 `icon.png`，只放一个，要小于 64 KB，显示在白底上。SVG 的 `width` 和 `height` 要写成纯数字，不能有脚本和 `style` 属性，也不能引用外面的内容。路径里的数字之间都要有空格或逗号，否则 macOS 画不出来。哪里不对，`pnpm athena-plugin check` 会说。

每个字段的意思，见官方插件仓库里的 `docs/tool-plugins.zh_CN.md`。本仓库的 README 里有官方仓库的链接。

### 不需要 Key 时

- `athena-plugin.json`：删掉 `settings`。
- `src/index.ts`：`api.fetch` 的第一个参数原来是带 `account`、`field` 和 `path` 的对象，换成完整的地址；再删掉 `secret` 和 401 的报错。这时 `account` 已经用不到，把 `async (input, { account, signal })` 改成 `async (input, { signal })`：

  ```ts
  const response = await api.fetch(`https://api.example.com/v1/words/${word}`, { signal });
  ```

- `src/index.test.ts`：删掉 `KEY`、`secrets`，以及两处和 Key 有关的检查：`authorization` 请求头和 401 的回答。测试里的 `account` 要留着：Athena 会把它交给每个工具。
- 两份 README：删掉和 Key 有关的内容，步骤里也有。

## 跑测试

需要 Node 24 或更新的版本，以及 pnpm。先在仓库最上层运行一次 `pnpm install`，然后在那里运行：

```bash
pnpm athena-plugin test plugins/<作者>/<名字>
```

它会复制这个文件夹，按 `pnpm-lock.yaml` 装好依赖，启动插件，再运行每个 `*.test.ts`。测试不会访问真实的服务，也没有真实的 Key：由测试自己代替服务回答。文件最外层的 `test(…)` 前面不要写 `await`，否则这个文件永远跑不完，五分钟后失败，也不说原因。

想在 Athena 里试用，就打一个包，再用**设置 → 插件 → 从文件安装…**安装它：

```bash
pnpm athena-plugin package plugins/<作者>/<名字>   # 写到 dist/<id>-<version>.athenapkg
```

## 检查类型

这个仓库的检查不看类型，要在自己的电脑上查。在插件的文件夹里运行：

```bash
pnpm install --ignore-workspace
pnpm exec tsc --noEmit --strict --skipLibCheck --target esnext --module preserve src/*.ts
```

插件的文件夹里不能放 `tsconfig.json`，所以选项都写在命令里。运行后多出来的 `node_modules` 只留在你的电脑上。

## 添加依赖

```bash
pnpm add --ignore-workspace --save-exact <包名>
```

`package.json` 和 `pnpm-lock.yaml` 会一起改动，要一起保留。版本号必须写死，在 npm 上发布不到一天的版本装不上。如果 pnpm 为了这样的版本在文件夹里写了 `pnpm-workspace.yaml`，删掉它，换一个早一点的版本。

依赖自带的安装脚本在这里从来不会运行。pnpm 最后报 "Ignored build scripts" 并建议运行 `pnpm approve-builds` 时，依赖其实已经加好了，不用理会，也不要批准任何脚本。

依赖自己没带许可证文件时，要在 `licenses/<包名>.txt` 里补一份，打包时会提醒。
