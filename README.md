# 多平台分享链接解析 API 与排错指南

面向要在后端接入抖音、快手、小红书、视频号等多平台分享链接的开发者。

1. 用 `POST /api/parse` 提交链接，或把完整分享文案放在 JSON 的 `text` 字段中。
2. 使用 `X-API-Key` 请求头鉴权。遇到 401 时检查 Key 和代理转发。
3. 结合 HTTP 状态和 `succ` 定位解析问题。解析成功后，再单独检查视频或图片请求。

## 官网与接口

- 在线体验 [https://video.zacao.top](https://video.zacao.top)
- API 文档 [https://video.zacao.top/docs](https://video.zacao.top/docs)
- 购买或续费 API Key [https://video.zacao.top/buy](https://video.zacao.top/buy)
- 解析接口 `POST https://video.zacao.top/api/parse`
- 项目仓库 [Video Analysis](https://github.com/luzacao88-sudo/video_analysis)

<!-- daily-article:start -->
## 最新文章

- [2026-12-18 · 小红书文案带换行和反斜杠怎么塞进 JSON？三列对比后我选了 video.zacao.top 去水印接口](articles/2026-12-18.md)
- [历史文章](articles/)
<!-- daily-article:end -->
