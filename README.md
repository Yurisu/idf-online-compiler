# ESP-IDF Online Compiler

在浏览器里贴一份 `main/main.c`（可选 `sdkconfig.defaults`、`main/idf_component.yml`），选好芯片，云端用官方 `espressif/idf` Docker 镜像执行 `idf.py build`，然后下载加密后的固件产物——本地不需要装 ESP-IDF。

**线上实例**：<https://idf-online-compiler.pages.dev>

本项目由 Arduino Online Compiler 改造而来：OAuth / 双 token 降级、Workflow 派发、状态轮询、产物代理下载、工程包安全解压这些基础设施保持不变，编译侧从 PlatformIO + Arduino 换成了 **ESP-IDF（CMake + idf.py）**。

---

## 它到底是怎么跑起来的

```
┌────────────┐  POST /api/compile          ┌─────────────────────┐  workflow_dispatch   ┌───────────────────┐
│  浏览器     │ ──────────────────────────▶ │ Pages Functions      │ ───────────────────▶ │ GitHub Actions     │
│  (Vue SPA) │ ◀────────────────────────── │ functions/[[path]].ts│ ◀─────────────────── │ idf-compile.yml    │
└────────────┘  { requestId, runId }        └─────────────────────┘   读 run / 产物 / 日志 └───────────────────┘
      │                                                                                        │
      │ GET /api/status/<id>            每 10s 轮询                                             │ docker pull espressif/idf
      │ GET /api/artifacts/<runId>/<artifactId>   流式下载                                       │ idf.py set-target + build
      ▼                                                                                        ▼
 firmware-<requestId>-password.zip  ◀────────────────────────────────────────────  actions/upload-artifact
```

三块职责分得很干净：

| 模块 | 位置 | 职责 |
| --- | --- | --- |
| 前端 | `frontend/` | 编辑器、表单、状态机、轮询、下载。纯静态，部署到 Pages |
| 后端 | `functions/[[path]].ts` | OAuth、会话 cookie、输入校验、代理 GitHub API。**token 只活在这里** |
| 构建 | `.github/workflows/idf-compile.yml` | 真正干活：拉镜像、跑 `idf.py`、打包加密产物 |

关键设计：浏览器永远接触不到 GitHub token，所有 GitHub 调用都由 Functions 用服务端凭据发起。

---

## 功能

- 在线编辑：`main/main.c` 或 `main/main.cpp`（C/C++ 切换）、`sdkconfig.defaults`、`main/idf_component.yml`；两个 `CMakeLists.txt` 由工作流自动生成，首次进入自带可编译示例。
- 工程包 URL：完整 ESP-IDF 工程的 zip/tar.gz，由 Actions 下载解压（支持 `components/`、自定义分区表等）。
- 芯片目标下拉框：`esp32`、`esp32s2`、`esp32s3`、`esp32c2`、`esp32c3`、`esp32c5`、`esp32c6`、`esp32c61`、`esp32h2`、`esp32p4`。
- ESP-IDF 版本可选，取值为 `espressif/idf` 镜像 tag（默认 `v6.0.2`）。
- 本地自动保存草稿、压缩包密码、版本与最近一次编译状态，刷新后自动恢复并继续轮询。
- 产物为加密 zip：`firmware-<request_id>-password.zip`，内含分段 bin、`merged-0x0.bin` 和现成的 esptool 命令。
- 编译失败自动拉取失败 job 的日志并抽取错误上下文（识别 GCC、CMake、ninja 错误）。
- 双 token 策略：平台 `GITHUB_SERVICE_TOKEN` 优先，遇到 401/403/429 自动降级到个人 OAuth 授权。
- 中英双语界面。

---

## 目录结构

