# en-words

英语单词词库。每个单词一篇 `.md`，有教学卡片的再配一张同名 `.webp`。

推荐结合 [TNotes.en-notes](https://tnotesjs.github.io/TNotes.en-notes/) 一起看。词库练习、单词列表和跟打入口都在那边。

## 结合 TNotes

下面 5 篇是 `TNotes.en-notes` 里的词库笔记。列表用 TNotes 的 `WordList` 组件展示，方便按章记单词、看卡片、跳到本仓库的词条。

1. [COCA20000词（1-5000）](https://tnotesjs.github.io/TNotes.en-notes/notes/12)
2. [COCA20000词（5001-10000）](https://tnotesjs.github.io/TNotes.en-notes/notes/13)
3. [NGSL 2818](https://tnotesjs.github.io/TNotes.en-notes/notes/11)
4. [CET-4](https://tnotesjs.github.io/TNotes.en-notes/notes/10)
5. [CET-6](https://tnotesjs.github.io/TNotes.en-notes/notes/5)

跟打练习见 [QWERTY Learner](https://tnotesjs.github.io/TNotes.en-notes/notes/4)。`WordList` 的用法见 [WordList](https://tnotesjs.github.io/TNotes.en-notes/notes/14)。

## 项目结构

词条和卡片都放在仓库根目录，也就是同一级目录。卡片文件名和单词保持一致。

```text
README.md
abandon.md
abandon.webp
a.md
a.webp
```

- `单词.md`：词条正文，包含发音、词义、记忆、同根词、近义词等。
- `单词.webp`：教学卡片。不是每个词都有卡片。
- 有卡片的词条，正文开头引用同名图片，例如 `![](./abandon.webp)`。
- 有卡片的词条，图片下方要加单独一行的 `---`。单词卡片默认是第一页。
- 词条里可以用单独一行的 `---` 分页。`WordList` 详情面板遇到 `---` 就默认分页。

文件名用小写。空格写成 `_`，连字符保留。

## 图片规范

单词卡片统一按下面的标准制作。之后如果有新的生图需求，也按这个标准走。

- 位置：和对应的 `单词.md` 放在同一级目录
- 名称：和单词保持一致，例如 `abandon.md` 对应 `abandon.webp`
- 格式：WebP
- 比例：3:4
- 尺寸：`1080×1440`
- 体积：建议大约 100–200K，允许上下波动。尺寸固定、体积落在这个范围附近时，清晰度通常够用。
