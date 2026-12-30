# ShortPlayMonitor 长剧保护补丁版（fork from thsrite/MoviePilot-Plugins）

基于上游 ShortPlayMonitor v5.0.0 的补丁版，仅在插件归集链路增加「长剧/正规剧保护」判定。

## 补丁内容（v5.0.1）

- 识别到正规媒体身份（`media_source` + `media_id`）的剧集，**不再**硬链接/归集进短剧库，
  保留在下载池，交回 MoviePilot 自身的电视剧目录与分类策略整理。
- 无身份的纯短剧维持原有归集行为，现有短剧链路不受影响。
- 新增配置开关 `protect_series`（默认开启），可在插件配置页关闭以恢复上游行为。

## 判定逻辑

| protect_series | 有正规身份 | 行为 |
| --- | --- | --- |
| 开（默认） | 是 | 跳过短剧归集，交回 MP 整理 |
| 关 | 是 | 走上游原正规转移/刮削 |
| 任意 | 否 | 走上游原 fallback 归集 |

## 安装

MoviePilot 插件市场添加本仓库地址后安装 `ShortPlayMonitor`；或在安装接口传入 `repo_url`。

## 回滚

移除本仓库来源、重装上游 `thsrite/MoviePilot-Plugins` 对应版本即可。
