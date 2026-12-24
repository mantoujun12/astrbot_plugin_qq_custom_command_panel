> [!WARNING]
> **本仓库已停止维护并归档（Archived）。**
>
> 本插件此前已合并进 [astrbot_plugin_qqbot_tools](https://github.com/mantoujun12/astrbot_plugin_qqbot_tools)，现一并归档。QQ 开放平台现已支持在官方管理后台网页端直接编辑机器人的指令面板与自定义菜单，无需再通过 AstrBot 插件写入。请前往 [QQ 开放平台](https://q.qq.com/) 登录你的机器人，在后台功能配置中直接管理。
>
> 给仍在使用本插件的用户：
>
> 1. **请先在 AstrBot 中停用并卸载本插件**，再去 QQ 后台网页修改。否则插件自动同步会用本地保存的旧配置覆盖你在网页端的修改。
> 2. 已同步到 QQ 的内容保存在 QQ 服务器上，卸载插件不会将其清除；如需调整或清空，请直接在 QQ 开放平台后台操作。
> 3. 卸载后如不再需要保留配置，请清理 AstrBot 中本插件的配置数据与 `data/plugin_data/` 下对应的数据目录（其中可能保存了 AppID 与 ClientSecret）。

<div align="center">

<img src="https://socialify.git.ci/mantoujun12/astrbot_plugin_qq_custom_command_panel/image?description=1&language=1&name=1&pattern=Circuit+Board&theme=Auto" alt="astrbot_plugin_qq_custom_command_panel" width="640" height="320" />

<!-- Badge 1 -->

[![CI Dashboard](https://img.shields.io/github/actions/workflow/status/mantoujun12/astrbot_plugin_qq_custom_command_panel/ci-dashboard.yml?style=flat-square&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIxZW0iIGhlaWdodD0iMWVtIiB2aWV3Qm94PSIwIDAgMTYgMTYiPgoJPHBhdGggZD0iTTAgMGgxNnYxNkgweiIgZmlsbD0ibm9uZSIgLz4KCTxwYXRoIGZpbGw9IiNmZmYiIGQ9Ik04IDFDNC4xNCAxIDEgNC4xNCAxIDhzMy4xNCA3IDcgN3M3LTMuMTQgNy03cy0zLjE0LTctNy03bTAgMTNjLTMuMzA5IDAtNi0yLjY5MS02LTZzMi42OTEtNiA2LTZzNiAyLjY5MSA2IDZzLTIuNjkxIDYtNiA2bTIuNzEyLTZhLjQzLjQzIDAgMCAxLS4yMTQuMzcxbC0zLjUzNCAyLjA0MkEuNjQzLjY0MyAwIDAgMSA2IDkuODU3VjYuMTQ0YzAtLjQ5NS41MzYtLjgwNC45NjQtLjU1NmwzLjUzNCAyLjA0MmEuNDMuNDMgMCAwIDEgLjIxNC4zNyIgLz4KPC9zdmc%2BCg%3D%3D&label=Dashboard)](https://github.com/mantoujun12/astrbot_plugin_qq_custom_command_panel/actions/workflows/ci-dashboard.yml)
[![GitHub last commit](https://img.shields.io/github/last-commit/mantoujun12/astrbot_plugin_qq_custom_command_panel?style=flat-square&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIxZW0iIGhlaWdodD0iMWVtIiB2aWV3Qm94PSIwIDAgMjQgMjQiPgoJPHBhdGggZD0iTTAgMGgyNHYyNEgweiIgZmlsbD0ibm9uZSIgLz4KCTxwYXRoIGZpbGw9Im5vbmUiIHN0cm9rZT0iI2ZmZiIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIiBzdHJva2UtbGluZWpvaW49InJvdW5kIiBzdHJva2Utd2lkdGg9IjIiIGQ9Ik00LjI2NiAxNi4wNmE4LjkyIDguOTIgMCAwIDAgMy45MTUgMy45NzhhOC43IDguNyAwIDAgMCA1LjQ3MS44MzJhOC44IDguOCAwIDAgMCA0Ljg4Ny0yLjY0YTkuMDcgOS4wNyAwIDAgMCAyLjM4OC01LjA3OWE5LjE0IDkuMTQgMCAwIDAtMS4wNDQtNS41M2E4LjkgOC45IDAgMCAwLTQuMDY5LTMuODE1YTguNyA4LjcgMCAwIDAtNS41LS42MDhjLTEuODUuNDAxLTMuMzY2IDEuMzEzLTQuNjIgMi43NTVjLS4xNTEuMTYtLjczNS44MDYtMS4yMiAxLjc4MU03LjUgOGwtMy42MDkuNzJMMyA1bTkgNHY0bDMgMiIgLz4KPC9zdmc%2BCg%3D%3D&label=Last%20commit&color=blue)](https://github.com/mantoujun12/astrbot_plugin_qq_custom_command_panel/commits/master/)
[![GitHub Release](https://img.shields.io/github/v/release/mantoujun12/astrbot_plugin_qq_custom_command_panel?display_name=tag&style=flat-square&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIxZW0iIGhlaWdodD0iMWVtIiB2aWV3Qm94PSIwIDAgMjQgMjQiPgoJPHBhdGggZD0iTTAgMGgyNHYyNEgweiIgZmlsbD0ibm9uZSIgLz4KCTxnIGZpbGw9Im5vbmUiIHN0cm9rZT0iI2ZmZiIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIiBzdHJva2Utd2lkdGg9IjIiPgoJCTxwYXRoIHN0cm9rZS1saW5lam9pbj0icm91bmQiIGQ9Ik0xNS4yNDQgMjEuMzY2YTIuMTY0IDIuMTY0IDAgMCAxLTMuMDYxIDBsLTguNTQ5LTguNTQ5QTIuMTYgMi4xNiAwIDAgMSAzIDExLjI4N1Y1LjE2NEMzIDMuOTcgMy45NyAzIDUuMTY0IDNoNi4xMjNjLjU3MyAwIDEuMTI0LjIyOCAxLjUzLjYzNGw4LjU0OSA4LjU0OWEyLjE2NCAyLjE2NCAwIDAgMSAwIDMuMDYxeiIgLz4KCQk8cGF0aCBkPSJNNi41IDYuNUw3IDciIC8%2BCgk8L2c%2BCjwvc3ZnPgo%3D&label=Release&color=blue)](https://github.com/mantoujun12/astrbot_plugin_qq_custom_command_panel/releases/latest)

<!-- Badge 1 -->

<!-- Badge 2 -->

[![AstrBot](https://img.shields.io/badge/AstrBot_Plugin_Site-white?style=for-the-badge&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSI1MTIiIGhlaWdodD0iNTEyIiB2aWV3Qm94PSIwIDAgNTEyIDUxMiIgcHJlc2VydmVBc3BlY3RSYXRpbz0ieE1pZFlNaWQgbWVldCI%2BDQogIDxnIHRyYW5zZm9ybT0idHJhbnNsYXRlKDAuOCAwLjkpIj4NCiAgICA8ZyB0cmFuc2Zvcm09InRyYW5zbGF0ZSgwIDMyKSI%2BDQogICAgICA8cGF0aA0KICAgICAgICBkPSJtMjQ2LjMgMzI4LjEtMTcuOCA0MS4yYy02LjQgMTQuOC0yNi45IDE0LjgtMzMuMyAwbC0xNy44LTQxLjJjLTE0LjktMzQuMi00MS44LTYxLjQtNzUuMy03Ni4zbC00OC44LTIxLjZjLTE0LjctNi41LTE0LjctMjcuOSAwLTM0LjRsNDcuMi0yMWMzNC40LTE1LjMgNjEuNy00My41IDc2LjQtNzguOGwxOC00My43YzYuMy0xNS4yIDI3LjMtMTUuMiAzMy42IDBsMTggNDMuN2MxNC43IDM1LjMgNDIgNjMuNiA3Ni40IDc4LjhsNDcuMiAyMWMxNC43IDYuNSAxNC43IDI3LjkgMCAzNC40bC00OC44IDIxLjZjLTMzLjUgMTQuOC02MC40IDQyLjEtNzUuMyA3Ni4yeiINCiAgICAgICAgZmlsbD0iIzJmODZiZCINCiAgICAgICAgdHJhbnNmb3JtPSJ0cmFuc2xhdGUoMCAzNSkiIC8%2BDQogICAgICA8cGF0aA0KICAgICAgICBkPSJtNDAyLjIgNDQ5LjMtNS4zIDEyLjJjLTMuNSA3LjktMTQuNCA3LjktMTcuOSAwbC01LjMtMTIuMmMtOC40LTE5LjMtMjMuNi0zNC42LTQyLjQtNDNsLTE1LjQtNi45Yy03LjktMy41LTcuOS0xNC45IDAtMTguNGwxNC41LTYuNWMxOS40LTguNiAzNC44LTI0LjUgNDMuMS00NC41bDUuNC0xMy4xYzMuNC04LjEgMTQuNi04LjEgMTggMGw1LjQgMTMuMWM4LjMgMTkuOSAyMy43IDM1LjggNDMuMSA0NC41bDE0LjUgNi41YzcuOSAzLjUgNy45IDE0LjkgMCAxOC40bC0xNS40IDYuOWMtMTkgOC4zLTM0LjEgMjMuNy00Mi41IDQzeiINCiAgICAgICAgZmlsbD0iIzJmODZiZCINCiAgICAgICAgdHJhbnNmb3JtPSJtYXRyaXgoMC45NSAwIDAgMC45NSAyMiAtMjc4KSIgLz4NCiAgICA8L2c%2BDQogIDwvZz4NCjwvc3ZnPg%3D%3D)](https://cloud.astrbot.app/plugin/mantoujun12/astrbot_plugin_qq_custom_command_panel)
[![GitHub Issues](https://img.shields.io/github/issues/mantoujun12/astrbot_plugin_qq_custom_command_panel?style=for-the-badge&label=Issues&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIxZW0iIGhlaWdodD0iMWVtIiB2aWV3Qm94PSIwIDAgMTYgMTYiPgoJPHBhdGggZD0iTTAgMGgxNnYxNkgweiIgZmlsbD0ibm9uZSIgLz4KCTxwYXRoIGZpbGw9IiNmZmYiIGQ9Ik04IDkuNWExLjUgMS41IDAgMSAwIDAtM2ExLjUgMS41IDAgMCAwIDAgMyIgLz4KCTxwYXRoIGZpbGw9IiNmZmYiIGQ9Ik04IDBhOCA4IDAgMSAxIDAgMTZBOCA4IDAgMCAxIDggME0xLjUgOGE2LjUgNi41IDAgMSAwIDEzIDBhNi41IDYuNSAwIDAgMC0xMyAwIiAvPgo8L3N2Zz4K)](https://github.com/mantoujun12/astrbot_plugin_qq_custom_command_panel/issues)
[![GitHub Pull Requests](https://img.shields.io/github/issues-pr/mantoujun12/astrbot_plugin_qq_custom_command_panel?style=for-the-badge&label=PRs&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIxZW0iIGhlaWdodD0iMWVtIiB2aWV3Qm94PSIwIDAgMzIgMzIiPgoJPHBhdGggZD0iTTAgMGgzMnYzMkgweiIgZmlsbD0ibm9uZSIgLz4KCTxwYXRoIGZpbGw9IiNmZmYiIGQ9Ik0yNSAyMi4xNDJWOWMwLTIuMjA2LTEuNzk0LTQtNC00aC00LjE3MmwyLjU4Ni0yLjU4NkwxOCAxbC01IDVsNSA1bDEuNDE0LTEuNDE0TDE2LjgyOCA3SDIxYzEuMTAzIDAgMiAuODk4IDIgMnYxMy4xNDJjLTEuNzIuNDQ3LTMgMi0zIDMuODU4YzAgMi4yMDYgMS43OTQgNCA0IDRzNC0xLjc5NCA0LTRjMC0xLjg1OC0xLjI4LTMuNDEtMy0zLjg1OE0yNCAyOGMtMS4xMDMgMC0yLS44OTctMi0ycy44OTctMiAyLTJzMiAuODk4IDIgMnMtLjg5NyAyLTIgMk00IDZjMCAxLjg1OCAxLjI4IDMuNDEgMyAzLjg1OHYxMi4yODRjLTEuNzIuNDQ3LTMgMi0zIDMuODU4YzAgMi4yMDYgMS43OTQgNCA0IDRzNC0xLjc5NCA0LTRjMC0xLjg1OS0xLjI4LTMuNDEtMy0zLjg1OFY5Ljg1OGMxLjcyLS40NDcgMy0yIDMtMy44NThjMC0yLjIwNi0xLjc5NC00LTQtNFM0IDMuNzk0IDQgNm02IDIwYzAgMS4xMDMtLjg5NyAyLTIgMnMtMi0uODk3LTItMnMuODk3LTIgMi0yczIgLjg5OCAyIDJtMC0yMGMwIDEuMTAzLS44OTcgMi0yIDJzLTItLjg5Ny0yLTJzLjg5Ny0yIDItMnMyIC44OTcgMiAyIiAvPgo8L3N2Zz4K)](https://github.com/mantoujun12/astrbot_plugin_qq_custom_command_panel/pulls)

<!-- Badge 2 -->

QQ 官方机器人指令面板内容自定义插件

在 **AstrBot WebUI** 中按机器人、场景配置要展示的指令条目，插件会把它们写入 QQ 官方机器人的指令面板，

用户在 QQ 输入 `/` 即可看到面板内容。新版配置按机器人独立维护 AppID / ClientSecret / platform 与各场景指令，旧的全局配置作为兼容性配置继续可用。

</div>

## 核心特性

- 新版配置（推荐）：按「机器人 → 场景 → 指令条目」组织，每台机器人独立维护 AppID / ClientSecret / platform，每个场景可以配置不同的指令条目
- 兼容性配置：保留旧的 `qq_platforms` / `scenes` / `selected_commands` 全局配置，已有用户无需迁移即可继续使用
- 新旧配置按 AppID 逐机器人覆盖：新版接管某个 AppID 后，该机器人不再使用兼容性配置；未被接管的旧机器人继续使用全局 `scenes` + `selected_commands`
- 支持 c2c（单聊）、group（群聊）、channel（文字子频道）、dm（频道私信）四种场景
- 配套可视化视图提供「状态概览」「机器人」「兼容性」入口（底部另有占位中的「设置」页），支持机器人配置、从兼容配置导入、一键同步面板，并用 SSE 实时展示同步进度
- 平台凭证只能填在插件自己的配置中：AstrBot 不向插件暴露平台适配器的机器人信息，插件无法从 AstrBot 平台配置里读取 appid / clientSecret
- 配置变更后重启 AstrBot 即会自动同步，无需任何指令操作

## 安装

插件面向 QQ 官方机器人（`qq_official` / `qq_official_webhook`），需要自行准备好机器人的 AppID 与 ClientSecret。

1. **插件市场（推荐）**：在 AstrBot WebUI 的插件市场搜索 `astrbot_plugin_qq_custom_command_panel`，或直接打开[插件主页](https://cloud.astrbot.app/plugin/mantoujun12/astrbot_plugin_qq_custom_command_panel)安装。
2. **手动安装**：从 [Releases](https://github.com/mantoujun12/astrbot_plugin_qq_custom_command_panel/releases/latest) 下载 zip，解压到 AstrBot 的 `data/plugins/` 下（解压后应得到一个包含 `main.py` 与 `metadata.yaml` 的插件目录），再重启 AstrBot 或在插件页重载插件；依赖会由插件管理器按 `requirements.txt` 安装。
3. 安装完成后打开本插件的可视化视图，按下面的「配置说明」维护机器人，或继续使用已有的兼容性配置。

## 配置说明

插件提供两套配置方式，建议优先使用新版配置。

### 新版配置（推荐）

在 AstrBot WebUI 的插件视图侧边栏打开「机器人」，可以创建并维护机器人：

1. **机器人**：填写名称、AppID、ClientSecret 与平台类型，每台机器人独立保存凭证
2. **场景**：按 c2c（单聊）、group（群聊）、channel（文字子频道）、dm（频道私信）分别启停
3. **指令条目**：每个已启用场景单独维护 `{name, desc}` 条目；name 最长 14 字符，desc 最长 30 字符，单场景最多 20 条

配置保存在插件数据目录的 `plugin_data/astrbot_plugin_qq_custom_command_panel/robot_config.json`，结构如下（`id` 缺失时保存会自动补一个，`platform` 取值 `qq_official` 或 `qq_official_webhook`）：

```json
{
  "version": 1,
  "robots": [
    {
      "id": "8f2c1e6a-…",
      "name": "主机器人",
      "appid": "102xxxxxx",
      "secret": "……",
      "platform": "qq_official",
      "scenes": {
        "c2c": { "enabled": true, "items": [{ "name": "帮助", "desc": "查看使用说明" }] },
        "group": { "enabled": true, "items": [{ "name": "签到", "desc": "每日签到" }] },
        "channel": { "enabled": false, "items": [] },
        "dm": { "enabled": false, "items": [] }
      }
    }
  ]
}
```

`version` 是配置修订号：保存和导入都会带上版本做乐观并发检查，页面保存成功后服务端会把版本号加一，提交的版本落后时后端返回 HTTP 409，重新加载页面即可；`robot_config.json` 损坏、编码非法或结构异常时，插件会报错并中止相关操作，不会静默回退到兼容性配置。

已有兼容性配置可以在「机器人」页点「从兼容配置导入」，按 AppID 导入机器人草稿，再检查并保存。导入只复制配置，不会立即改动 QQ 线上面板；需要同步时再点「保存并同步」或在状态页触发同步。

### 兼容性配置

旧版全局配置保留在侧边栏的「兼容性」页，也可以在 AstrBot WebUI 的插件配置页维护：

1. **qq_platforms**：添加 QQ 机器人，填入 appid / clientSecret（兼容性配置的凭证必须手动填写）
2. **scenes**：选择生效场景，默认 `c2c + group`（单聊 + 群聊）
3. **selected_commands**：添加要在 QQ 面板展示的全局指令条目，每条 `{name, desc}`，name 最长 14 字符，desc 最长 30 字符，最多 20 条

兼容性配置仍写回 AstrBotConfig。它与新版配置按 AppID 合并：`robot_config.json` 中定义了某个 AppID，就由新版接管该机器人；没有出现在新版配置里的旧机器人继续使用兼容性配置的全局 `scenes` + `selected_commands`。

> 插件启动时会自动同步一次面板；修改配置后重启插件即可生效。
> 新版配置支持在页面上点「保存并同步」，兼容性配置也保留「保存并同步」入口，无需回到插件配置页。

## 已知限制

QQ 官方机器人指令面板的 API 限制：

- 每个面板最多 20 个元素
- 元素 name 最长 14 字符，desc 最长 30 字符
- 每机器人最多 20 个面板
- `channel` / `dm` 场景仅支持 `target_type=all`

目前项目限制：

- 同一个 AppID 只会生效一套配置：新版配置存在该 AppID 时，兼容性配置中的同名机器人会被忽略
- 某个场景未启用时，同步会清理该场景下本插件创建的面板；任一场景的 `GET /v2/panels` 请求失败时，该机器人整次同步中止
- ClientSecret 只以明文落盘，后端响应、日志与前端只展示掩码或是否已设置

## 开发

插件通过 AstrBot 加载，功能验证需要在运行的 AstrBot 实例下进行。

### 后端（Python 3.10+）

```bash
pip install -r requirements.txt -r requirements-dev.txt
ruff check . --fix
ruff format --check .
pre-commit run --all-files   # 可选，与 CI 同一套 hooks
```

### 插件视图（web/dashboard）

需要 Node `^22.12.0 || >=24` 与 pnpm 9+（CI 使用 Node 24 + pnpm 12，见 [package.json](web/dashboard/package.json) 的 `engines`）。视图源码在 `web/dashboard/`，构建产物提交在 `pages/dashboard/`：

```bash
cd web/dashboard
pnpm install
pnpm dev            # 本地 dev server，没有 bridge，走 mock 并显式标注
pnpm build          # vue-tsc 类型检查 + Vite 打包，直接写 pages/dashboard/
```

`pnpm build` 会先执行 `vue-tsc` 类型检查，并直接生成 `pages/dashboard/` 产物；视图本地开发没有 AstrBot bridge 时会显示 mock 数据，保存与同步入口不会伪装成成功。

### 打包与发布

```bash
python scripts/bump_version.py minor   # 同步 metadata.yaml / core/paths.py / web/dashboard/package.json 三处版本号
python scripts/package_plugin.py       # 生成 dist/<插件名>-<版本>.zip
```

`metadata.yaml` 是唯一版本源，三处版本号必须一致，否则自动发布工作流会拒绝发布。推送到 `master` 且 `metadata.yaml` 有改动时，[release.yml](.github/workflows/release.yml) 会校验版本、用 `scripts/package_plugin.py` 打包、打 tag 并创建 Release；发布是幂等的，失败可在 Actions 里手动重跑。

### 持续集成

- [ci-dashboard](.github/workflows/ci-dashboard.yml)：Node 24 + pnpm 12 上跑 `pnpm build`

### 目录结构

```text
main.py            插件入口（@register / initialize / terminate）
core/              业务逻辑：config、robot_config、qq_client、panel_syncer、sync_runner、log_stream、web_api、state、paths、i18n
_conf_schema.json  WebUI 插件配置 schema（兼容性配置）
metadata.yaml      插件元数据（版本号唯一来源）
.astrbot-plugin/   WebUI 侧 i18n（metadata / config / pages）
web/dashboard/     视图源码（Vue 3 + TypeScript + Vite）
pages/dashboard/   视图构建产物（提交进仓库的生成文件）
scripts/           bump_version.py、package_plugin.py
```

## 下一步计划

- [x] i18n - 国际化支持（简体中文 / English / Русский / 日本語）
- [x] QQ API 覆盖 - 更新、批量、子频道、富文本
- [x] Dashboard - 可视化配置，一键同步 AstrBot 指令列表并按需选择
- [x] 完善调用入口 - 可视化 + 异步进度反馈
- [x] Dashboard 改造 - 平台凭证只读插件配置（AstrBot 插件读不到适配器机器人信息），设置页可直接改 `_conf_schema` 配置并写回，修复面板标题回退成 `dashboard` 的 i18n 根键问题
- [x] 新版机器人配置 - 按机器人 + 场景维护指令条目，支持从兼容配置导入、逐 AppID 覆盖与版本并发保护
- [ ] 完善配置 - 连接测试等

## 参考链接

- [QQ 机器人开放平台 - 开发文档 v2](https://bot.qq.com/wiki/develop/api-v2/) - 指令面板 / 消息收发 / API 鉴权等官方接口规范
- [AstrBot 插件开发指南](https://docs.astrbot.app/dev/star/plugin-new.html) - Star / filter / schema / 插件 Pages 等开发参考
- [AstrBot Plugin Pages](https://docs.astrbot.app/dev/star/guides/plugin-pages.html) - 自建 WebUI 的 bridge / Web API 规范（对应下一步计划中的 Web UI）

## 许可证

本项目使用 AGPLv3 协议开源，详见 [LICENSE](LICENSE) 文件。
