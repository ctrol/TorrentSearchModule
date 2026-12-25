# TorrentSearchModule — TorrentSearch 站源模块库

本仓库托管 [TorrentSearch](https://github.com/ctrol/TorrentSearch) App 的**站源模块（ZIP）**与**在线模块库索引**。App 本身不内置任何具体站点，站点解析规则全部以独立 ZIP 模块分发。

> 模块只包含 `manifest.json` + `rule.json`（可附 `README.md`），**不执行任何代码**。PoW 求解、Cookie 会话、登录页、常驻 WebView 会话层与磁力解析均由 App 提供通用能力。

## 目录结构

```text
Module/
  index.json                 # 在线模块库清单（版本、SHA-256、minAppVersion）
  <模块id>-<版本>.zip         # 模块包：manifest.json + rule.json（+ README.md）
站源模块规范_v2.md             # 模块编写规则（权威版本；App 仓库 docs/ 下为同步副本）
tools/check_modules.py       # 推送/发布前检查：模拟 App 导入校验 + 真实站点端到端解析
.github/workflows/check.yml  # CI：每次推送自动跑 check_modules.py，失败即拦截
```

## 当前在线模块

| id | 名称 | 版本 | api | 最低 App | 能力与说明 |
|---|---|---|---|---|---|
| `heikediguo` | 黑客帝国 | 1.0.4 | 2 | 1.1.8 | RSW PoW 握手 + 站点登录 + 5 域名镜像故障转移 + 首页推荐（banner 海报统一 384 路径） |
| `cilixiong` | 磁力熊 | 1.1.1 | 1 | 1.3.0 | 搜索 + 详情展开 + 首页推荐（封面/榜单；排行榜海报经 `posterDetail` 详情页抓取） |
| `seedhub` | SeedHub | 1.2.3 | 2 | 1.5.0 | 常驻 WebView 会话层过 Cloudflare + 首页推荐 + `/movies/数字` 精确搜索 + `seed_id` 磁力条目筛选 + 后台渐进磁力解析 |

> 完整清单与 SHA-256 见 [`Module/index.json`](Module/index.json)。

## 用户安装方式

1. **在线模块库（推荐）**：App →「源管理」→「在线模块库」，选择模块安装或更新；清单与 ZIP 支持 `raw.githubusercontent.com` / `cdn.jsdelivr.net` 双镜像自动回落，下载后校验 ZIP 魔数与 SHA-256。
2. **手动导入**：下载 `Module/*.zip`，在「源管理」通过文件选择器导入，可覆盖更新已有模块。
3. 模块更新只需要在本仓库发布新 ZIP 并更新 `index.json`，**用户端无需 App 发版**；在「源管理」检查更新即可。

## 作者提交新模块

1. 阅读 [站源模块规范_v2.md](站源模块规范_v2.md)（字段定义、api=1/2 能力、封面机制、校验约束）。基础字段见 App 仓库 `docs/站源模块规范_v1.md`。
2. 按 `manifest.json` + `rule.json` 结构打包 ZIP，文件名 `<模块id>-<版本>.zip`；按所用能力填写正确的 `minAppVersion`。
3. 放入 `Module/`，更新 `Module/index.json`（版本、描述、`minAppVersion`、`file`、`sha256`），必要时同步更新本 README 表格。
4. 本地运行 `python3 tools/check_modules.py`，全部 PASS 后提交推送（CI 会再验一遍；Cloudflare 挑战页会被识别并跳过内容校验）。

### 规则能力速览

| 模块字段 | 能力 | 最低 App |
|---|---|---|
| `search` / `list` / `detail` | HTML + JSON + Transform 管道、多源并发与去重 | 1.0.0 |
| `auth.type = "pow-rsw"` | 声明式 RSW PoW 握手与会话缓存 | 1.1.4 |
| `login` | WKWebView 登录页与 Cookie（仅 Keychain，隔离存储） | 1.1.4 |
| `manifest.hosts` 多域名 | 连接级故障自动镜像转移 | 1.1.4 |
| `home`（JSON / HTML 栏目） | 首页推荐与海报；`posterDetail` 详情页抓封面 | 1.1.4 / 1.1.7 / 1.3.0 |
| `detail.magnetResolve` | 磁力中转页第三跳解析（base64 / 明文，302 直达 magnet） | 1.4.0（1.4.8 增强） |
| `browserMode` + `posterFallback` | 常驻 WebView 会话层过 Cloudflare；海报 `data-src` → `src` 回退 | 1.4.4（1.4.7/1.4.8 稳定） |
| `list.itemHrefPattern` | 候选节点 `href` 整串正则匹配，过滤导航/分类链接 | 1.4.9 |
| `list.itemContainsSelector` | 候选节点内部必须包含指定 CSS，区分磁力与网盘条目 | 1.5.0 |

**常见适配要点**：

- 分类导航与影片详情同路径时，用 `itemHrefPattern` 精确限定（如 `"^/movies/\\d+/?$"`）。
- 同一列表混有磁力与网盘跳转时，用 `itemContainsSelector` 精确筛选（如 `"a[href*='/link_start/?seed_id=']"`）。
- 图片懒加载常把地址放在 `data-src`，应声明 `poster` + `posterFallback` 双字段。
- Cloudflare 挑战站点启用 `browserMode: true`，并保留 `login.required: true` 供用户在登录页完成验证；请求由 App 串行化执行，避免并发打断。
- 磁力第三跳在 App 1.5.0+ 后台渐进补全，首屏结果不再被中转页阻塞。

## 校验与 CI

`tools/check_modules.py` 会模拟 App 的模块导入校验（manifest 字段、HTTPS + hosts 白名单、api 版本、`minAppVersion`、模板与正则合法性、SHA-256 一致性），并尝试对已启用模块做真实站点端到端解析。`.github/workflows/check.yml` 在每次推送时执行同一检查，失败即阻断。

App 仓库另有 `tools/pre_push_check.py`，覆盖功能检查、Swift 语法与 bug 扫描、版本号不回退，以及**规范文档双仓库同步比对**——修改本仓库 `站源模块规范_v2.md` 后必须同步 App 仓库 `docs/站源模块规范_v2.md`。

## 免责声明

模块仅声明对第三方公开站点的解析规则，不存储、不分发任何内容文件，也不执行任何代码。请遵守所在地区法律法规，仅将工具用于合法目的。
