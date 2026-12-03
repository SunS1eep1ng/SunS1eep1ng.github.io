# 易镇毅的学术主页

首页内容在 `index.md`。顶部两行 `---` 包住的是页面配置，正文从 About Me 开始。

## 在 GitHub 上修改

1. 打开仓库的 `index.md`，点击铅笔图标 **Edit this file**。
2. 修改文字，点击 **Preview** 查看 Markdown 内容，再点 **Commit changes** 提交到 `main`。
3. 在 **Actions** 中查看 Pages 部署。部署成功后刷新主页。

添加论文时复制一个完整的 `<div class="entry" markdown="1">` 图文条目（含内层 `entry-copy` 和两个闭合标签），替换标题、链接、作者和会议。Markdown 的 `[标题](网址)` 创建链接，`**姓名**` 加粗作者，`*会议名*` 设置斜体。

## 更新 CV 和样式

进入 `assets` 文件夹，用 **Add file → Upload files** 上传新版公开简历，保留文件名 `Zhenyi_Yi_CV.pdf`。主页的 CV 链接会自动带上本次部署的版本号。更新时使用同一份申请版 PDF 替换站点文件。部署后从公开首页打开 Curriculum vitae，核对下载文件与本地定稿的 SHA-256。页面字体、间距和颜色在 `assets/site.css`，页面外框在 `_layouts/default.html`。

## 访问与协作

[打开已发布的主页](https://suns1eep1ng.github.io/)。[编辑首页](https://github.com/SunS1eep1ng/SunS1eep1ng.github.io/edit/main/index.md) 或 [编辑生活页](https://github.com/SunS1eep1ng/SunS1eep1ng.github.io/edit/main/life.md)。有写入权限的协作者可以提交修改，其他人可以通过 fork 和 pull request 提议修改。合并到 `main` 后，GitHub Pages 会自动发布。

## 侧栏、头像和论文配图

简介、论文、教学和教育经历在 `index.md`。左栏的姓名、单位、联系链接和顶部导航在 `_layouts/default.html`。目前头像使用 GitHub 公开头像，可用自己的方形照片替换 `assets/avatar.jpg`，同时更新模板里的图片说明。自动科研和 OpenArm 展示论文图 1，formation 展示原稿第 4 页的图 3，点击 formation 缩略图可查看大图；添加新图时把文件放进 `assets`，再参照已有论文条目插入图片。

## 写力量举手记

顶部的 Life 对应 `life.md`，与学术首页分开。打开它，保留顶部的配置，在“力量举”下面写正文即可。日期用训练或比赛实际发生的日期。例子只示范排版，请替换成自己的文字：

```markdown
#### 我的文章标题

*年/月/日*

正文第一段。
```

首页的 Ongoing Research 在 `index.md`。后续有公开预印本时，可以把相应项目标题改成 Markdown 链接。