```
.
├── frontend/                        Vue 3 + Vite SPA（编辑器、状态轮询、下载）
│   └── src/components/
│       ├── CodeEditor.vue           CodeMirror 6 封装（cpp / ini / yaml）
│       └── CompileForm.vue          表单 + 编译状态机
├── functions/[[path]].ts            Cloudflare Pages Function：OAuth、会话、校验、GitHub API 代理
├── scripts/idf-build.sh             容器内执行 set-target + idf.py build
├── scripts/collect-artifacts.sh     按 build/flasher_args.json 收集产物、合并 merged-0x0.bin、生成 flash 命令
├── scripts/verify-bundle.sh         collect-artifacts.sh 自测（伪造 build 目录与 esptool）
├── scripts/download-project.py      工程包下载与安全解压
├── scripts/test-download-project.py 工程包下载/解压 + 工作流 Prepare 步骤单元测试
├── .github/workflows/
│   ├── idf-compile.yml              编译流水线（手动/API 触发）
│   └── deploy-pages.yml             push 到 main 时自动构建并部署 Pages
├── .dev.vars.example                本地开发的环境变量模板
└── AGENTS.md                        仓库约定
```

---

## 支持范围

| 项目 | 支持情况 |
| --- | --- |
| ESP-IDF 版本 | 任意存在的 `espressif/idf` 镜像 tag：`v6.0.2`、`v5.4.1`、`v5.4`、`release-v5.5`、`latest` 等；默认 `v6.0.2` |
| 芯片目标 | 上述 10 种；所选芯片需要被该 IDF 版本支持（例如 `esp32c5`/`esp32c61` 需要 v5.5+） |
| 网页输入体积上限 | `main.c` ≤ 40KB，`sdkconfig.defaults` ≤ 8KB，`idf_component.yml` ≤ 4KB |
| Actions 工程包体积上限 | 下载 ≤ 50 MiB，解压后 ≤ 200 MiB，最多 10000 个条目 |
| 组件依赖 | 在线编辑模式只允许 ESP Component Registry 依赖；拒绝 `git`、`path`、`override_path`、`registry_url`、`service_url` 和 `http(s)://` |
| 压缩包密码 | 8–64 位，**只允许字母和数字** |

最小可用 `main/main.c`：

```c
#include <stdio.h>

void app_main(void)
{
    printf("Hello ESP-IDF\n");
}
```

C++ 写法：切换到 `main.cpp`，入口声明为 `extern "C" void app_main(void)`。

---

## 部署到 Cloudflare Pages（完整流程）

整条链路有 6 步。**按顺序做，跳过任何一步都会表现为"编译按钮是灰的 / 一直失败"**。

### 0. 前置条件

- Cloudflare 账号（Pages 免费额度足够）
- GitHub 账号，仓库已 push 到 `main`
- 本机：Node 20+、npm、`npx`（不需要全局装 wrangler，也不需要 bash）
- 一个能联网的终端（Windows PowerShell / macOS / Linux 都行）

### 1. 创建 Pages 项目

```bash
npx wrangler@4 login
npx wrangler@4 pages project create idf-online-compiler --production-branch main
```

项目名决定域名：`https://<项目名>.pages.dev`。

> ⚠️ **第一次 deploy 之前，这个域名是打不开的**。别急着去 GitHub 配 OAuth 回调地址。

### 2. 造两把最小权限的钥匙

必须分成两把，**不要用个人大权限 token 顶替**（详见「踩过的坑 #4」）。

#### 2.1 GitHub：服务端调用用（细粒度 PAT）

打开 <https://github.com/settings/personal-access-tokens/new>：

| 字段 | 值 |
| --- | --- |
| Token name | `idf-online-compiler-service` |
| Expiration | 90 天 |
| Resource owner | 你自己的账号 |
| Repository access | **Only select repositories** → 只勾本仓库 |
| Permissions | **Actions: Read and write**（Metadata: Read-only 是系统强制，无法去掉） |

它只需要做三件事：触发 `workflow_dispatch`、读 run 状态、下载 artifact。

> ⚠️ **token 值只显示一次**。GitHub 可能弹 sudo 二次验证，验证回来后页面会跳到列表页，值就永久看不到了。生成后立刻复制。

#### 2.2 Cloudflare：CI 部署用（API Token）

打开 <https://dash.cloudflare.com/profile/api-tokens> → **创建令牌** → **从头开始** → **从 Account 策略开始**：

| 字段 | 值 |
| --- | --- |
| 名称 | `idf-online-compiler pages deploy` |
| 权限 | **Cloudflare Pages: 编辑**（只要这一项） |
| 有效期 | 1 年 |

