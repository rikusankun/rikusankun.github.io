# 陆间山舍

[![Deploy Hugo site to Pages](https://github.com/rikusankun/rikusankun.github.io/actions/workflows/hugo.yml/badge.svg?branch=main)](https://github.com/rikusankun/rikusankun.github.io/actions/workflows/hugo.yml)

Lu Shanjun's Blog

[English](README.md) | [中文](README_ZH.md)

陆间山舍 is the personal blog of 陆山君 (Riku Sankun). Built with [Hugo](https://gohugo.io/) and the [Stack](https://github.com/CaiJimmy/hugo-theme-stack) theme, automatically linted, built and deployed to GitHub Pages via GitHub Actions.

- Live site: <https://rikusankun.github.io/>
- Repository: <https://github.com/rikusankun/rikusankun.github.io>
- Site title: 陆间山舍 (Lu Jian Shan She, literally "a mountain lodge in the Lu hills")
- Tagline: 总有一天我会再见到你 · 创造永不落幕

![Screenshot of the Lujian Shanshe homepage](docs/images/home-screenshot.jpg)

## Requirements

| Dependency | Version | Notes |
| --- | --- | --- |
| Hugo | 0.168.0 **extended** | The theme uses SCSS; the standard edition cannot build it |
| Git | Any recent version | The theme is a git submodule; clone with submodules |

Check whether Hugo is the extended edition:

```bash
hugo version
# Expected to contain +extended, e.g. hugo v0.168.0-...+extended windows/amd64
```

## Getting Started

```bash
# Clone with theme submodules
git clone --recurse-submodules https://github.com/rikusankun/rikusankun.github.io.git
cd rikusankun.github.io

# Local preview at http://localhost:1313/
hugo server --bind 127.0.0.1 --port 1313
```

If you already cloned without submodules:

```bash
git submodule update --init --recursive
```

## Project Structure

```text
.
├── .github/workflows/hugo.yml   # CI: quality gate → build → deploy
├── .markdownlint.json           # Markdown lint rules
├── archetypes/                  # New post templates
├── config/_default/
│   ├── menu.toml                # Navigation menu
│   └── params.toml              # Theme parameters
├── content/
│   ├── page/                    # Standalone pages (About, etc.)
│   └── post/                    # Blog posts
├── docs/                        # Writing, config and ops guides
├── static/fonts/monogram/       # Site fonts
├── themes/                      # Theme (git submodule, do not edit)
├── hugo.toml                    # Main site config
├── CONTRIBUTING.md              # Commit conventions and workflow
└── README.md
```

## Writing

```bash
hugo new post/my-article.md
```

Generates a draft with front matter under `content/post/`. Set `draft` to `false` after writing, preview locally, then commit.

See [docs/内容写作规范.md](docs/内容写作规范.md) for writing conventions.

## Deployment

**Push to publish.** Every push to `main` triggers CI:

1. `quality`: markdownlint (`content/**/*.md`, `README.md`, `CONTRIBUTING.md`) + Hugo build check; failures block the pipeline
2. `build`: builds the site with `hugo --minify`
3. `deploy`: publishes to GitHub Pages (only on pushes to `main`)

```bash
git add .
git commit -m "feat: 新增文章《xxx》"
git push origin main
```

Deployment status: [Actions](https://github.com/rikusankun/rikusankun.github.io/actions).

## Documentation

| Document | Contents |
| --- | --- |
| [CONTRIBUTING.md](CONTRIBUTING.md) | Git commit conventions, branching, collaboration |
| [docs/内容写作规范.md](docs/内容写作规范.md) | Markdown conventions, front matter fields |
| [docs/配置手册.md](docs/配置手册.md) | Site config, theme parameters, customization |
| [docs/运维手册.md](docs/运维手册.md) | CI/CD, troubleshooting, theme upgrades |

## FAQ

**Deployment blocked by markdownlint?** Fix the formatting according to `.markdownlint.json`.

**Build fails with `TOCSS: failed to transform`?** Hugo is the standard edition; install the extended edition.

**Styles missing or layout broken?** Submodules were not fetched; run `git submodule update --init --recursive`.

**Site not updated after pushing?** Check whether Actions failed; the quality gate blocks deployment on failure.

## License

Original blog posts, images and copy are licensed under [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/), unless otherwise noted. See [LICENSE-CONTENT.md](LICENSE-CONTENT.md).

The Stack theme and theme-derived template/style overrides follow the upstream [GPL-3.0](https://github.com/CaiJimmy/hugo-theme-stack/blob/master/LICENSE). Third-party fonts, scripts and referenced materials retain their original licenses.
