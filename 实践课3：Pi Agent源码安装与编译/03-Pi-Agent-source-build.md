# Pi Agent 源码获取、依赖安装与本地编译

**姓名：** 黄家聪　**仓库：** `D:\pi-hunnu-2026`　**分支/提交：** `main` / `c3cc91632d0a1950fb122605b190233f2aa0006e`　**日期：** 2026-11-26

本次实验在同一台 Windows 电脑上完成，目标是把“源码在哪里、依赖装在哪里、构建执行了什么、正在运行哪个版本”这四件事说清楚。文中的命令都是在仓库根目录 `D:\pi-hunnu-2026` 下执行的。

## 任务一 实验准备：检查开发工具

### 1. 检查现有环境

```powershell
node --version
npm --version
git --version
```

本次最终输出（切换 Node.js 24 之后）：

| 工具 | 实际版本 | 是否满足要求 |
|---|---|---|
| Node.js | `v24.22.3` | 满足根项目 `>=22.19.0`，也满足依赖要求的 `>=24.4.0` |
| npm | `11.19.1` | 由 Node.js 24 附带，未单独安装 |
| Git | `2.55.0.windows.2` | 可用，提供 Git Bash |
| fnm | `1.39.0` | 本次使用的 Node 版本管理工具 |

**截图 S1**（显示 node/npm/git 版本，以及 fnm 版本与已安装版本列表）：

![检查 Node.js、npm、Git 版本](assets/03-source-build/01-versions.png)

*图1 本次环境：Node.js v24.22.3、npm 11.19.1、Git 2.55.0.windows.2，fnm 1.39.0 且已安装 24.* 为默认。*

### 2. 为什么要把 Node.js 切到 24

根 `package.json` 声明的是：

```json
"engines": { "node": ">=22.19.0" }
```

本机原本装的是 v22.23.2，满足这条最低要求。但第一次安装时出现了 `EBADENGINE`：`@p3/app@0.0.1` 要求 `node >=24.4.0`。虽然它不阻断本次构建（原因见任务七），但为了**完全按课程要求统一环境、从源头消除该警告**，本次改用 fnm 管理版本并切到 Node.js 24 LTS。

### 3. 用 fnm 安装并切换 Node.js 24

```powershell
fnm --version
fnm install 24
fnm use 24
fnm default 24
node -v
npm -v
```

实际过程：

```text
fnm 1.39.0
Installing Node v24.22.3 (x64)
Using Node v24.22.3
v24.22.3
11.19.1
```

几个参数的含义：

- `install` 下载并解压指定系列的最新补丁版本（本次为 v24.22.3）；
- `use` 只切换**当前终端**使用的版本；
- `default` 设置新开终端的默认版本，避免每次手动 `use`。

fnm 通过 `fnm env --use-on-cd` 注入环境变量，需要在 PowerShell 配置文件里初始化一次：

```powershell
fnm env --use-on-cd --shell powershell | Out-String | Invoke-Expression
```

这条命令写进 `$PROFILE` 后，新开的终端会自动加载；带 `--use-on-cd` 时，进入含有 `.node-version` 的目录会再自动切换。


*图1-2 fnm 安装 Node.js 24 并切换后，node 为 v24.22.3、npm 为 11.19.1。*

## 任务二 下载课程仓库源码

本次使用的本地仓库为 `D:\pi-hunnu-2026`，用以下命令确认来源和版本：

```powershell
Get-Location
git remote -v
git branch --show-current
git rev-parse HEAD
git status --short
```

实际结果：

| 检查项 | 结果 |
|---|---|
| 当前目录 | `D:\pi-hunnu-2026` |
| 远端 origin | `https://github.com/nai-long-g/pi-hunnu-2026.git` |
| 当前分支 | `main` |
| 提交编号 | `c3cc91632d0a1950fb122605b190233f2aa0006e` |
| 工作区状态 | 干净（无未提交改动） |

提交信息为 `feat(p2): ordered file pills in the composer, files marked in place for the model`，与远端 `main` 一致。

**截图 S2**（显示目录、远端、分支、提交号）：

![仓库信息](assets/03-source-build/02-repo-info.png)

*图2 本地目录、origin 地址、当前分支与完整提交号。*

> 说明：`git remote -v` 显示的是小组在组织内 fork 的仓库 `nai-long-g/pi-hunnu-2026`，它与上游 `main` 同分支同提交，源码内容与课程组织的公共仓库完全一致。