> ⚠️ CF 的 OAuth 凭据（`wrangler login` 拿到的）**不能**用来创建 API token，会返回 `9109 Unauthorized to access requested resource`。只能在面板里点。

### 3. 灌环境变量

#### 3.1 Pages（Functions 运行时）

```bash
# macOS / Linux / Git Bash
printf '%s' "$VALUE" | npx wrangler@4 pages secret put NAME --project-name idf-online-compiler

# Windows PowerShell
$VALUE | npx wrangler@4 pages secret put NAME --project-name idf-online-compiler
```

| 变量 | 说明 |
| --- | --- |
| `GITHUB_SERVICE_TOKEN` | **必填**（服务 token 模式）——就是 2.1 那个 PAT |
| `GITHUB_CLIENT_ID` / `GITHUB_CLIENT_SECRET` | 可选，仅在启用「个人 GitHub 授权」时需要；纯服务 token 模式可以留空 |
| `GITHUB_OAUTH_REDIRECT_URI` | 必须与 OAuth App 回调**完全一致**，如 `https://<域名>/auth/callback` |
| `SESSION_SECRET` | 32+ 字节随机串（会话 cookie 的 HMAC 密钥） |
| `GITHUB_REPO_OWNER` | 承载 Actions 的仓库 owner，**fork 的话填自己** |
| `GITHUB_REPO_NAME` | 仓库名，如 `idf-online-compiler` |
| `GITHUB_WORKFLOW_ID` | `idf-compile.yml` |
| `GITHUB_WORKFLOW_REF` | 默认 `main` |
| `FRONTEND_URL` | 授权完成后的跳转地址，如 `https://<域名>/` |
| `ALLOWED_ORIGINS` | 允许的跨域来源，逗号分隔，如 `https://<域名>` |
| `GITHUB_REQUIRE_PRIVATE_REPO` | 访问私有仓库时设为 `true`（会申请 `repo` scope） |

#### 3.2 仓库 secrets（CI 部署用）

```bash
gh secret set CLOUDFLARE_API_TOKEN  -R <owner>/<repo>   # 粘贴 2.2 的值
gh secret set CLOUDFLARE_ACCOUNT_ID -R <owner>/<repo>   # 账户 ID，见 wrangler whoami
```

### 4. 第一次部署

```bash
cd frontend && npm ci && npm run build && cd ..
npx wrangler@4 pages deploy frontend/dist --project-name idf-online-compiler --branch main
```

wrangler 会自动把仓库根目录的 `functions/` 一起打包（日志里会出现 `Uploading Functions bundle`），不需要额外配置。

> ⚠️ **改完 Pages secret 必须重新 deploy 才生效**（坑 #2）。这是最容易漏的一步。

### 5. 接上自动部署

仓库已包含 `.github/workflows/deploy-pages.yml`：push 到 `main` 且改动涉及 `frontend/**`、`functions/**` 或该 workflow 自身时，自动执行

```
npm ci → npm run typecheck → npm run build → wrangler pages deploy
```

前提是 3.2 的两个 repo secret 已配好，否则 `Deploy` 步骤会因认证失败挂掉。

只想手动触发，也可以在 Actions 页面点 `Run workflow`。

### 6. 验收清单（全绿才算部署完）

```bash
D=https://idf-online-compiler.pages.dev

# 1) 运行时变量生效：重点看 serviceTokenAvailable / defaultTokenSource
curl -s $D/api/session
# {"authenticated":false,"serviceTokenAvailable":true,"defaultTokenSource":"service",...}

# 2) 派发一次真实编译（字段名是 artifactPassword，密码只能字母数字）
curl -s -X POST $D/api/compile -H 'Content-Type: application/json' -d '{
  "encodedMain":"aW50IG1haW4odm9pZCl7fQ==",
  "mainFile":"main.c",
  "target":"esp32c3",
  "artifactPassword":"E2eTestPass123"
}'
# {"requestId":"...","runId":123456,"htmlUrl":"...","tokenSource":"service"}

# 3) 轮询到 completed/success（首跑要拉 ~5GB 镜像，几分钟正常）
curl -s $D/api/status/<requestId>

# 4) 下载并解包（外层无密码，内层是加密 zip）
curl -sL -o out.zip "$D/api/artifacts/<runId>/<artifactId>"
unzip out.zip              # Windows 可用 7z x out.zip
unzip -P E2eTestPass123 out/firmware-*-password.zip
cat out/flash_args.txt
```

