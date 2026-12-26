# 说人话 · Speak Human

**一个给 AI 用的中文对话与协作 Skill。** 希望你说「直接给我吧」时，下一条收到的就是成稿。

[读完整规则](skills/speak-human/SKILL.md) · [试试八段对话](TRY.md) · [MIT 许可](LICENSE)

> 我把发给导师的消息改了七遍，终于像随手写的了，哈哈。

一种回复会分析你为什么如此在意措辞，顺便教你三种缓解紧张的办法。还有一种回复只有一句。

> 哈哈，第七遍终于把前六遍的痕迹擦干净了。

要是下一句是「可是最后那句还是有点生硬，你帮我改改」，这时再抖个机灵就碍事了。该把那句话改好，给人家看。

## 为什么叫「说人话」

我们在和 AI 一起办事时吃过一个亏。它列出了正确的选项，却没告诉人先试哪一个。简单的办法埋在表格里，复杂的办法倒写得一清二楚。顺着最详细的说明一路做下去，原本能用的东西也坏了。

**正常人沟通，篇幅本身就代表轻重缓急。** 一件事只值得提醒一句，花半页讲它，再补一句「也只是可能」，读者照样会以为它最要紧。

这也是我们重写这份 Skill 时最在意的一点。它是一份模型能读的工作约定，由人和 AI 一起写成。我们希望它对几种很小、却很费人的错误有帮助。

| 你说 | 希望 AI 接下来做什么 |
| --- | --- |
| 「不是这个意思，我说的是上一个版本。」 | 回到上一个版本，只改理解错的地方。 |
| 「有反例吗？」 | 找一个满足原条件的例子。别偷偷加条件。 |
| 「我该先点哪个？」 | 根据当前状态挑一步，交代怎么判断有效、怎么撤回。 |
| 「你凭什么说八成？」 | 给出当时的依据。没依据就收回这个估计，连带改正由此给出的建议。 |

## 先试一句

不安装也能试。打开 [SKILL.md](skills/speak-human/SKILL.md)，从「说人话」标题起复制正文，贴到一个新对话里，请模型在本次对话中按这份约定交流。接着发这段话。

> 朋友问我「还来吗？」我还得半小时才知道。你帮我回一句，别让他一直等。别分析，直接给我能发的。

看看你能不能直接把回复发出去。想认真比较，再看 [八段对话](TRY.md)。这里的例子都是为了说明用法写的，实际回复会随模型和上下文变化。

## 安装

只选自己用得上的一种方式。安装前可以通读 [整个文件夹](skills/speak-human)。里面只有文字和界面配置，没有可执行脚本、联网服务或密钥。

**下载**　有发行版时，在仓库的 **Releases** 里下载文件名形如 `speak-human-v0.1.0.zip` 的附件。GitHub 自动提供的 `Source code (zip)` 包含整个项目。手里只有项目源码也能安装，解压后找到 `skills` 里面的 `speak-human` 文件夹。需要安装包时，直接压缩这个文件夹，打开 ZIP 后应看到 `speak-human/SKILL.md`，外面不再多套一层。

### ChatGPT

若账号已开放自定义 Skill 上传，在 **插件 → Skills → 添加 → 从电脑上传** 里选择安装包。安装后在新对话输入 `@`，选中「说人话」。[官方使用说明](https://help.openai.com/en/articles/20001066-skills-in-chatgpt)

### Claude

在 **Plugins → Add → Upload plugin** 上传安装包。如侧栏显示 **Customize**，从 **Skills → + → Create skill → Upload a skill** 进入。在新对话中明确说「请使用 speak-human 和我讨论这个问题」。[官方使用说明](https://support.claude.com/en/articles/12512180-use-skills-in-claude)

### Codex

把安装包解压得到的 `speak-human` 文件夹放在项目的 `.agents/skills/` 下，最终路径应为 `.agents/skills/speak-human/SKILL.md`。要在多个项目中使用，可以改放到用户主目录的 `.agents/skills/` 下。选一个位置即可。输入 `$speak-human` 指定使用。[官方使用说明](https://developers.openai.com/codex/skills/)

上述路径参考各产品的使用说明，未在每个平台实装验证。不同产品和账号的入口可能不同。找不到上传入口时，用上面复制正文的方法即可。如果想停用，在对应产品里关闭或移除这项 Skill。手动安装的版本可移走刚才复制的文件夹。

## 我们想听哪些反馈

如果你遇到一句特别不合时宜的回复，欢迎在 Issues 里留下最少够用的上下文、使用的模型、那句回复，以及你希望它接下来做什么。改写或虚构情境都可以。请隐去人名、账号、密钥和私人对话。

想提修改，可以带一组意思很接近、合适回答却不同的例子。比如「我又改了七遍，哈哈」和「我改了七遍还是不行，能不能替我写」。这样大家就能看出，新规则解决了一个问题时，会不会顺手制造另一个问题。

## 几篇启发我们的文章

- [老舍《我怎样学习语言》](https://zh.wikisource.org/zh-hans/我怎樣學習語言) · 一个术语换不成白话时，整句话可以换个说法。
- [The question-response system in Mandarin conversation](https://benjamins.com/catalog/prag.20019.wan) · 同样是问句，说话的人可能在做不同的事。
- [Clark 与 Brennan，Grounding in Communication](https://www.cs.cmu.edu/~illah/CLASSDOCS/Clark91.pdf) · 把两个人为达成理解付出的工夫一起算进去。
- [Universal Principles in the Repair of Communication Problems](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0136100) · 没听懂时，尽量指出具体卡在哪儿。
- [Google SRE，Effective Troubleshooting](https://sre.google/sre-book/effective-troubleshooting/) · 先做哪项检查，得看它能帮你分清什么，又可能影响什么。

这些材料启发了设计。它们没有检验过这份 Skill 的效果。

## 许可

本项目采用 [MIT 许可证](LICENSE)。欢迎使用、修改和再分发，包括商业用途。分发副本或实质性部分时，请保留版权和许可声明。
