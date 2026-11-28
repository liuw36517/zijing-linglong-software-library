# 紫荆玲珑软件库

基于 GitHub Pages 的中文静态软件目录。访客可搜索软件、按分类筛选和排序，并点击网盘分享链接前往下载页面。本项目只展示发布者提供的链接，不托管软件文件。

## 添加软件
编辑根目录 `catalog.json`，在 `software` 数组中添加条目：

```json
{
  "software": [
    {
      "name": "软件名称",
      "description": "简短介绍",
      "category": "效率工具",
      "platform": "Windows / Android",
      "version": "1.2.0",
      "updated": "2026-11-28",
      "tags": ["工具", "开源"],
      "downloadUrl": "https://网盘分享链接",
      "driveName": "网盘下载",
      "icon": "软",
      "featured": true
    }
  ]
}
```

`downloadUrl` 请使用完整的 `https://` 分享链接。日期建议使用 `YYYY-MM-DD`；`featured` 可省略或设为 `true`。

## 发布
在 GitHub 仓库 **Settings → Pages** 选择从 `master` 分支根目录发布。提交 `index.html`、`style.css`、`app.js`、`catalog.json` 后，Pages 将构建静态站点。后续更新只需编辑并提交 `catalog.json`。

## 安全与合规
仅收录有权分享的软件及可信来源。下载前核对发布者、版本、权限和文件安全性，并遵守软件许可、版权及网盘平台规则。网盘可能要求登录或提取码；访问与下载条件由相应服务决定。
