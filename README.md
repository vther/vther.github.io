# vther.github.io

圣巢英语冒险 · Hollow Knight English Adventure（离线单页版）。

- 站点地址：<https://vther.github.io/>
- 入口文件：`index.html`（单文件，图片与 30 段单词发音音频均以内嵌 base64 打包，无需任何外部依赖，可直接双击离线打开）
- 托管方式：GitHub Pages，`master` 分支根目录

## 发音音频

`index.html` 由 `resources/hollow_knight_english_adventure_v6.html` 生成：在 v5 的基础上内嵌了 30 个单词的发音 mp3，点击 ♫ 直接播放音频，不再依赖浏览器语音合成（微信内置浏览器没有 TTS，所以 v5 在微信里点了没声音）。

音频来源（混合）：
- 29 个词用有道词典的**英音**录音（`type=1`）
- `map` 的英音有道只提供 WAV（48kHz、106KB），换成**美音** mp3（`type=2`，9.8KB）；格式与体积更稳

生成脚本（都在 `work/` 下，可重复执行）：
- `make_mixed.py` → 汇总 30 段音频到 `work/audio_mixed/`
- `build_v6.py` → v5 + 音频 → `resources/..._v6.html`

## 如何更新

```powershell
# 1) 用新版本覆盖 index.html
Copy-Item D:\Code\LearningEnglish\resources\hollow_knight_english_adventure_v6.html D:\Code\LearningEnglish\site\index.html -Force

# 2) 提交并推送
cd D:\Code\LearningEnglish\site
git add -A
git commit -m "Update site"
git push origin master
```

推送需要凭据。本机已登录 GitHub CLI（账号 `vther`），执行一次下面这句，之后 `git push` 就不会再要求输入 token：

```powershell
gh auth setup-git
```

推送后约 1 分钟内 GitHub Pages 会自动重新构建（可用 `gh api repos/vther/vther.github.io/pages/builds/latest` 查看状态）。

## 旧站备份

2017 年的 Hexo 博客已被替换，完整内容保存在标签 `legacy-hexo-2017`（提交 `41fe479`）中：

```powershell
git clone --branch legacy-hexo-2017 https://github.com/vther/vther.github.io.git vther-pages-old
```