## 任务三 阅读配置，确认安装与编译的依据

查看仓库根目录的 `README.md`、`package.json`、`package-lock.json`，以及 `packages/` 下的子包结构，重点看两个地方。

### 1. `engines`：Node.js 版本要求

写在**根 `package.json`** 的 `engines.node` 字段里，值为 `>=22.19.0`。这条声明是“最低版本”，不是固定版本；某个工作区依赖可能要求更高版本。

### 2. `scripts.build`：`npm run build` 到底执行什么

```json
"build": "cd packages/telemetry && npm run build && cd ../schema && npm run build && ... && cd ../coding-agent && npm run build"
```

它**不是**让 npm 自动编译所有项目，而是由项目自己写的一条串行命令：依次 `cd` 进入 11 个包，在每个包目录里再执行该包自己的 `npm run build`。`&&` 表示前一步成功才继续，所以任何一个子包失败，后面的包都不会构建。

本项目使用 **npm workspaces** 管理多个包（`workspaces` 字段包含 `packages/*`、`apps/*` 以及几个示例目录），因此依赖必须从**根目录**统一安装一次，不能在每个子包各装一份、各生成一个锁文件。

**截图 S3**（可两图：`engines` 与 `scripts.build`）：

![engines 与 scripts.build](assets/03-source-build/03-package-json.png)

*图3 根 package.json 中的 `engines.node` 与 `scripts.build` 定义。*

## 任务四 安装项目依赖

### 1. 执行安装

在仓库根目录执行：

```powershell
npm install --ignore-scripts
```

实际输出（节选）：

```text
npm warn deprecated prebuild-install@7.1.3: No longer maintained.
npm warn deprecated node-domexception@1.0.0: Use your platform's native DOMException instead

added 326 packages in 26s

57 packages are looking for funding
```

结果核对：

| 检查项 | 结果 |
|---|---|
| 运行环境 | Node.js `v24.22.3` / npm `11.19.1` |
| 安装包数量 | 326 个，耗时 26 秒 |
| `node_modules` | 已创建，顶层 225 个目录 |
| 工作区链接 | 共 18 个 Junction：`@earendil-works/` 下 17 个包 + 顶层 `chord` |
| 关键构建工具 | `typescript`、`esbuild`、`vitest`、`quickjs-wasi` 均已安装 |
| `EBADENGINE` | 无（Node.js 24 满足 `@p3/app` 的 `>=24.4.0`） |
| 退出码 | `0` |

这条命令的作用：

- 读 `package.json` 与 `package-lock.json`，按锁定版本解析并下载依赖；
- 建立 `node_modules`，并把 `workspaces` 里的本地包以链接形式接进来，所以子包之间可以直接互相引用；
- `--ignore-scripts` 跳过 `postinstall`、`prepare` 这类安装期自动脚本，只装包、不执行代码；这不影响之后主动跑 `npm run build`。

**截图 S4**（安装结束的输出，含警告与汇总行）：

![安装依赖的输出](assets/03-source-build/04-install.png)

*图4 `npm install --ignore-scripts` 结束时的输出：两条 deprecated 警告、326 packages 汇总，Node.js 24 下已无 EBADENGINE。*

### 2. 两种警告怎么读

- **`deprecated`**：`prebuild-install`、`node-domexception` 已停止维护或建议改用平台原生实现，属于上游依赖的提示，不影响安装结果。
- **审计结果**：本次输出没有出现 `vulnerabilities` 统计行，说明该次审计没有报告已知漏洞。这**不等于**“构建一定成功”，也不代表依赖绝对安全，只是审计结果的一种呈现。没有执行 `npm audit fix --force`，避免它擅自改动课程使用的依赖版本。

> 对照记录：在 Node.js 22.23.2 下安装时，同样这条命令还会额外输出 `EBADENGINE`（`@p3/app` 要求 `>=24.4.0`）。切到 Node.js 24 后该警告消失，说明版本要求已被满足，处理过程见任务七。

## 任务五 本地编译与构建产物验证

### 1. 首次构建

```powershell
npm run build
```

本次过程要点：

- 日志按 `telemetry → schema → chord → tui → codemode → mcp → ai → durable → env → agent → coding-agent` 顺序进入各子包，与根 `scripts.build` 的顺序一致；
- 走到 `ai` 包时会先生成模型目录数据（模型清单、能力、价格等配置 JSON），这一步需要联网，**不是下载模型权重**；
- 最后的 `coding-agent` 包先 `tsc` 编译到 `dist`，再用 esbuild 打成 bundle。