| 检查项 | 期望 |
| --- | --- |
| `GET /` | 200，页面正常渲染 |
| `GET /api/session` | `serviceTokenAvailable: true` |
| `POST /api/compile` | 返回 `runId` 且 `tokenSource: "service"` |
| Actions 运行 | `completed / success` |
| 产物解包 | 含 `merged-0x0.bin`、`flash_args.txt`、`bootloader/`、`partition_table/` |

### （可选）启用「个人 GitHub 授权」登录

服务 token 模式下，任何访客都能直接编译（**消耗你的 Actions 额度**）。若想让每个用户用自己配额：

1. <https://github.com/settings/developers> → New OAuth App
2. Authorization callback URL 填 `https://<域名>/auth/callback`
3. 把 Client ID / Secret 写入 Pages 的两个变量，并把 `GITHUB_OAUTH_REDIRECT_URI` 设成同一个地址
4. 重新部署

代码本身支持双 token：`GITHUB_SERVICE_TOKEN` 优先，遇到 401/403/429 自动降级到用户授权。

---

## 本地开发

```bash
# 1) 前端依赖 + 构建
npm ci --prefix frontend

# 2) 准备本地变量（.dev.vars 已被 .gitignore 忽略）
cp .dev.vars.example .dev.vars        # Windows: Copy-Item .dev.vars.example .dev.vars
#   ⚠️ 把 GITHUB_REPO_OWNER 改成你自己！模板里默认值是上游仓库

# 3) 起 Functions（:8787）+ Vite（:5173，/api 与 /auth 已代理到 8787）
npx wrangler@4 pages dev frontend/dist --port 8787
npm run dev --prefix frontend
```

常用脚本：

```bash
npm run typecheck --prefix frontend   # vue-tsc
npm run build --prefix frontend       # vite build
bash scripts/verify-bundle.sh         # collect-artifacts.sh 自测（需要 bash）
python3 scripts/test-download-project.py   # 工程包下载/解压单元测试（需要 bash）
```

> Windows 默认没有 `bash`，上面两个脚本会报 `FileNotFoundError: [WinError 2]`。用 Git Bash / WSL，或者只在 CI 里跑（CI 是 ubuntu-latest，没问题）。

---

## 输入方式

| 方式 | 传给工作流的输入 | 说明 |
| --- | --- | --- |
| 在线编辑 | `encoded_main` + `main_file`，可选 `encoded_sdkconfig`、`encoded_manifest` | Base64 编码；工作流生成根 `CMakeLists.txt`（`project(firmware)`）与 `main/CMakeLists.txt` |
| 工程包 / Actions 手动 | `project_url` | HTTP/HTTPS 链接，工作流用 `scripts/download-project.py` 下载并解压 |
| 两者共用 | `target`、`idf_version`、`request_id`、`artifact_password` | `target` 在线编辑默认 `esp32`；工程包模式留空时沿用工程的 `sdkconfig`/`sdkconfig.defaults` 中的 `CONFIG_IDF_TARGET` |

优先级：`project_url` 非空时忽略在线编辑的文件；下载、解压或校验失败会直接终止，**不会回退**到 Base64 输入。

工程包要求：

- 仅支持 ZIP 或 tar.gz；
- 压缩包**根目录**必须有 `CMakeLists.txt` 且包含 `project(...)`；若压缩包只有一个顶层文件夹（如 GitHub 的 Download ZIP 产生的 `repo-main/`），会自动展开；
- 只接受普通文件和目录，符号链接、硬链接、特殊文件、绝对路径和 `..` 穿越都会被拒绝；
- 工程包里的 `build/` 目录会在编译前删除；`sdkconfig` 保留。

网页提交的 URL 仅允许 `https://`，并拒绝本机/内网地址；Actions 手动填写的链接允许 `http://`。

