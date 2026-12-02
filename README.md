# cloud-dist-resource

Public static hosting for **Zhanlu WeChat receipts** via GitHub Pages.

## 目录结构（重要）

- **`main`（本分支，仓库首页默认显示）**：只放这份说明文件，不含回执内容。
- **`gh-pages`**：所有实际发布内容在这里，位于 `zhanlu/<release_id>/` 子目录。

> 在仓库首页看不到回执文件是正常的 —— 请把分支切换到 `gh-pages`：
> https://github.com/smallmonkeyas/cloud-dist-resource/tree/gh-pages/zhanlu

## 在线访问

- 站点根：`https://smallmonkeyas.github.io/cloud-dist-resource/` 会返回 404（刻意不放索引页，避免历史 release 被公开枚举）。
- 请通过微信 `news` 图文卡片给出的**具体文件 URL** 打开，例如：
  `https://smallmonkeyas.github.io/cloud-dist-resource/zhanlu/<release_id>/receipt.html`
- 每次发布生成唯一 `release_id`，增量追加，历史链接永久有效。

## 说明

- 每次发布前做凭证/密钥特征扫描，命中即拒绝发布；单文件上限 20MB。
- 本仓库为 **public**：任何拿到 URL 的人都能访问，`release_id` 随机串仅防枚举，不构成权限控制。
- 发布器与验收脚本见源项目 `zhanlu-wecom-bridge` 的 `tools/ghpages_publish.py` / `tools/ghpages_verify.py`。
- 首次部署 Pages 有 1–2 分钟 CDN 延迟。
