# abyss-vercel-dist

DOTABYSS 简中翻译的独立静态分发站。字典和清单使用 [Yaku 下载格式](https://yaku.ntr.best/translation-format.md)，内容以本仓库为准。

## AbyssMod 配置

在现有的翻译设置中填写以下值，保存后重启游戏。

```ini
Language = zh_Hans
DictionaryCDN = https://abyss.ntr.best
ManifestRootURL = https://abyss.ntr.best/manifest
```

两个根地址都不带语言标签。插件会把配置中的 `zh_Hans` 转成请求路径中的 `zh-Hans`。请配套使用本站的清单和字典，其他站点的清单可能缺少本站独有的剧情，或记录不同的字典摘要。

## 文件和请求

| 内容 | 请求路径 |
| --- | --- |
| 简中清单 | `/manifest/zh-Hans` |
| 人名 | `/zh-Hans/names.json` |
| 静态文本 | `/zh-Hans/static.json` |
| 界面 | `/zh-Hans/ui_texts.json` |
| 剧情示例 | `/zh-Hans/novels/evs_10200090101.json` |

`public/zh-Hans/manifest.json` 为唯一清单。每一项将相对于语言目录且去掉 `.json` 的路径映射到字典内容摘要，例如 `novels/evs_10200090101`。通过 `vercel.json` 也可按 Yaku 的完整路径读取 `/api/projects/dotabyss/manifest/zh-Hans` 和 `/dotabyss/zh-Hans/…`。

字典为 UTF-8 明文 JSON，更新时须按 Yaku 的规则逐层按键排序并计算内容摘要，不能直接取文件字节的 MD5。图片替换资源独立保存在 `public/replacements/`，不列入字典清单。