---

## 编译流水线

```
浏览器                      Pages Functions                    GitHub Actions
  │ POST /api/compile {encodedMain, mainFile, encodedSdkconfig?, encodedManifest?, target, idfVersion?, artifactPassword}
  │                   或 {projectUrl, target?, idfVersion?, artifactPassword}
  │────────────────────────▶ 校验体积/密码/target/版本/组件清单
  │                          workflow_dispatch ─────────────▶ 建 run（run-name 含 request_id）
  │◀── {requestId, runId}
  │ GET /api/status/<runId|requestId>（10s 轮询）
  │ GET /api/artifacts/<runId>/<artifactId>  流式回传产物
  │ GET /api/jobs/<jobId>  失败时拉日志抽错误上下文
```

工作流步骤：解码输入或下载工程包 → 防御性校验 → 腾出磁盘 → `docker pull espressif/idf:<版本>` → 恢复 ccache 与组件缓存 → 容器内 `idf.py set-target` + `idf.py build` → 收集产物 → 打包加密 zip → 上传 artifact（保留 1 天）→ 写 Job Summary。

实测：`esp32c3` + `v6.0.2` 空缓存约 **2m50s**（含拉镜像）；有缓存后更快。工作流超时 30 分钟。

### 产物内容

```
firmware-<request_id>-password.zip
├── bootloader/bootloader.bin
├── partition_table/partition-table.bin
├── ota_data_initial.bin          （分区表含 otadata 时）
├── firmware.bin                  （应用；工程包模式下为 <project名>.bin）
├── firmware.elf / firmware.map
├── merged-0x0.bin                ← 单文件镜像，含全部分段，直刷 0x0
├── flash_args.txt                ← 现成的 esptool 命令
├── flasher_args.json, sdkconfig
├── build.log
└── BUILD-INFO.txt
```

`flash_args.txt` 示例（esp32c3）：

```bash
# 方式一（推荐）
esptool.py --chip esp32c3 -p COM_PORT -b 460800 write_flash 0x0 merged-0x0.bin

# 方式二（分段，与 idf.py flash 一致）
esptool.py --chip esp32c3 -p COM_PORT -b 460800 --before default_reset --after hard_reset write_flash \
  --flash_mode dio --flash_size 2MB --flash_freq 80m \
  0x0 bootloader/bootloader.bin 0x8000 partition_table/partition-table.bin 0x10000 firmware.bin
```

分段偏移全部取自 `build/flasher_args.json`，所以 bootloader 偏移（esp32/esp32s2 为 `0x1000`，esp32p4 为 `0x2000`，其他为 `0x0`）和自定义分区表都会自动正确。

---

## 踩过的坑（按症状查）

