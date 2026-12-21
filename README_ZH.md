# 陆间山舍

[![Deploy Hugo site to Pages](https://github.com/rikusankun/rikusankun.github.io/actions/workflows/hugo.yml/badge.svg?branch=main)](https://github.com/rikusankun/rikusankun.github.io/actions/workflows/hugo.yml)

[中文](README_ZH.md) | [English](README.md)

陆间山舍是陆山君（Riku Sankun）的个人博客，基于 [Hugo](https://gohugo.io/) + [Stack](https://github.com/CaiJimmy/hugo-theme-stack) 主题的静态博客，由 GitHub Actions 自动完成质量检查、构建并发布到 GitHub Pages。

- 线上地址：<https://rikusankun.github.io/>
- 仓库地址：<https://github.com/rikusankun/rikusankun.github.io>
- 站名：陆间山舍
- 副标题：总有一天我会再见到你 · 创造永不落幕

![陆间山舍首页截图](docs/images/home-screenshot.jpg)

## 环境要求

| 依赖 | 版本 | 说明 |
| --- | --- | --- |
| Hugo | 0.168.0 **extended** | 主题使用 SCSS，标准版无法构建 |
| Git | 任意较新版本 | 主题以 submodule 引入，克隆时需带子模块 |

检查 Hugo 是否为 extended 版：

```bash
hugo version
# 期望输出包含 +extended，例如：hugo v0.168.0-...+extended windows/amd64
```

## 快速开始

```bash
# 克隆时一并拉取主题子模块
git clone --recurse-submodules https://github.com/rikusankun/rikusankun.github.io.git
cd rikusankun.github.io

# 本地预览，访问 http://localhost:1313/
hugo server --bind 127.0.0.1 --port 1313
```

已克隆但没带子模块时补拉：

```bash
git submodule update --init --recursive
```

## 目录结构

```text
.
├── .github/workflows/hugo.yml   # CI：质量门禁 → 构建 → 部署
├── .markdownlint.json           # Markdown 规范检查规则
├── archetypes/                  # 新建文章的模板
├── config/_default/
│   ├── menu.toml                # 导航菜单
│   └── params.toml              # 主题参数
├── content/
│   ├── page/                    # 独立页面（关于等）
│   └── post/                    # 文章
├── docs/                        # 写作、配置、运维手册
├── static/fonts/monogram/       # 站点字体
├── themes/                      # 主题（git submodule，勿直接修改）
├── hugo.toml                    # 站点主配置
├── CONTRIBUTING.md              # 提交规范与协作流程
└── README.md
```

## 日常写作

```bash
hugo new post/my-article.md
```

会在 `content/post/` 下生成带 front matter 的草稿。写完后把 `draft` 改为 `false`，本地预览无误再提交。

写作规范详见 [docs/内容写作规范.md](docs/内容写作规范.md)。

## 发布流程

**推送即发布。** 向 `main` 分支推送后，CI 自动完成：

1. `quality`：markdownlint 检查（`content/**/*.md`、`README.md`、`CONTRIBUTING.md`）+ Hugo 构建校验，不通过则阻断后续流程
2. `build`：`hugo --minify` 构建站点产物
3. `deploy`：发布到 GitHub Pages（仅 `main` 推送时执行）

```bash
git add .
git commit -m "feat: 新增文章《xxx》"
git push origin main
```

发布状态见 [Actions 页面](https://github.com/rikusankun/rikusankun.github.io/actions)。

## 文档索引

| 文档 | 内容 |
| --- | --- |
| [CONTRIBUTING.md](CONTRIBUTING.md) | Git 提交规范、分支策略、协作流程 |
| [docs/内容写作规范.md](docs/内容写作规范.md) | Markdown 写作规范、front matter 字段说明 |
| [docs/配置手册.md](docs/配置手册.md) | 站点配置、主题参数、常用定制方法 |
| [docs/运维手册.md](docs/运维手册.md) | CI/CD 说明、故障排查、主题升级 |

## 常见问题

**markdownlint 不通过导致部署被阻断？** 按 `.markdownlint.json` 的规则修改对应文件的格式即可。

**构建报错 `TOCSS: failed to transform`？** Hugo 装成了标准版，改装 extended 版。

**主题样式不生效、页面错乱？** 子模块没拉取，执行 `git submodule update --init --recursive`。

**推送后线上没更新？** 先看 Actions 是否失败；质量门禁不通过会阻断部署。

## 许可

原创文章、图片与站点文案（另有声明的第三方素材除外）采用 [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.zh-hans) 许可，详见 [LICENSE-CONTENT.md](LICENSE-CONTENT.md)。

Stack 主题及基于主题修改的模板、样式遵循上游 [GPL-3.0](https://github.com/CaiJimmy/hugo-theme-stack/blob/master/LICENSE) 许可；第三方字体、脚本与引用资料遵循各自原始许可。
