# feishu-img-watermark-shortcut · 图片批量水印捷径 + 渲染服务

产品形态: B端
项目阶段: 存量（已上架）

## 概述

飞书多维表格 FaaS 字段捷径：图片批量水印（本仓根，跑飞书沙箱）+ 配对渲染服务 `wm-render-api/`（pngjs+jpeg-js+opentype.js+qrcode，中文字体 Noto Sans CJK 子集，Vercel 托管 `wm.snapdiff.app`）。架构=「渲染 URL 直链」：源图经附件自带 tmp_url 签名直链传给渲染服务，图片即时生成不落盘，捷径返回渲染直链由平台转存为真附件。

## 快速命令

```bash
npm install && npm test          # 捷径单测
cd wm-render-api && npm install && npm test   # 渲染服务单测（36 例）
```

## 关键约定

- 渲染 URL 直链架构（同二维码线，勿加回凭据/上传闭环）
- 大陆可达性：对外链接统一 `wm.snapdiff.app` 子域，禁用 `*.vercel.app`（DNS 污染）；发链接前断代理直连验证
- i18n 中/英/日三语；校验/档位规则与渲染服务逐条对齐，改任一侧双端同步跑测试

## 流程

B端存量流程（见全局 CLAUDE.md 第四节）。本仓 git 即产品真源（2026-12-29 自 feishu_table 家族仓迁出）；更早背景见工作区 `feishu_pro/docs/`（过渡期指针）。
