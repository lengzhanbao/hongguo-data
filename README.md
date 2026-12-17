# hongguo-data

红果短剧（hongguoduanju.com）全库元数据矩阵构建与分发仓库。

## 数据规格

- **数据源**：官方 Sitemap 全部分片（分片数由总索引 `sitemap/hongguoduanju/index.xml` 动态发现，当前 28 片；去重唯一 ID 约 57.5 万部）
- **抓取端点**：`https://hongguoduanju.com/player/<id>?__loader=player_(series_id)/page&__ssrDirect=true`
- **单条字段**：
  - `id`：剧集唯一 ID（雪花 ID 字符串）
  - `title`：剧名
  - `cover`：封面图片 URL
  - `intro`：前 50 字精简简介
  - `tags`：题材标签数组
  - `eps`：总集数
  - `new_at`：上架日期（优先取官方 `first_visible_time`，回退取 ID 时间戳）
- **输出格式**：
  - `catalog.json.gz`：Level-9 Gzip 压缩的全量数组（~35 MB）
  - `summary.json`：构建统计、覆盖率、时间戳

## 获取最新数据

- **增量优先（推荐）**：Web 服务同步脚本 `build_sqlite_catalog.mjs` 会优先检查并下载 `catalog.delta.json.gz`（~1-3 MB）直接落库 SQLite。
- **全量下载**：直接从 Releases 下载 `catalog.json.gz`（~80 MB）：

```bash
curl -LO https://github.com/lengzhanbao/hongguo-data/releases/latest/download/catalog.json.gz
gzip -d catalog.json.gz
```

## 构建方法

```bash
# 增量抓取单分片（传入昨天的 catalog.json.gz 作为基线复用）
node scripts/build_shard.mjs --shard 1 --part 0 --parts 4 --concurrency 6 --baseline ./baseline/catalog.json.gz

# 强制全量审计抓取单分片
node scripts/build_shard.mjs --shard 1 --part 0 --parts 4 --concurrency 6 --full

# 合并所有分片并生成全量 + Delta 增量包
node scripts/merge_catalog.mjs --in-dir ./shards --out-dir ./dist --baseline-catalog ./baseline/catalog.json.gz --from-tag full-20261001 --to-tag full-20261002
```


## 本仓库的运行与保存

GitHub Actions 每日运行增量构建，定期进行全量审计。构建结果以独立标签发布到 [Releases](https://github.com/lengzhanbao/hongguo-data/releases)，历史版本保留。

初始基线来自 [wmefanit/hongguo-data](https://github.com/wmefanit/hongguo-data/releases/tag/full-20261214-49244258815-1)。Actions 临时附件会按保留期限过期，已发布的 Releases 不受该期限影响。
