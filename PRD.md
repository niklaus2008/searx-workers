# SearX Workers - 需求文档

## 项目概述

基于 Cloudflare Workers + 自建 SearXNG 的隐私搜索引擎方案。

- **前端**：Cloudflare Workers（边缘部署，全球加速）
- **后端**：自建 SearXNG Docker 实例（通过 Cloudflare Tunnel 暴露）
- **缓存**：Cloudflare KV（减少重复查询对 SearXNG 的压力）

## 架构

```
用户浏览器
    ↓ HTTPS
Cloudflare Workers（边缘节点）
    ↓ 检查 KV 缓存
    ↓ 未命中 → 请求 SearXNG API
SearXNG Docker（Mac/VPS + Cloudflare Tunnel）
    ↓ 聚合查询
Google / Bing / DuckDuckGo / Wikipedia ...
```

## 功能需求

### P0 - 核心功能

#### 1. 搜索页面（Workers 前端）
- 简洁搜索首页（搜索框 + Logo）
- 搜索结果页（标题、摘要、URL、来源标识）
- 支持分页
- 响应式设计（桌面 + 移动端）
- 深色/浅色主题切换

#### 2. 搜索代理（Workers 后端逻辑）
- 接收用户搜索请求
- 先查 KV 缓存，命中直接返回
- 未命中则转发到 SearXNG API（JSON 格式）
- 将结果写入 KV 缓存（TTL 可配置，默认 1 小时）
- 错误处理：SearXNG 不可用时返回友好提示

#### 3. SearXNG 后端
- Docker Compose 部署 SearXNG
- 通过 Cloudflare Tunnel 暴露（仅 Workers 可访问）
- 配置搜索引擎源：Google、Bing、DuckDuckGo、Wikipedia
- 关闭公开访问（仅 API 模式）
- 输出格式：JSON

### P1 - 增强功能

#### 4. 搜索分类
- 支持搜索类型切换：网页、图片、新闻、视频
- 对应 SearXNG 的 categories 参数

#### 5. 安全防护
- Workers 端限流：单 IP 每分钟最多 30 次请求
- SearXNG API 访问鉴权：Bearer Token 验证
- 不记录用户搜索内容（隐私优先）

#### 6. 搜索建议
- 调用 SearXNG 的 autocomplete API
- 搜索框实时联想

### P2 - 可选功能

#### 7. 多实例容灾
- 配置多个 SearXNG 后端地址
- 主实例失败自动切换备用
- 健康检查（定期 ping）

#### 8. 统计面板
- 搜索次数统计（按天）
- 缓存命中率
- 平均响应时间
- 用 Workers Analytics 或简单 KV 计数实现

## 技术方案

### Workers 端

| 项目 | 选型 |
|------|------|
| 运行时 | Cloudflare Workers |
| 框架 | Hono（轻量，Workers 原生支持） |
| 缓存 | Cloudflare KV |
| 前端 | 内联 HTML/CSS/JS（无构建依赖） |
| 部署 | Wrangler CLI |

### SearXNG 端

| 项目 | 选型 |
|------|------|
| 部署方式 | Docker Compose |
| 暴露方式 | Cloudflare Tunnel（cloudflared） |
| 运行环境 | Mac 本地 或 VPS |

### 关键配置

```yaml
# SearXNG settings.yml 关键配置
search:
  formats:
    - json      # 必须开启 JSON 输出
  autocomplete: "google"

server:
  secret_key: "<随机生成>"
  limiter: false  # Workers 端已限流，SearXNG 端不重复限

engines:
  - name: google
    engine: google
    shortcut: g
  - name: bing
    engine: bing
    shortcut: b
  - name: duckduckgo
    engine: duckduckgo
    shortcut: ddg
  - name: wikipedia
    engine: wikipedia
    shortcut: wp
```

## 目录结构

```
searx-workers/
├── PRD.md                  # 本文档
├── workers/                # Cloudflare Workers 项目
│   ├── wrangler.toml       # Workers 配置
│   ├── src/
│   │   ├── index.ts        # 入口（路由）
│   │   ├── search.ts       # 搜索逻辑 + 缓存
│   │   ├── templates/      # HTML 模板
│   │   │   ├── home.ts     # 首页
│   │   │   └── results.ts  # 结果页
│   │   └── utils/
│   │       ├── cache.ts    # KV 缓存工具
│   │       └── limiter.ts  # 限流
│   └── package.json
├── searxng/                # SearXNG Docker 配置
│   ├── docker-compose.yml
│   ├── settings.yml        # SearXNG 配置
│   └── tunnel.sh           # Cloudflare Tunnel 启动脚本
└── README.md               # 部署文档
```

## 部署步骤（概要）

### Step 1：部署 SearXNG
1. 安装 Docker
2. `cd searxng && docker compose up -d`
3. 验证：`curl http://localhost:8080/search?q=test&format=json`

### Step 2：配置 Cloudflare Tunnel
1. 安装 cloudflared
2. `cloudflared tunnel create searxng`
3. 配置路由，将 tunnel 指向 localhost:8080
4. `cloudflared tunnel run searxng`

### Step 3：部署 Workers
1. `cd workers && npm install`
2. 配置 wrangler.toml（KV namespace、环境变量）
3. `wrangler deploy`
4. 绑定自定义域名（可选）

## 环境变量

| 变量名 | 说明 | 示例 |
|--------|------|------|
| SEARXNG_URL | SearXNG API 地址（Tunnel URL） | https://searxng.xxx.cfargotunnel.com |
| SEARXNG_TOKEN | API 鉴权 Token | 随机字符串 |
| CACHE_TTL | KV 缓存过期时间（秒） | 3600 |
| RATE_LIMIT | 单 IP 每分钟请求上限 | 30 |

## 成本估算

| 项目 | 费用 |
|------|------|
| Cloudflare Workers 免费版 | 10 万次/天，0 元 |
| Cloudflare KV 免费版 | 10 万次读/天，1000 次写/天，0 元 |
| Cloudflare Tunnel | 免费 |
| SearXNG Docker | 自有机器运行，0 元 |
| **总计（个人使用）** | **0 元** |

> 如搜索量超出免费额度，Workers 付费版 $5/月，KV 付费版 $5/月，合计约 ¥70/月，可支撑百万级请求。

## 风险与应对

| 风险 | 影响 | 应对 |
|------|------|------|
| 上游搜索引擎封 SearXNG IP | 搜索结果减少 | 配置多引擎轮询，加代理（P2） |
| Mac 休眠导致 SearXNG 下线 | 搜索不可用 | 设置不休眠 / 迁移到 VPS |
| KV 写入超免费额度 | 缓存失效 | 加长 TTL / 升级付费版 |
