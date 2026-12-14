# lfbibi

自动检测 [VPN Gate](https://www.vpngate.net/) 的 **SSTP(TCP)** 节点可用性，用 Cloudflare Worker 实测出口 IP、国家和住宅/机房属性，最后把结果发布到 GitHub Pages，供 edgetunnel 之类的项目当作「自定义优选 IP / 订阅」使用。

## 在线地址

| 用途 | 地址 |
| :--- | :--- |
| 订阅清单（填入 edgetunnel「自定义优选 IP」） | https://lfbibi.github.io/lfbibi/nodes.txt |
| 仪表盘 | https://lfbibi.github.io/lfbibi/ |
| 结构化数据 | https://lfbibi.github.io/lfbibi/data.json |

## 运行方式

- **自动更新**：GitHub Actions 每 3 小时跑一轮（cron `17 */3 * * *`，UTC；北京时间约 02:17 / 05:17 / 08:17 / 11:17 / 14:17 / 17:17 / 20:17 / 23:17，错开整点避开 GitHub 定时高峰延迟）。GitHub 定时任务仍可能延迟，偶尔丢一轮属正常，下一轮会自动补上。
- **手动运行**：`Actions → VPN Gate Node Check → Run workflow`，可调最多检测节点数（默认 0 = 全部候选）、并发数（默认 20）、单节点超时（默认 25 秒）。
- **检测 Worker**：通过仓库 Secret `DOMAIN` 配置（只填 Worker 主机名），工作流拼成 `https://<DOMAIN>/check?sstp=vpn:vpn@<节点>` 逐个实测。
- **发布**：检测结果生成 `public/{nodes.txt,data.json,index.html}`，由独立 deploy Job 发布到 GitHub Pages（Source = GitHub Actions）。

## 工作原理

```
GitHub Actions（每 3 小时 / 手动）
        │
        ├─ 多源合并抓取 VPN Gate 节点（官方 API + GitHub 镜像，合并去重）
        ├─ 解析 OpenVPN 配置 → 只保留 proto tcp → 得到 SSTP 候选
        ├─ (host, port) + (ip, port) 双重去重 → 按 Ping/Score 预排序 → 默认全部检测
        ├─ 并发请求 Cloudflare Worker 实测出口（失败自动重试，遇 429 熔断）
        ├─ 优选入口池（443 + 8443 混合域名）先做 Cloudflare 探活，剔除失效入口
        └─ 生成 nodes.txt / data.json / index.html → GitHub Pages
```

要点：

- 只用 VPN Gate 的 TCP 节点（其 TCP 端口即 SSTP 端口），并发检测。
- 多源合并扩大候选池：官方 API 单次只采样约 100 个，合并镜像后候选可达 300+；单源失效自动跳过。
- Worker 返回真实出口 IP、ASN、住宅/机房标记和延迟，结果按国家/地区归类，清单只收住宅出口。
- 每个可用节点分配 3 条不同优选入口（443 / 8443 交替，后缀 `-线1` / `-线2` / `-线3`）互为备份。
- 源站全部失败或检测整体失败时**拒绝发布**，不会用空结果覆盖上一份订阅。

## 产物格式

### `nodes.txt`

每行一个 edgetunnel 可识别的条目：

```
入口域名:端口#TG灵风-国家-住宅-01-线1$sstp://vpn:vpn@节点域名:端口
```

- 备注中的 `#`、`$` 会被剔除，避免破坏行格式。
- 清单只收住宅出口（机房/未知只出现在 data.json 里），每国住宅默认最多 50 个、每节点 3 条线，节点名统一带 `TG灵风-` 前缀。

### `data.json`（schema_version = 1）

包含生成时间、统计（原始节点、候选、已检测、可用、失败、国家数、住宅/机房分布）和按国家分组的节点明细（host、port、出口 IP、城市、ASN、延迟、住宅标记等）。

### `index.html`

静态仪表盘，展示本轮统计和全部可用节点列表。

## 配置项

全部通过环境变量传入，工作流里已处理好常用项；本地运行时直接设置即可。

| 变量 | 默认值 | 说明 |
| :--- | :--- | :--- |
| `CHECK_WORKER` | 无（必需） | 检测地址前缀，必须以 `sstp=vpn:vpn@` 结尾。工作流由 Secret `DOMAIN` 拼出 |
| `DOMAIN` | 无 | 仅工作流使用；Secret 形式，值为 Worker 的 host |
| `CHECK_CONCURRENCY` | `24` | 并发检测数，建议 16–32 |
| `CHECK_TIMEOUT` | `30` | 单节点检测超时（秒） |
| `CHECK_RETRIES` | `1` | 单节点检测失败后的重试次数，`0` 表示不重试 |
| `CHECK_DEADLINE` | `1200` | 整轮检测总截止时间（秒），超时未完成的节点按失败处理 |
| `MAX_CHECK_NODES` | `0` | 最多检测多少个节点，`0` 表示全部；按 Ping 从低到高取（工作流默认 0 = 全部） |
| `MIN_SUCCESS_RATIO` | `0` | 成功率低于该比例时拒绝发布（0–1），`0` 表示不启用 |
| `MAX_RESIDENTIAL_PER_COUNTRY` | `50` | 每国写入 nodes.txt 的住宅节点上限 |
| `MAX_DATACENTER_PER_COUNTRY` | `30` | 每国写入 nodes.txt 的机房/未知节点上限 |
| `EDGE_PER_NODE` | `2` | 住宅和低延迟节点分配的优选入口备份数（工作流设为 3） |
| `FAST_LATENCY_MS` | `1500` | 低延迟判定阈值（毫秒），低于等于该值也分配多入口备份 |
| `PROBE_EDGES` | `1` | 是否对优选入口做 Cloudflare `/cdn-cgi/trace` 探活过滤（`0` 关闭） |
| `EDGE_PROBE_TIMEOUT` | `3.5` | 单个优选入口探活超时（秒） |
| `EDGE_HOSTS` / `HOSTS_ENTRY` | 内置 443+8443 池 | 自定义优选域名池，逗号分隔，可带端口 |
| `OPTIMAL_API` | 空 | 可选优选 API；每行一个 `IP:端口` 或 IPv6，支持逗号分隔多个 |
| `PUBLIC_DIR` | `./public` | 产物目录 |
| `VPNGATE_API` / `VPNGATE_MIRROR` | 官方 API / 内置镜像 | 主数据源与镜像源，一般不用改 |
| `VPNGATE_EXTRA_MIRRORS` | 内置活跃镜像列表 | 额外合并拉取的镜像 URL，逗号分隔，置空可关闭 |
| `MERGE_MIRROR` | `1` | 是否把镜像源与官方 API 合并去重（`0` 表示仅失败时回退镜像） |
| `NODES_URL` | 自动推导 | 仅用于日志展示；默认按 `GITHUB_REPOSITORY` 推导 |

## 本地运行

```bash
python -m venv .venv && . .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt

# 只检测前 5 个节点，结果写到 ./public
CHECK_WORKER="https://abc.workers.dev/check?sstp=vpn:vpn@" MAX_CHECK_NODES=5 python vpngate.py
```

未设置 `CHECK_WORKER` 时会直接报错并提示如何配置，不会跑出一份坏数据。

## 测试

```bash
pip install -r requirements-dev.txt
pytest        # 含离线端到端测试：本地假数据源 + 假 Worker
ruff check .
```

CI 工作流（`.github/workflows/ci.yml`）在每次 push / PR 时自动跑 lint 和测试。

## 自己部署一份

1. Fork 本仓库。
2. `Settings → Secrets and variables → Actions` 新增 Secret：Name 填 `DOMAIN`，值填你的检测 Worker 主机名（只填 host，如 `abc.workers.dev`，不要 `https://` 和 `/check`）。
3. `Settings → Pages` 把 **Source** 选成 **GitHub Actions**。
4. `Actions → VPN Gate Node Check → Run workflow` 跑一次，订阅地址就是 `https://<你的用户名>.github.io/<仓库名>/nodes.txt`。
5. 需要改更新频率时，编辑 `.github/workflows/check.yml` 里的 cron（UTC 时间）。

> 注意：用网页上传文件到 GitHub 时，`.github/` 这类隐藏文件夹容易被漏掉，导致 Actions 里没有工作流。上传后请确认 `.github/workflows/check.yml` 和 `ci.yml` 都在仓库里。

## 常见问题

**Q：运行失败，提示「未配置检测地址」**
A：没加 Secret `DOMAIN`，或名字写错（区分大小写）。

**Q：自动启用 Pages 失败（403）**
A：去 `Settings → Pages` 手动把 Source 选为 **GitHub Actions**，再重新运行工作流。

**Q：所有节点都检测失败**
A：先确认 Worker 能手动访问：浏览器打开 `https://<DOMAIN>/check?sstp=vpn:vpn@www.iplocate.io:443`，能返回 JSON 才说明 Worker 正常。

**Q：Worker 全部请求异常 / 节点全红**
A：流水线会**拒绝发布**并保留上一份结果，这是预期行为，避免订阅被清空。

**Q：成功数很少**
A：VPN Gate 免费节点本身不稳定，且 Cloudflare 免费套餐 CPU 配额可能不足以完成 SSTP 握手。可先用 `MAX_CHECK_NODES=10` 抽样确认。

**Q：住宅/机房标记准不准**
A：依据 Worker 返回的出口 ASN 与 `is_datacenter` 标记（来自第三方 IP 库），仅供参考。

## 已知限制

- VPN Gate 官方单接口通常只返回约 100 个节点的采样；合并镜像后候选池可扩大到 200–300+，但仍受志愿者节点上下线波动影响。
- VPN Gate 没有 HTTPS 接口，只能走 `http://`，部分网络环境可能访问不了。
- 「`proto tcp` 即 SSTP」是基于 VPN Gate 行为推断的近似：官方 API 没有 SSTP 字段，TCP 端口即 SSTP 监听端口。
- 检测依赖第三方 Worker 与 IP 库，结果不代表节点长期稳定。
- 仓库连续 60 天没有提交，GitHub 会自动停用定时任务，手动跑一次即可恢复。

## 免责声明

本项目仅用于学习网络协议与自动化流水线，请遵守当地法律法规与 VPN Gate 的使用条款，不要用于任何违法用途。节点由第三方无偿提供，可用性与安全性不做任何保证。