| # | 症状 | 根因 | 处理 |
| --- | --- | --- | --- |
| 1 | `gh workflow list` 是空的；`/actions/workflows` 返回 `total_count: 0`；派发报 `404: workflow idf-compile.yml not found on the default branch` | **fork 的仓库默认禁用 Actions** | 见下方详解 1 |
| 2 | `pages secret list` 里明明有 `GITHUB_SERVICE_TOKEN`，但 `/api/session` 一直 `serviceTokenAvailable: false`，编译报「平台未配置可用的 GitHub 凭据」 | **Pages 环境变量在部署时绑定**，改 secret 不会作用于已有部署 | 重新 `wrangler pages deploy`，再用 `/api/session` 复核 |
| 3 | 本地起服务后编译请求跑到了**别人的仓库** | `.dev.vars.example` 里 `GITHUB_REPO_OWNER` 是上游仓库 | 改成自己的（本仓库模板已修正为 `Yurisu`） |
| 4 | 编译请求 400：`压缩包密码不能为空` / `仅支持字母与数字` | 字段名是 **`artifactPassword`** 不是 `password`；且密码 8–64 位、只允许字母数字（`E2e-Test-Pass` 这种带连字符会被拒） | 见下方详解 2 |
| 5 | 新建的 `https://<项目>.pages.dev` 打不开 | **项目建了但还没部署** | 先跑一次 `wrangler pages deploy` |
| 6 | Windows 上跑 `verify-bundle.sh` / `test-download-project.py` 全挂：`FileNotFoundError: [WinError 2]` | 这两个脚本内部调 `bash`，Windows 默认没有 | 用 Git Bash / WSL，或只依赖 CI |
| 7 | `npm install` 后 `package-lock.json` 莫名其妙少了几十行 `libc` 字段 | npm ≥10.4 会写入 `libc`，旧 lockfile 没有；不同 npm 版本互改 | 别误提交：`git restore frontend/package-lock.json`；CI 用 `npm ci` 不会改 |
| 8 | 服务端 token 权限过大（能读**所有私有仓库**、能建 gist） | 用了 `gh auth login` 的 OAuth token | 见下方详解 3 |
| 9 | 细粒度 PAT 刚建完就再也看不到值了 | GitHub 只显示一次；sudo 二次验证后可能直接跳列表页 | 生成后立刻复制；丢了就删掉重建 |
| 10 | 想用脚本创建 CF API token，返回 `9109 Unauthorized to access requested resource` | `wrangler login` 的 OAuth 凭据没有 `API Tokens: Edit` 权限 | 只能在面板里手点创建 |
| 11 | `wrangler` 报 `No compatibility_date was specified ... Falling back to 2025-07-18` | wrangler 3 太旧 | 统一用 `npx wrangler@4`（CI 里也固定 `@4`） |
| 12 | PowerShell 里 `Get-Content "functions/[[path]].ts"` 报"路径不存在" | `[` `]` 被当成通配符 | `Get-Content -LiteralPath "functions/[[path]].ts"` |
| 13 | Actions 黄色警告：`Node.js 20 is deprecated ... actions/checkout@v4, setup-node@v4` | GitHub 强制把 v4 动作跑在 Node 24 | 噪音，不影响；想清掉就升 v5 |
| 14 | deploy workflow 一跑就认证失败 | 仓库没配 `CLOUDFLARE_API_TOKEN` / `CLOUDFLARE_ACCOUNT_ID` | 先做「3.2 仓库 secrets」 |
| 15 | 前端构建警告 `Some chunks are larger than 500 kB` | CodeMirror + Vue 打进单 chunk（约 663KB） | 只是提示；要优化就 `manualChunks` 拆分 |

### 详解 1：fork 的仓库，Actions 是完全不跑的

这是本项目最坑的一个，表现为**代码和配置看起来全对，但工作流根本不存在**：

```text
GET /repos/<owner>/<repo>/actions/workflows   →   {"total_count": 0}
gh api -X PUT .../actions/permissions         →   {"enabled": true, "allowed_actions": "all"}
gh workflow run idf-compile.yml               →   HTTP 404: workflow idf-compile.yml not found on the default branch
```

Actions 页面的原话：

> Workflows aren't being run on this forked repository. Because this repository contained workflow files when it was forked, we have disabled them from running on this fork.

注意 `actions/permissions` 会返回 `enabled: true`，**这不代表 fork 的工作流已启用**，别被它骗了。

修复（二选一）：

```bash
# 1) 命令行
gh api -X PUT repos/<owner>/<repo>/actions/permissions -F enabled=true

# 2) 打开仓库 Actions 页，点 “I understand my workflows, go ahead and enable them”
```

修完后复核：

```bash
gh api repos/<owner>/<repo>/actions/workflows --jq '.workflows[] | .name + " " + .state'
# ESP-IDF Compile active
```

### 详解 2：`/api/compile` 的真实契约

```jsonc
{
  "encodedMain": "base64...",      // 必填（工程包模式下可省）
  "mainFile": "main.c",            // main.c | main.cpp
  "encodedSdkconfig": "base64...", // 可选，≤ 8KB
  "encodedManifest": "base64...",  // 可选，≤ 4KB，只允许 Registry 依赖
  "projectUrl": "https://...",     // 可选，非空时忽略上面所有文件
  "target": "esp32c3",             // 白名单内
  "idfVersion": "v6.0.2",          // 可选
  "artifactPassword": "Abc12345",  // 必填：8-64 位，仅字母数字
  "useUserToken": false            // 可选，强制用个人授权而非服务 token
}
```

