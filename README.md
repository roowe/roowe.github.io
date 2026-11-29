# Roowe 公开项目

这是 [roowe.github.io](https://roowe.github.io/) 的源码仓库。首页由 Hugo 和 Oink 生成，链接到各项目独立发布的页面。

## 本地预览

安装 Go 和 Hugo。Go 版本见 [go.mod](go.mod)，Hugo 版本见 [Pages 工作流](.github/workflows/pages.yaml)。在仓库根目录启动预览。

```bash
hugo server
```

打开 [http://localhost:1313/](http://localhost:1313/)。首次启动会下载 Oink，修改首页数据后预览会自动刷新。

## 添加项目链接

在 [data/home/zh.yaml](data/home/zh.yaml) 的 `cards.items` 下追加一项，填入项目标题、简介和已发布页面的 URL。现有 GW-iPG 条目可作为模板。

```yaml
    - title: 项目名称
      desc: 一句话介绍
      url: https://roowe.github.io/项目路径/
```

先在本地预览确认卡片和链接，再提交更改。

## 确认 Pages 部署

推送到 `master` 会自动运行 [Deploy Oink to GitHub Pages](https://github.com/roowe/roowe.github.io/actions/workflows/pages.yaml)。找到对应提交的运行记录，确认 `build` 和 `deploy` 都成功，再打开 [线上首页](https://roowe.github.io/) 确认新卡片出现，并点击链接验证目标页面。

Pages 发布 Hugo 生成的 `public/`，线上首页来自 `public/index.html`。
