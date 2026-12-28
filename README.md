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
- 风格：卡片风格不统一是刻意的要求，不要求统一画风。
- 内容：图片内容专注于这个词本身的知识点。具体讲哪些、怎么呈现，按这个词来定，不要套固定栏目。
- 参考：先看词条 `.md` 里这个词的内容，再决定图上讲什么。`.md` 只是参考，不要整段照搬，也不要另起一套、几乎不看 `.md`。
- 重点：单词、发音、词义说明是基本信息，打开图片后要一眼能看到。已完成的卡片风格可以不同，但这三项几乎都具备，不要忽略。

### 参考示例

下面 10 张是从已完成的卡片里随机抽出的，用来学习参考程度和内容取舍。不要照搬其中某一张的布局。

- `nestle.webp`
- `purity.webp`
- `experience.webp`
- `engage.webp`
- `nomination.webp`
- `body.webp`
- `university.webp`
- `situation.webp`
- `calf.webp`
- `celestial.webp`
