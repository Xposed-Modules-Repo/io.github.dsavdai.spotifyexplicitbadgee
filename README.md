# Spotify 英文 E 标 (LSPosed 模块)

将 **Spotify (com.spotify.music) 中文界面**中的「儿童不宜」角标替换为英文界面的方形 **E** 标（Explicit badge），解决播放页标签被压扁、列表页中文标签过宽的问题。

## 特性

- **无侵入、无硬编码混淆类名**：使用传统 Xposed API 82，跨版本兼容主流 LSPosed 分支。
- **自适应上下文尺寸**：播放页（Now Playing）保持约 15–16dp 清晰方形标，专辑/歌单等列表页自动缩小至约 11.5–12.5dp，与歌手文字高度协调。
- **防误伤 & 防复用污染**：
  - 仅替换资源包为 com.spotify.music、资源名含 explicit 且内容精确为「儿童不宜」的角标，不误改普通歌名或长句子。
  - 通过 View Tag 保存并还原原始样式，避免 RecyclerView 复用污染其他文本。
- **多层兼容**：覆盖 Resources、TextView（含 AppCompatTextView.setTextFuture）、ReplacementSpan / ImageSpan 与 ImageView 角标。

## 安装与使用

1. 安装 Release 中提供的 APK。
2. 打开 **LSPosed 管理器**，启用 **Spotify 英文 E 标**。
3. 勾选作用域：**Spotify (com.spotify.music)**（已通过 xposedscope 预设）。
4. 强行停止并重新打开 Spotify 即可生效。

## 源码与反馈

- 源码仓库：https://github.com/dsavdai/SpotifyExplicitBadgeE
- 如某页面未生效，可在 LSPosed 日志中筛选 SpotifyExplicitE 查看排查信息。