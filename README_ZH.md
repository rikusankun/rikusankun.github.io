# 陆间山舍

[![Deploy Hugo site to Pages](https://github.com/rikusankun/rikusankun.github.io/actions/workflows/hugo.yml/badge.svg?branch=main)](https://github.com/rikusankun/rikusankun.github.io/actions/workflows/hugo.yml)
[![Hugo](https://img.shields.io/badge/Hugo-0.168.0%20Extended-ff4088?logo=hugo&logoColor=white)](https://gohugo.io/)
[![内容许可](https://img.shields.io/badge/内容-CC%20BY--NC--SA%204.0-lightgrey)](LICENSE-CONTENT.md)
[![最近提交](https://img.shields.io/github/last-commit/rikusankun/rikusankun.github.io?label=last%20commit)](https://github.com/rikusankun/rikusankun.github.io/commits/main)

[English](README.md) | 中文

陆间山舍是陆山君（Riku Sankun）的个人博客，基于 Hugo 与 Stack 主题构建，通过 GitHub Actions 自动发布到 GitHub Pages。

- 线上地址：<https://rikusankun.github.io/>
- 仓库地址：<https://github.com/rikusankun/rikusankun.github.io>
- GitHub：[@rikusankun](https://github.com/rikusankun)

![陆间山舍首页截图](docs/images/home-screenshot.jpg)

## 站点内容

- Windows 排错、脚本、开发环境、服务器和部署记录。
- Minecraft、游戏服务端、资源整理和实际踩坑记录。
- 美国生活、钓鱼、出行、学生优惠等资料型文章。
- 少量项目复盘和个人随笔。
- 中文内容配合英文 slug，保留稳定的文章地址。
- 已配置 sitemap、robots、Open Graph、结构化数据和移动端适配。

## 本地运行

克隆仓库时需要同时拉取主题子模块：

```bash
git clone --recurse-submodules https://github.com/rikusankun/rikusankun.github.io.git
cd rikusankun.github.io
```

如果已经克隆但缺少主题：

```bash
git submodule update --init --recursive
```

启动本地预览：

```bash
hugo server --bind 127.0.0.1 --port 1313
```

主题使用 SCSS，必须安装 **Hugo Extended**。可通过下面的命令确认：

```bash
hugo version
```

输出中应包含 `+extended`。

## 写文章

```bash
hugo new post/my-article.md
```

新文章会生成在 `content/post/` 下，默认为草稿。写完后将 `draft` 改为 `false`，本地预览无误再提交。

常用约定：

- `slug`：英文小写单词和连字符，例如 `fix-onedrive-sync`。
- `categories`：只选一个主分类，如 `技术实现`、`资源分享`、`随笔`、`游戏攻略`、`模板`。
- `tags`：优先复用已有标签，不堆砌无关热词。
- 站内链接使用 `/p/<slug>/`。
- 正文不再写 `#` 一级标题，标题放在 front matter 中。

完整规范见 [docs/内容写作规范.md](docs/内容写作规范.md)。

## 目录结构

```text
.
├── .github/workflows/hugo.yml   # 检查、构建和部署流程
├── archetypes/                  # 内容模板
├── assets/scss/                 # 自定义样式
├── config/_default/             # Hugo、菜单和主题配置
├── content/
│   ├── page/                    # 关于、归档、搜索等页面
│   └── post/                    # 博客文章
├── docs/                        # 写作、配置和运维文档
├── layouts/                     # 主题覆盖模板和自定义页面
├── static/                      # 图片、字体等静态资源
├── themes/stack/                # Stack 主题子模块
├── hugo.toml                    # Hugo 主配置
└── README.md
```

## 自动部署

向 `main` 分支推送后，GitHub Actions 会执行：

1. 拉取仓库和主题子模块。
2. 运行 Markdown 检查。
3. 安装 Hugo Extended 和 Dart Sass。
4. 构建压缩后的生产版本。
5. 上传 Pages 产物并部署。

运行状态见 [Actions 页面](https://github.com/rikusankun/rikusankun.github.io/actions)。

## 文档

| 文档 | 内容 |
| --- | --- |
| [CONTRIBUTING.md](CONTRIBUTING.md) | 提交信息和协作约定 |
| [docs/内容写作规范.md](docs/内容写作规范.md) | Markdown 与 front matter 规范 |
| [docs/配置手册.md](docs/配置手册.md) | 站点参数、菜单和主题配置 |
| [docs/运维手册.md](docs/运维手册.md) | CI/CD、故障排查和主题升级 |

## 常见问题

- 出现 `TOCSS: failed to transform`：安装的是标准版 Hugo，需要换成 Extended。
- 主题缺失或样式异常：执行 `git submodule update --init --recursive`。
- 推送后线上未更新：查看最新 Actions 是否存在检查或构建失败。
- 本地页面残留旧内容：重启 `hugo server`，或输出到新的目录重新构建。

## 许可

原创文章、图片和站点文案（另有声明的第三方素材除外）采用 [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.zh-hans) 许可，详见 [LICENSE-CONTENT.md](LICENSE-CONTENT.md)。

Stack 主题及基于主题修改的模板、样式遵循上游 [GPL-3.0](https://github.com/CaiJimmy/hugo-theme-stack/blob/master/LICENSE) 许可；第三方字体、脚本和素材保留各自原始许可。
