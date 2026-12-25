# TorrentSearchModule — TorrentSearch 站源模块库

本仓库托管 [TorrentSearch](https://github.com/ctrol/TorrentSearch) App 的站源模块（ZIP）与在线模块库索引。App 内「源管理 → 在线模块库」会从本仓库拉取清单并下载安装，双镜像（raw.githubusercontent.com / jsDelivr）自动回落。

## 目录结构

```
Module/
  index.json                 # 在线模块库清单（版本、SHA-256、minAppVersion）
  <模块id>-<版本>.zip         # 模块包：manifest.json + rule.json（+ README.md）
站源模块规范_v2.md            # 模块编写规则（字段、api=1/2 能力、校验约束）
tools/check_modules.py       # 推送/发布前检查：模拟 App 导入校验 + 真实站点端到端解析
.github/workflows/check.yml  # CI：每次推送自动跑 check_modules.py，失败即拦截
```

## 安装模块（用户）

1. App →「源管理」→「在线模块库」→ 选择模块安装/更新；
2. 或手动下载 `Module/*.zip`，在「源管理」通过文件导入。

## 提交新模块（作者）

1. 阅读 [站源模块规范_v2.md](./站源模块规范_v2.md)（字段定义、api=1/2 能力、封面机制、校验约束）；
2. 按 `manifest.json` + `rule.json` 结构打包 ZIP（文件名 `<模块id>-<版本>.zip`）；
3. 放入 `Module/` 并更新 `index.json`（版本、描述、`minAppVersion`、`sha256`）；
4. 本地跑 `python3 tools/check_modules.py`，全 PASS 后提交推送（CI 会再验一遍）。

## 当前模块

| id | 名称 | 版本 | api | 说明 |
|---|---|---|---|---|
| heikediguo | 黑客帝国 | 1.0.4 | 2 | PoW 握手 + 站点登录 + 5 域名镜像 + 首页推荐（海报 384 路径） |
| cilixiong | 磁力熊 | 1.1.1 | 1 | 搜索 + 首页推荐（封面/榜单，排行榜海报经详情页抓取，需 App 1.3.0+） |
| seedhub | SeedHub | 1.2.2 | 2 | 常驻 WebView 会话层过 Cloudflare + 首页推荐 + 搜索（/movies/数字 精确匹配，过滤分类导航）+ 详情磁力解析，需 App 1.4.9+ |

## 版本对照提示

- `magnetResolve`（磁力中转页第三跳）需要 **App 1.4.0+**
- `posterDetail`（详情页抓海报）需要 **App 1.3.0+**
- `home` HTML 栏目需要 **App 1.1.7+**
- PoW 握手 / 登录会话需要 **App api=2（1.1.4+）**

## 免责声明

模块仅声明对第三方公开站点的解析规则，不分发任何内容文件。请遵守所在地区法律法规，仅将工具用于合法目的。
