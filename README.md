# fake bird · 公开博客操作手册

这是一个纯静态网站，部署在 GitHub Pages 上。**你写，别人看、评论、点赞。**

## 先部署网站

1. 打开 GitHub 网页 → 仓库 `chauncyms/chauncyms.github.io`
2. 把这个包里的文件传到仓库根目录，覆盖原来的 `index.html`：
   - `index.html`
   - `posts.json`
   - `posts/` 文件夹
   - `images/` 文件夹
3. 提交（Commit changes），等 1–2 分钟，打开 https://chauncyms.github.io/ 就是新版。

手机 GitHub App 里也可以传文件：进仓库 → 点 `+` → Upload files。

## 怎么发新文章（手机上操作）

每次发文要做两件事：**加一篇 Markdown + 在 `posts.json` 加一行**，缺一不可。

1. 进仓库 → `posts/` 文件夹 → `+` → Create new file
2. 文件名用英文（比如 `2026-12-05-hello.md`），内容参考 `posts/_模板.md`
3. commit
4. 打开根目录的 `posts.json` → 编辑，照下面样子，在 `]` 前加一行（记得加逗号）：

```json
{
  "id": "hello",
  "title": "标题",
  "date": "2026-12-05",
  "file": "posts/2026-12-05-hello.md",
  "excerpt": "一句话摘要，出现在首页卡片上",
  "cover": "images/cover.jpg"
}
```

5. commit。等 1–2 分钟，刷新网站，新文章就出现了。

### 插图片

1. 先进 `images/` 文件夹上传图片（文件名用英文，比如 `trip.jpg`）
2. 在文章里写：`![图片说明](images/trip.jpg)`
3. 图片说明会变成图片的文字说明。

### 用上一版的本机日志

上一版网页点「导出全部」得到 zip，里面 `logs/` 下每个 `.md` 就是一篇文章：把 `.md` 传到 `posts/`（文件名换成英文），在 `posts.json` 加对应一行。图片在 zip 的 `images/` 里，一起传到仓库 `images/`，并把 md 里的图片路径改成 `images/文件名`。

## 开通评论和点赞（Giscus，只需做一次）

评论和 👍 反应由 Giscus 驱动，数据存在 GitHub Discussions 里。**这一步要你自己在 GitHub 上点，我没法替你开。**

### 第 1 步：打开仓库的 Discussions

1. 打开 `chauncyms/chauncyms.github.io` 仓库
2. 点顶部 **Settings** → 左边 **General**
3. 往下找到 **Features**，勾上 **Discussions**，保存

### 第 2 步：新建一个分类

1. 进仓库 → **Discussions** 标签页（刚开会多出来）
2. 点右边 **New category**
3. 名字填 `General`，描述随便写，点 **Create category**
4. 记住这个分类的名字

### 第 3 步：安装 Giscus App 并授权

1. 打开 https://giscus.app ，点 **Configure**
2. 用 GitHub 登录，授权安装 Giscus App
3. 在仓库列表里只选 `chauncyms/chauncyms.github.io`
4. 回到 giscus.app 的配置页，4 个参数这样选：
   - Repository：`chauncyms/chauncyms.github.io`
   - Mapping：选 **Discussion title** 或 **Discussion URL**（推荐 Discussion title）
   - Category：选刚才建的 `General`
   - 开启 Reactions（反应），这样别人能点 👍
5. 页面下面会生成一段 `<script>` 代码，里面有 4 个关键值：
   - `data-repo-id`（仓库 ID）
   - `data-category-id`（分类 ID）
   - `data-category="General"`（分类名）

### 第 4 步：把 3 个值填进网站

1. 打开仓库根目录的 `index.html`，点铅笔编辑
2. 找到最下面 `<script>` 里的 `GISCUS`，把 3 个 `PLACEHOLDER_...` 换成第 3 步拿到的真实值
3. commit。等 1–2 分钟，打开任意一篇文章，底部就会出现评论区，别人登录 GitHub 就能评论和点 👍。

在填好之前，文章页底部会显示「评论区还没开通」，不会报错。

## 隐私提醒

- 这是**公开仓库**：文章、图片、commit 历史，任何人都能看到，哪怕以后删掉，历史里也还留着痕迹。
- 私密日记、身份证、住址、密码等不要发上来。私密内容请留在上一版本地网页或 Obsidian 里。
- 评论者用自己的 GitHub 账号发言，公开可见。

## 文件说明

```
index.html    首页 + 文章页（单文件，无外部依赖，离线也能打开）
posts.json    文章清单，发文时维护
posts/        每篇文章一个 .md，_模板.md 是模板
images/       文章图片
README.md     这份手册
```

没有构建步骤，也没有数据库。改完文件 commit 就发布。
