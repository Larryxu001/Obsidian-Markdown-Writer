# Obsidian Markdown Writer

一个 Claude skill：把想法、提纲或初稿写成一篇 Obsidian 笔记，配合 [Post Publish](https://github.com/Larryxu001/post-publish) 插件，就能连同图片写进公众号、X 文章、知乎、小红书、微博、今日头条、掘金、Substack、币安广场的草稿。

A Claude skill that turns an idea, outline or draft into an Obsidian note ready to be sent, pictures included, to platform drafts with the [Post Publish](https://github.com/Larryxu001/post-publish) plugin.

## 它会做什么

- **润色**：在你最新的版本上改，保留语气、观点和图片顺序；默认另存为「标题（发布版）.md」，不覆盖原稿。
- **从想法写**：先提纲再成文，只在缺关键事实时提问。
- **不编造**：经历、数字、价格只用你给的或可查的；缺的地方标「【待补充】」。
- **格式对插件友好**：标题放在属性 `title`，图片放进笔记旁的文件夹，遵守各平台字数和图片数限制。
- **自带检查**：`scripts/check-note.mjs` 检查图片能否找到、标题是否超长（只读，不改文件）。

## 安装

**Claude Code**：把整个文件夹放到 `~/.claude/skills/obsidian-markdown-writer/`。

```bash
git clone https://github.com/Larryxu001/Obsidian-Markdown-Writer ~/.claude/skills/obsidian-markdown-writer
```

**Claude 应用**：在 Settings → Capabilities → Skills 上传这个文件夹的 zip。

装好后直接说「帮我润色这篇」或「根据这个想法写一篇公众号文章」即可，不用记命令。检查脚本需要 Node.js 18 以上。

## 许可

MIT
