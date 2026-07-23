# 宋佳个人学术主页

纯静态单文件网站（只有 `index.html`，无构建工具），部署在 GitHub Pages：
**https://jassonis135.github.io**

## 本地预览

直接双击 `index.html` 用浏览器打开即可。

## 怎么改内容

所有内容都在 `index.html` 里，用文本编辑器打开，按注释找到对应板块：

| 想改什么 | 找哪里 |
|---|---|
| 自我介绍 | `<section id="about">` 里的 `<p class="intro">` |
| 动态/News | `<section id="news">`，每条是一个 `<li>` |
| 研究方向卡片 | `<section id="research">` 的 `.interest-card` |
| 论文 | `<section id="publications">`，复制一个 `.pub` 块改文字即可 |
| 教育/经历 | `<section id="education">` 的 `<li>` |
| 荣誉奖项 | 文件末尾被注释掉的 `<section id="honors">`，填好内容后取消注释，并把导航栏里的 Honors 链接也取消注释 |

## 换照片

把你的照片命名为 `photo.jpg` 放进 `assets/` 文件夹（建议正方形、400×400 以上）。
没有照片时会自动显示 "JS" 首字母占位头像。

## 部署到 GitHub Pages

1. 在 GitHub 上新建仓库，名字必须是 `Jassonis135.github.io`（公开仓库）
2. 在本文件夹执行：
   ```
   git remote add origin https://github.com/Jassonis135/Jassonis135.github.io.git
   git push -u origin main
   ```
3. 等一两分钟，访问 https://jassonis135.github.io

以后每次改完内容：`git add -A ; git commit -m "update" ; git push`
