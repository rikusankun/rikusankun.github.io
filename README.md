# 陆间山舍

[![Deploy Hugo site to Pages](https://github.com/rikusankun/rikusankun.github.io/actions/workflows/hugo.yml/badge.svg?branch=main)](https://github.com/rikusankun/rikusankun.github.io/actions/workflows/hugo.yml)
[![Hugo](https://img.shields.io/badge/Hugo-0.168.0%20Extended-ff4088?logo=hugo&logoColor=white)](https://gohugo.io/)
[![License: CC BY-NC-SA 4.0](https://img.shields.io/badge/Content-CC%20BY--NC--SA%204.0-lightgrey)](LICENSE-CONTENT.md)
[![Last commit](https://img.shields.io/github/last-commit/rikusankun/rikusankun.github.io?label=last%20commit)](https://github.com/rikusankun/rikusankun.github.io/commits/main)

[中文](README_ZH.md) | English

**Lujian Shanshe** is the personal blog of **Riku Sankun (陆山君)**, built with Hugo and the Stack theme, and deployed automatically to GitHub Pages.

- Website: <https://rikusankun.github.io/>
- Repository: <https://github.com/rikusankun/rikusankun.github.io>
- Author: [@rikusankun](https://github.com/rikusankun)

![Screenshot of the Lujian Shanshe homepage](docs/images/home-screenshot.jpg)

## Highlights

- Chinese writing with stable English URL slugs.
- Posts about Windows troubleshooting, self-hosted tools, games, travel and life notes.
- Responsive Stack theme with custom homepage, categories, footer and taxonomy pages.
- SEO basics: metadata, Open Graph images, JSON-LD, robots.txt and sitemap.
- Markdown linting, Hugo build verification and GitHub Pages deployment through GitHub Actions.
- Original content licensed under [CC BY-NC-SA 4.0](LICENSE-CONTENT.md).

## Quick Start

Clone the repository together with its theme submodule:

```bash
git clone --recurse-submodules https://github.com/rikusankun/rikusankun.github.io.git
cd rikusankun.github.io
```

If the repository was cloned without submodules:

```bash
git submodule update --init --recursive
```

Start the local preview at <http://127.0.0.1:1313/>:

```bash
hugo server --bind 127.0.0.1 --port 1313
```

Hugo **extended** is required because the theme uses SCSS. Check the version with:

```bash
hugo version
```

The output should contain `+extended`.

## Write a Post

```bash
hugo new post/my-article.md
```

New posts are created under `content/post/` as drafts. Set `draft: false`, preview the result, then commit and push.

Useful conventions:

- `slug`: lowercase English words separated by hyphens.
- `categories`: one main category, such as `技术实现`, `资源分享`, `随笔`, `游戏攻略` or `模板`.
- `tags`: use existing topic names when possible.
- Internal links: `/p/<slug>/`.
- Do not add an in-body `#` title; the title comes from front matter.

See [docs/内容写作规范.md](docs/内容写作规范.md) for the full writing guide.

## Project Structure

```text
.
├── .github/workflows/hugo.yml   # Lint, build and deploy workflow
├── archetypes/                  # Content templates
├── assets/scss/                 # Custom styles
├── config/_default/             # Hugo, menu and theme configuration
├── content/
│   ├── page/                    # About, archives and search pages
│   └── post/                    # Blog posts
├── docs/                        # Writing, configuration and operations docs
├── layouts/                     # Theme overrides and custom templates
├── static/                      # Images, fonts and other static files
├── themes/stack/                # Stack theme as a Git submodule
├── hugo.toml                    # Main Hugo configuration
└── README.md
```

## Deployment

Pushing to `main` starts the GitHub Actions workflow:

1. Check out the repository and theme submodule.
2. Run Markdown lint.
3. Install Hugo Extended and Dart Sass.
4. Build the minified production site.
5. Upload the Pages artifact and deploy it.

Deployment status is available on the [Actions page](https://github.com/rikusankun/rikusankun.github.io/actions).

## Documentation

| Document | Contents |
| --- | --- |
| [CONTRIBUTING.md](CONTRIBUTING.md) | Commit and collaboration conventions |
| [docs/内容写作规范.md](docs/内容写作规范.md) | Markdown and front matter rules |
| [docs/配置手册.md](docs/配置手册.md) | Site and theme configuration |
| [docs/运维手册.md](docs/运维手册.md) | CI/CD, troubleshooting and upgrades |

## Common Issues

- **`TOCSS: failed to transform`**: install Hugo Extended instead of the standard build.
- **Missing theme or broken styles**: run `git submodule update --init --recursive`.
- **Push did not update the site**: check the latest Actions run for lint or build errors.
- **Local page looks stale**: restart `hugo server` or build into a fresh output directory.

## License

Original articles, images and site copy are licensed under [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/), unless otherwise noted. See [LICENSE-CONTENT.md](LICENSE-CONTENT.md).

The Stack theme and theme-derived template/style changes follow the upstream [GPL-3.0](https://github.com/CaiJimmy/hugo-theme-stack/blob/master/LICENSE). Third-party fonts, scripts and materials retain their original licenses.
