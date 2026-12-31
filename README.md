# legal

游戏和 App 的公开协议文件（隐私政策、用户协议），通过 GitHub Pages 发布。目录页用中性说法，不写公司名，各协议的提供方以协议页面为准：
https://haoyc123.github.io/legal/

## 目录结构

一款游戏一个文件夹，文件夹名用游戏英文名（全小写，单词之间用短横线）：

```
legal/
├─ README.md
├─ index.html                     目录页，列出各游戏的协议链接
├─ zombie-tide-fortress/          尸潮堡垒（TikTok 小游戏）
│  ├─ privacy-policy.html
│  └─ terms-of-use.html
├─ sugarpeel/                     Sugar Peel（TikTok 小游戏，路径按后台已填链接）
│  ├─ privacy.html
│  └─ terms.html
├─ health-symptom-tracker/        Pip: Chronic Illness Support（App，原名 Health Symptom Tracker & Meds，主体 INVOICE MAKER Ltd.）
│  ├─ privacy-policy.html
│  └─ terms-of-use.html
├─ auguriel/                      Auguriel（App）
│  ├─ privacy-policy.html
│  └─ terms-of-use.html
├─ gpu-rush/                      GPU Rush（TikTok 小游戏）
│  ├─ privacy-policy.html
│  └─ terms-of-use.html
├─ help-her-shine/                Help Her Shine（TikTok 小游戏）
│  ├─ privacy-policy.html
│  └─ terms-of-use.html
└─ gpu-rush-ios/                  GPU Rush（iOS）
   ├─ privacy-policy.html
   └─ support.html                技术支持页
```

## 已上线的网址

| 游戏 | 隐私政策 | 用户协议 |
|---|---|---|
| Zombie Tide Fortress（尸潮堡垒） | https://haoyc123.github.io/legal/zombie-tide-fortress/privacy-policy.html | https://haoyc123.github.io/legal/zombie-tide-fortress/terms-of-use.html |
| Sugar Peel | https://haoyc123.github.io/legal/sugarpeel/privacy.html | https://haoyc123.github.io/legal/sugarpeel/terms.html |
| Pip: Chronic Illness Support（App，原名 Health Symptom Tracker & Meds，主体 INVOICE MAKER Ltd.） | https://haoyc123.github.io/legal/health-symptom-tracker/privacy-policy.html | https://haoyc123.github.io/legal/health-symptom-tracker/terms-of-use.html |
| Auguriel（App） | https://haoyc123.github.io/legal/auguriel/privacy-policy.html | https://haoyc123.github.io/legal/auguriel/terms-of-use.html |
| GPU Rush | https://haoyc123.github.io/legal/gpu-rush/privacy-policy.html | https://haoyc123.github.io/legal/gpu-rush/terms-of-use.html |
| GPU Rush（iOS） | https://haoyc123.github.io/legal/gpu-rush-ios/privacy-policy.html | 未上线 |
| Help Her Shine | https://haoyc123.github.io/legal/help-her-shine/privacy-policy.html | https://haoyc123.github.io/legal/help-her-shine/terms-of-use.html |

GPU Rush（iOS）技术支持页：https://haoyc123.github.io/legal/gpu-rush-ios/support.html

## 规矩

1. 每款游戏的文件名固定为 `privacy-policy.html` 和 `terms-of-use.html`。
2. 网址填进平台后台后，不要改文件名、不要挪位置，否则后台链接会失效。
3. 需要其他语言时，在游戏文件夹下加语言子文件夹（例如 `zombie-tide-fortress/ja/`），英文版保持原位置。
4. 协议更新时直接修改原文件并更新生效日期，旧版本由 git 历史保留。
5. 新增游戏时，同时在 `index.html` 和本文件的表格里加一行。