结束时最后一段输出：

```text
> @earendil-works/pi-coding-agent@1.5.2 copy-assets
> node ../../scripts/package-files.mjs copy "src/modes/interactive/theme/*.json" ...

Built packages\coding-agent\dist\bundle (84 files, 9.4 MiB)
```

| 检查项 | 结果 |
|---|---|
| 运行环境 | Node.js `v24.22.3` / npm `11.19.1` |
| 构建是否完成 | 是，日志末尾为 bundle 生成成功 |
| 是否出现 `error TS` / 失败 | 无 |
| 产物目录 | `packages\coding-agent\dist\bundle\`，84 个文件，9.4 MiB |
| 退出码 | `0` |

**截图 S5-1**（构建结束的最后一段，含退出码）：

![构建结束](assets/03-source-build/05-build.png)

*图5 `npm run build` 结束时的输出与退出码 0。*

### 2. 检查并运行产物

```powershell
Test-Path .\packages\coding-agent\dist\bundle\cli.js
node .\packages\coding-agent\dist\bundle\cli.js --version
```

实际结果：

```text
True
1.5.2
```

第一条 `True` 证明入口文件确实存在；第二条输出 `1.5.2`，与仓库根 `package.json` 的版本一致，说明这个 CLI 是**本次源码构建出来的**，而不是第一次实践装的那个全局版本。

**截图 S5-2**（`Test-Path` 与 `--version` 两条命令及输出）：

![产物验证](assets/03-source-build/06-verify.png)

*图6 入口文件存在检查与本地产物版本号 1.5.2。*

`dist` 是构建产物目录。以后改程序应改 `src` 下的源码再重新构建，直接改 `dist` 里的文件会在下次构建时被覆盖。

### 3. 后续重新构建

首次构建成功后，模型目录数据已经生成且仍然有效，之后可以用：

```powershell
npm run build:offline
```

它仍会重新编译各包，但复用已有模型数据、不联网。它不是首次安装或首次初始化的替代品；如果提示数据缺失或过期，仍需联网重新执行 `npm run build`。

## 任务六 启动本地源码版本并完成一次会话

### 1. 验证源码入口

```powershell
.\pi-test.bat --version
```

实际输出：

```text
1.5.2
```

退出码 `0`。这个脚本名叫 `test`，但它是**运行本地源码**的入口：`.bat` 调用 `.ps1`，由 Node.js 加载 `packages/coding-agent/src/cli.ts`，不经过 `dist`。所以它和上一步的 `dist/bundle/cli.js` 是两条不同的运行路径。

### 2. 启动交互界面

```powershell
.\pi-test.bat
```

本地源码版默认与全局安装共用 `~/.pi/agent` 配置目录，因此第一次实践课已登录且凭据仍有效时，启动后无需重新 `/login`。这属于**复用用户配置**，不代表运行的是全局 `pi`。

会话中提出的问题：

```text
请用一句话说明源码和编译产物的区别。只回答问题，不修改文件。
```

**截图 S6**（启动命令与终端上下文、Pi 界面、自己的提示词、实际模型回复；可分多张）：

![源码版界面](assets/03-source-build/07-session.png)

*图7 `.\pi-test.bat` 启动的本地源码版界面与会话回复。*

### 3. 两个入口分别适合什么场景

| 入口 | 运行的是什么 | 适合场景 |
|---|---|---|
| `.\pi-test.bat` | `src/cli.ts` 源码，实时解析 TypeScript | 改代码后立刻验证、调试、看最新源码行为 |
| `node .\packages\coding-agent\dist\bundle\cli.js` | 构建产出的 bundle | 验证构建结果、接近发布形态的运行、对比“源码能跑但打包后有问题” |

回答报告要求的两个问题：

1. **本次如何确保运行的是本地源码？** 用 `.\pi-test.bat` 启动，它的执行链是 `.bat → .ps1 → packages/coding-agent/src/cli.ts`，不读 `dist`；同时用 `--version` 输出 `1.5.2` 与仓库版本对齐，而 `pi --version` 走的是全局安装，两者路径不同。
2. **源码入口与 `dist/bundle/cli.js` 分别适合什么场景？** 见上表：源码入口用于开发调试，产物入口用于验证构建与模拟真实发布运行。

## 任务七 遇到的困难与解决（重点）

### 困难一：`EBADENGINE` 警告——依赖要求的 Node 版本高于本机

**现象：** 第一次在 Node.js `v22.23.2` 下执行 `npm install --ignore-scripts`，开头连续出现：

```text
npm warn EBADENGINE   package: '@p3/app@0.0.1',
npm warn EBADENGINE   required: { node: '>=24.4.0' },
npm warn EBADENGINE   current: { node: 'v22.23.2', npm: '10.9.8' }
```

根 `engines` 只要求 `>=22.19.0`，本机明明满足，却仍报"不支持"，这是最容易误判的地方。

**原因分析：**

根 `engines` 是**项目自己声明的最低版本**，npm 不会拿它去校验每一个依赖；真正被检查的是**每个包自己的 `engines` 字段**。`@p3/app` 这个工作区包声明了 `node >=24.4.0`，本机 22.23.2 低于它，于是逐条报出不满足。

**判断它是否致命：**

1. 先看命令结果：仍然输出 `added 328 packages`，退出码 `0`，`node_modules` 正常生成、工作区链接存在 —— 说明只是警告，安装没失败。
2. 再看构建范围：根 `scripts.build` 只串行构建 `packages/` 下的 11 个包，**不包含 `apps/`**；`@p3/app` 在 `apps/` 下，不在构建链里，所以当时也没有阻断构建。

**最终解决：改用 fnm 切换到 Node.js 24**

虽然确认了不致命，但为了完全符合课程"统一使用 24 LTS"的要求、并从源头消除警告，决定不再将就：

```powershell
winget install Schniz.fnm
fnm install 24
fnm use 24
fnm default 24
```

切换后重新删除 `node_modules` 并安装，对比结果：

| 项目 | Node 22.23.2（npm 10.9.8） | Node 24.22.3（npm 11.19.1） |
|---|---|---|
| `EBADENGINE` | 出现 2 条 | **无** |
| 安装汇总 | added 328 packages in 30s | added 326 packages in 26s |
| 构建结果 | 成功，84 files / 9.4 MiB | 成功，84 files / 9.4 MiB |

**踩到的坑：** 第一次开窗口执行时 `node -v` 仍是 `v22.23.2`，安装照样报 EBADENGINE。原因是 **fnm 只装好并不会自动生效**，必须让 `fnm env` 注入的环境变量在当前会话里执行过：

```powershell
fnm env --use-on-cd --shell powershell | Out-String | Invoke-Expression
```

把它写进 `$PROFILE` 后，新开终端才会自动加载；否则终端里的 `node` 仍然是系统装的旧版本。确认方式是先 `node -v` 看到 `v24.22.3`，再执行安装。

### 困难二：区分“全局 pi”和“本地源码 pi”

**现象：** 第一次实践课装过全局 `pi`（`C:\Users\chris-huang\.pi\agent\bin\pi.ps1`），直接敲 `pi` 会启动那个旧版本，无法证明当前源码能运行。

**解决：** 统一用 `.\pi-test.bat` 进入源码版，用 `node .\packages\coding-agent\dist\bundle\cli.js` 进入产物版，两者都显式指定路径，不依赖 PATH 里的 `pi`。同时在报告里分别记录“本地程序启动成功”和“模型调用结果”，避免把模型服务不可用误判成编译失败。

### 困难三：依赖不能按子包分别安装

**现象：** 仓库有 11 个子包，直觉上会想进每个包各跑一次 `npm install`。

**解决：** 读根 `package.json` 的 `workspaces` 后确认这是 npm workspaces 单仓结构，只在根目录安装一次，子包通过 Junction 链接互相引用；`package-lock.json` 也只有根目录一份，不在子包重复生成锁文件。

## 小结

- 源码在本机 `D:\pi-hunnu-2026`，`main` 分支，提交 `c3cc91632d0a1950fb122605b190233f2aa0006e`；
- 用 fnm 把 Node.js 切到 `v24.22.3`（npm `11.19.1`），`EBADENGINE` 随之消失；
- 依赖装在仓库根目录 `node_modules`，326 个包，17 个工作区链接；
- `npm run build` 由根脚本串行驱动 11 个子包，构建产物在 `packages/coding-agent/dist/bundle`（84 个文件，9.4 MiB）；
- 本地源码入口与产物入口均输出版本 `1.5.2`，退出码 `0`，两者都跑通了。
