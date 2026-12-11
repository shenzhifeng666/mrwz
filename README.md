# 骂人海报

一个单文件 HTML 海报：艺术体立体字、3D 视差和响应式交互动效。

## 用法

- 直接用浏览器打开 `yjh-poster.html`，或把它放到任意静态服务器根目录当 `index.html`。
- 在线地址：http://110.41.58.27/

## 功能

- 换人按钮轮换骂人目标：yjh → lsy → ztx → yjh
- 不自动闪色：点击海报轮换配色和吐槽短句，不换人；开心模式点按只换色。两个模式各自记住配色，拖动和功能按钮不触发点按效果
- “别骂了”按钮：标题变“[名字]天天开心”，按钮变“继续骂”，再点骂回来
- 鼠标跟随倾斜，点击触发立体弹跳、方向回弹、冲击波和粒子；手机横拖调整视角，松手自动回正
- 保留原生双指缩放，两个按钮支持键盘操作；系统设为减少动态效果时，停用跟随、回弹和粒子

## 加名字

只改一处：打开 `yjh-poster.html`，搜 `CONFIG.targetNames`，在数组里加一行，例如 `'新名字',`。换人、标题、开心模式全自动跟着走。

## 版本存档

旧版不会被新版覆盖。要看实际效果，打开对应 HTML，点 GitHub 的下载按钮，再用浏览器打开文件。

| 版本 | HTML 文件 | 改动 |
| --- | --- | --- |
| V1 · 原版 | [查看 HTML](https://github.com/shenzhifeng666/mrwz/blob/36f7a42410984ad1b98509bbef40eaa7a4d406b8/yjh-poster.html) | 原始海报与自动闪色。 |
| V2 · 3D 初版 | [查看 HTML](versions/v2-3d-no-auto-flash.html) | 加入立体景深和回弹，移除自动闪色；原先只作为 HTML 附件交付。 |
| V3 · 点按换色和换词 | [查看 HTML](https://github.com/shenzhifeng666/mrwz/blob/13f997c71f9f6a66a70073a1c5758aed533db793/yjh-poster.html) | 点海报换配色和吐槽词，保留当前人物。 |
| V4 · 手势修正版 | [查看 HTML](https://github.com/shenzhifeng666/mrwz/blob/a5def729e9d8060c365b43abbedc064d8d9a5068/yjh-poster.html) | 修正拖动、双指缩放误触换色。 |
| V5 · 清爽版 | [查看 HTML](https://github.com/shenzhifeng666/mrwz/blob/a4a7a703ef8fcc1e113bac37c7208f9f9f76e769/yjh-poster.html) | 移除底部操作提示，保留正文、按钮和互动。 |

后续每代可交付的版本保留独立的 Git 提交，并在本表添加指向该提交的固定链接。仓库更新不会自动替换华为云上的首页。