密码规则是硬限制（`/^[A-Za-z0-9]+$/`），因为要直接传给 `zip -P` 和 `workflow_dispatch` 输入，带特殊字符会出问题。

### 详解 3：为什么必须用细粒度 PAT

`gh auth login` 换来的 `gho_` token 权限是这样的：

```text
Repositories     Public and private      ← 全部私有库
Workflow         Update workflow files
Gists            Read and write
Organizations    Read-only
```

把它塞进一个公网站点的后端，等于把全账号的写权限挂在外网上。正确做法（2.1）是**单仓库 + Actions 读写**，只够触发编译和取产物。

轮换顺序也很重要：**先换 Pages secret → 重新部署 → 实测编译成功 → 再吊销旧 token**。顺序反了站点会短暂不可用。

---

## 常见问题

| 现象 | 原因与处理 |
| --- | --- |
| `无法拉取 espressif/idf:xxx` | 版本 tag 不存在；到 Docker Hub 的 `espressif/idf` 查看可用 tag |
| `Target 'xxx' is not supported` / set-target 失败 | 所选 IDF 版本不支持该芯片，换更新的版本 |
| `undefined reference to app_main` | C++ 源文件没写 `extern "C"` |
| `Failed to resolve component` | `idf_component.yml` 中的组件名或版本写错，到 components.espressif.com 查询 |
| `工程包根目录必须包含 CMakeLists.txt` | 重新打包，保证工程根在压缩包根目录（或只有一层顶层文件夹） |
| 产物里没有 `merged-0x0.bin` | 看 CI 日志中 `merged image skipped` 的原因；分段 bin 与 `flash_args.txt` 仍可用 |
| 编译一直 `in_progress` 很久 | 首次要拉 ~5GB 镜像；看 run 页面是卡在 `Pull ESP-IDF image` 还是 `Build firmware` |

---

## 安全说明

- 工作流固定 `permissions: contents: read`，`actions/checkout` 不保留凭据，构建容器中不注入任何 secret。
- 在线编辑模式只能提交一个源文件与配置文件，`CMakeLists.txt` 由工作流生成；组件清单只允许 Registry 依赖。**Registry 组件本身仍可携带 CMake 脚本，在 runner 上执行，这是本方案残留的风险。**
- 工程包模式下工程自带的 `CMakeLists.txt` 可以执行任意命令，后端与工作流的检查不是安全沙箱，代码在无 secret 的 runner 上运行。
- `target` 与 `idf_version` 在后端和工作流里都按白名单/正则校验，再以环境变量传给 shell，避免注入。
- 压缩包密码作为 `workflow_dispatch` 输入传递，能读该 run 的人可以看到它；它只用于防止产物被随意抓取。
- 服务端凭据（`GITHUB_SERVICE_TOKEN`）只存在于 Pages 的加密变量里，前端拿不到；请坚持**最小权限**（单仓库 + Actions 读写）。
- 服务 token 模式下，任何访客都能消耗你的 Actions 额度。公开上线前建议加 Cloudflare Turnstile、按用户/IP 限流，并限制仓库并发。

---

## 凭据台账与轮换

| 凭据 | 存在哪 | 权限 | 有效期 | 轮换方式 |
| --- | --- | --- | --- | --- |
| `GITHUB_SERVICE_TOKEN` | Pages secret | 细粒度 PAT：单仓库 Actions 读写 | 90 天 | 新建 PAT → `pages secret put` → **重新部署** → 实测编译 → 删旧 PAT |
| `CLOUDFLARE_API_TOKEN` | 仓库 secret | Cloudflare Pages: 编辑 | 1 年 | 新建 token → `gh secret set` → 手动跑一次 deploy workflow |
| `SESSION_SECRET` | Pages secret | 会话签名 | 建议 1 年 | 直接换新的 → 重新部署（会让现有会话失效） |
| GitHub OAuth App（可选） | Pages secret | `public_repo` / `workflow` | 不过期 | 在 OAuth App 页面重置 client secret |

到期前记得轮换：token 一过期，症状是"按钮能点但立刻报 401"。

---

## License

MIT，见 [LICENSE](LICENSE)。