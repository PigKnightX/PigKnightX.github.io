# LEI's Blog

这是 LEI 的个人技术博客，基于 [Jekyll](https://jekyllrb.com/) 和 [Chirpy](https://github.com/cotes2020/jekyll-theme-chirpy) 构建。内容涵盖 JavaScript、前端开发、iOS 与 React Native 混合开发系列、读书笔记和日常思考。

## 本地运行

需要 Ruby（3.3）、Bundler 和 Node.js（22）：

```bash
bundle install
npm ci
bash tools/run.sh
```

`tools/run.sh` 会启动带 live-reload 的本地服务，也可以直接运行 `bundle exec jekyll serve`。启动后访问 <http://127.0.0.1:4000> 查看站点。

## 构建前端资源

修改 `_javascript/` 或 `_sass/` 后，需要重新构建静态资源并提交生成的产物：

```bash
npm run build:js   # Rollup 打包 _javascript/ -> assets/js/dist/
npm run build:css  # PurgeCSS 生成 _sass/vendors/_bootstrap.scss
```

也可以运行 `npm run build` 一次性完成两项构建。

## 常用检查

```bash
npm test
JEKYLL_ENV=production bundle exec jekyll build
bundle exec htmlproofer _site --disable-external --ignore-urls '/^http:\/\/127.0.0.1/,/^http:\/\/0.0.0.0/,/^http:\/\/localhost/'
```

也可以运行 `bash tools/test.sh` 执行生产环境构建和 `htmlproofer` 检查。

## 内容与协作约定

- 文章放在 `_posts/`，导航页放在 `_tabs/`。
- Front matter 格式、写作风格和提交前校验见 [AGENTS.md](AGENTS.md)。
- 推送到 `master` 或 `main` 分支后，GitHub Actions 会运行前端校验、站点构建和 `htmlproofer`，通过后发布到 GitHub Pages。
