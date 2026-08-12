# AI 内容工厂

一句话命令生成「AI 内容工厂」主题的小红书图文卡片。别人装了就能用，改自己的管道描述就行。

## 安装

```bash
gh skill install summersalt827/xhs-content-engine
```

## 触发词

- `生成 AI 内容工厂卡片`
- `帮我做一套工具介绍的卡片`
- `把我的自动化管道做成小红书`

## 你会得到

- 6 张卡片 PNG（封面 + p1~p5），1080×1440 @2x
- 完整小红书发布文案（标题 + 正文 + 标签）
- 统一紫色 AI Skills 风格（`#2f4bf0`）

## 卡片结构

| 卡片 | 内容 |
|------|------|
| cover | 双引擎预览 + 管道标签 |
| p1 | 从手动到自动化（Before/After）|
| p2 | 引擎一：核心管道深度拆解 |
| p3 | 引擎二：辅助管道深度拆解 |
| p4 | 对比表 + 共享基础设施 |
| p5 | 3 步安装指南 |

## 组件库

`title-block` `cn-block` `compare-row` `steps-list` `layers` `pipes` `insight-blue` `insight-box` `engines` `reqs` `code-block` `choices`

## 自定义

- **颜色**: 改 `--accent` 变量
- **卡片数**: 默认 6 张，可增减
- **管道数**: 1-3 个引擎均可
