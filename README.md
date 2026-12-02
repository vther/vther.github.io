# vther.github.io

圣巢英语冒险 · Hollow Knight English Adventure

- 站点地址：<https://vther.github.io/>
- 托管方式：GitHub Pages，`master` 分支根目录
- 源码/素材：`D:\Code\LearningEnglish`（本仓库只是**发布产物**，不含构建脚本）

## 目录结构

| 路径 | 内容 |
| --- | --- |
| `index.html` | 主站 · 30 个入门词 |
| `assets/art/*.webp`、`assets/art/hero.jpg` | 31 张卡片图 / 首屏大图 |
| `assets/audio/*.mp3` | 30 段英音（点击 ♫ 才下载） |
| `v2/index.html` | 小学词库 V2 · 504 词 |
| `v2/assets/photo/*` | 375 张图（275 张实拍 + 69 个 emoji SVG + 30 张圣巢截图） |
| `v2/assets/audio/*` | 534 段音频（504 段 m4a + 30 段 mp3 彩蛋） |
| `.nojekyll` | 关掉 Jekyll，按原样发布 |

## 为什么资源是拆开的

2026-12 做过一次拆包。原来是两个自包含 HTML：

| | 拆包前 | 拆包后 |
| --- | --- | --- |
| 主站 | 1.63MB 单文件，首屏 **9.0s** | HTML 55KB + 按需加载，首屏 **0.76s** |
| `/v2/` | 7.04MB 单文件，首屏 **39.5s** | HTML 188KB + 按需加载，首屏 **1.5s** |

（390×844 手机视口，限速 1.5Mbps 实测）

原来 97% 的体积是内联 base64 图片和音频，必须整包下完解析完才出第一屏；现在图片/音频都是外链，
卡片图先显示一个 SVG 占位（每张图带自己的平均色），`IntersectionObserver` 提前 400px 才去取真图。
`/v2/` 原来虽然写了 `loading="lazy"`，但 `src` 是 data URI，所以完全无效。

单文件版仍保留在 `D:\Code\LearningEnglish\resources\`（`..._adventure_v6.html`、`primary_english_v2.html`），
用于"微信发文件 / 双击离线打开"，不再部署到线上。

发音来源：29 个词用有道词典英音，`map` 用美音（英音只有 48kHz WAV，太大）；`/v2/` 的 504 段为 m4a。

## 如何更新

```powershell
cd D:\Code\LearningEnglish
python work\build_split.py        # 主站   -> deploy/site/
python work\build_split_v2.py     # /v2/   -> deploy/site/v2/

# 拷贝发布产物（注意别拷 _headers，那是给 Cloudflare Pages 用的）
Copy-Item deploy\site\index.html      site\index.html      -Force
Copy-Item deploy\site\assets          site\assets          -Recurse -Force
Copy-Item deploy\site\v2\index.html   site\v2\index.html   -Force
Copy-Item deploy\site\v2\assets       site\v2\assets       -Recurse -Force

cd site
git add -A
git commit -m "Update site"
git push origin master
```

推送后约 1 分钟内 GitHub Pages 自动重建，可用下面这句看状态：

```powershell
gh api repos/vther/vther.github.io/pages/builds/latest
```

推送需要凭据。本机已登录 GitHub CLI（账号 `vther`），执行一次下面这句，之后 `git push` 就不会再要求输入 token：

```powershell
gh auth setup-git
```

## 旧站备份

2017 年的 Hexo 博客已被替换，完整内容保存在标签 `legacy-hexo-2017`（提交 `41fe479`）中：

```powershell
git clone --branch legacy-hexo-2017 https://github.com/vther/vther.github.io.git vther-pages-old
```
