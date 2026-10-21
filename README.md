# Academic Homepage of Yu Xinqiang

基于 [acad-homepage](https://github.com/RayeRen/acad-homepage.github.io) 模板的个人学术主页，部署在 GitHub Pages。

- **English (default):** `https://tju-yxq.github.io/homepage/`
- **中文:** `https://tju-yxq.github.io/homepage/zh-cn/`
- 站点总览（含笔记 wiki）：`https://tju-yxq.github.io/`

页面右上角导航栏第一个按钮可在中英文之间切换。

> **注意 baseurl**
> 本仓库是 GitHub Pages **项目站点**，挂在 `https://tju-yxq.github.io/homepage/` 下，
> 因此 `_config.yml` 里必须保留 `baseurl: "/homepage"`，模板里所有站内链接都走
> `relative_url` 过滤器。改仓库名或换自定义域名时这两处要同步改。

## 目录结构

| 文件 | 说明 |
|---|---|
| `_pages/about.md` | **英文主页**（默认，`/`）。所有英文内容都在这里 |
| `_pages/about-zh.md` | **中文主页**（`/zh-cn/`）。所有中文内容都在这里 |
| `_config.yml` | 站点与个人信息（名称、邮箱、GitHub、头像、中英文侧边栏资料） |
| `_data/navigation.yml` | 中英文两套导航栏标题 |
| `images/avatar.png` | 侧边栏头像 |

## 常用修改

### 添加 News（论文动态 / 竞赛动态）

两个页面各有一个 `# 📰 News` 区块，内含 **📄 Paper News / 论文动态** 与 **🏆 Competition News / 竞赛动态** 两个小节。按时间倒序在列表最上方加一行即可：

```markdown
- *2026.10* 🎉 Our paper "XXX" was accepted to **NeurIPS 2026**. [[Paper]]() [[Code]]()
```

（直接仿照列表里已有条目的格式写即可，注意新条目与上一条之间不要夹 HTML 注释。）**记得英文页和中文页各加一份。**

### 添加论文

`# 📝 Publications` 区块内有注释掉的 `paper-box` 模板（带图版式）和普通列表模板，复制修改即可。论文缩略图放 `images/` 目录。

### 修改个人信息

编辑 `_config.yml` 中的 `author`（英文）和 `author_zh`（中文）字段。想加 Google Scholar、ORCID 等链接，填上对应字段就会自动出现在侧边栏。

## 本地预览

```bash
# 本地没有 /homepage 前缀，所以要用空 baseurl
bundle exec jekyll serve --baseurl ""     # 需要 Ruby + Jekyll

# 或使用 Docker（该镜像已含 Jekyll，同样要清空 baseurl）：
docker run --rm -v "$PWD:/srv/jekyll" -p 4000:4000 jekyll/jekyll \
  jekyll serve --baseurl "" --watch
```

浏览器打开 `http://127.0.0.1:4000/`。**不要**用带 baseurl 的方式本地预览，
否则资源路径会指向 `http://127.0.0.1:4000/homepage/...` 而 404。

## 部署

直接 `git push` 到 `main` 分支，GitHub Pages 会自动构建（约 1-2 分钟生效）。

## 致谢

- 模板来自 [RayeRen/acad-homepage.github.io](https://github.com/RayeRen/acad-homepage.github.io)（MIT License），参考了 [tangjyan/zh-cn](https://github.com/tangjyan/zh-cn) 的中文版本
- 底层受 [mmistakes/minimal-mistakes](https://github.com/mmistakes/minimal-mistakes) 与 [academicpages](https://github.com/academicpages/academicpages.github.io) 影响
