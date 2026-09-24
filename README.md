# Academic Homepage of Yu Xinqiang

基于 [acad-homepage](https://github.com/RayeRen/acad-homepage.github.io) 模板的个人学术主页，部署在 GitHub Pages。

- **English (default):** `https://www.yxq0413.top/`
- **中文:** `https://www.yxq0413.top/zh-cn/`

页面右上角导航栏第一个按钮可在中英文之间切换。

## 目录结构

| 文件 | 说明 |
|---|---|
| `_pages/about.md` | **英文主页**（默认，`/`）。所有英文内容都在这里 |
| `_pages/about-zh.md` | **中文主页**（`/zh-cn/`）。所有中文内容都在这里 |
| `_config.yml` | 站点与个人信息（名称、邮箱、GitHub、头像、中英文侧边栏资料） |
| `_data/navigation.yml` | 中英文两套导航栏标题 |
| `images/avatar.png` | 侧边栏头像 |
| `CNAME` | 自定义域名（www.yxq0413.top），不要删除 |

## 常用修改

### 添加 News（论文动态 / 竞赛动态）

两个页面各有一个 `# 📰 News` 区块，内含 **📄 Paper News / 论文动态** 与 **🏆 Competition News / 竞赛动态** 两个小节。按时间倒序在列表最上方加一行即可：

```markdown
- *2026.10* 🎉 Our paper "XXX" was accepted to **NeurIPS 2026**. [[Paper]]() [[Code]]()
```

（文件里有注释掉的模板行，复制取消注释即可。）**记得英文页和中文页各加一份。**

### 添加论文

`# 📝 Publications` 区块内有注释掉的 `paper-box` 模板（带图版式）和普通列表模板，复制修改即可。论文缩略图放 `images/` 目录。

### 修改个人信息

编辑 `_config.yml` 中的 `author`（英文）和 `author_zh`（中文）字段。想加 Google Scholar、ORCID 等链接，填上对应字段就会自动出现在侧边栏。

## 本地预览

```bash
bundle exec jekyll serve   # 需要 Ruby + Jekyll
# 或使用 Docker：
docker run --rm -v "$PWD:/srv/jekyll" -p 4000:4000 jekyll/jekyll jekyll serve
```

## 部署

直接 `git push` 到 `main` 分支，GitHub Pages 会自动构建（约 1-2 分钟生效）。

## 致谢

- 模板来自 [RayeRen/acad-homepage.github.io](https://github.com/RayeRen/acad-homepage.github.io)（MIT License），参考了 [tangjyan/zh-cn](https://github.com/tangjyan/zh-cn) 的中文版本
- 底层受 [mmistakes/minimal-mistakes](https://github.com/mmistakes/minimal-mistakes) 与 [academicpages](https://github.com/academicpages/academicpages.github.io) 影响
