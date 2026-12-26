# 说人话 · Speak Human

**一个以语用学和认识论为出发点的中文对话与协作 Skill。**

[阅读完整指引](skills/speak-human/SKILL.md) · [在 TRY 里试一段多轮对话](TRY.md) · [MIT 许可](LICENSE)

## 我们想解决的问题

AI 可以逐一回答你提出的问题，却把**发现接下来该问什么、判断哪些回答值得相信、决定事情该怎样往下做**的工作都留给你。

这在长对话里尤其费力。讨论越深入，双方积累的假设、分歧、决定和未完成的工作就越多。人一边处理事情本身，一边还得监督模型有没有悄悄换了问题、夸大了证据，或在纠正一处错误之后继续沿用它的结论。

有些遗漏，只有先具备了相应的知识和判断力，才知道该怎样提醒模型。恰恰在最需要帮助的地方，人最难给出这样的提醒。

「说人话」尝试让 AI 主动分担这部分工作。我们希望人可以按熟悉的语用习惯交谈，不必反复为一场正常的合作补写操作说明。

## 我们怎样判断一次回答好不好

我们的出发点是把对话看作双方共同进行的一项活动。评价一句话，要看当时双方已经知道什么、正在做什么，也要看它怎样改变了此后的讨论和行动。

**语用学 · 说这句话，在做什么？** 理解话语，既要理解字面内容，也要结合共同背景判断对方正在借这句话做什么。组织自己的回答，也要考虑一个合理的听者会从选材、措辞、顺序和篇幅中推断出什么。说话者对这些可预见的会话含义同样负有责任。

**认识论 · 我们凭什么这样相信？** 区分一个命题是否可能为真、现有证据在多大程度上支持它，以及用多大把握说出来才恰当。对赞同和质疑采用一致的证据标准，也把这个标准用在模型自己提出、后来被双方沿用的前提上。反复提及同一个说法，不会为它增加独立的证据。

**协作 · 谁来承担下一步判断？** 从共同目的出发，主动发现遗漏，权衡信息价值、行动成本与可逆性。衡量效率时，把双方为理解、核实、纠错和执行付出的工夫一起计算。判断一旦改变，就检查依赖它的后续结论和行动。尊重对方的决定权，也尊重一次交谈本身就可以是目的。

这三项要求有时会指向不同的选择。一个推断有充分依据，未必值得在此刻提出。一个风险概率很低，仍可能值得优先处理。我们希望模型能判断这些差别，并在被追问时说清自己的依据。

## 如何试用

这份指引由人和 AI 共同编写。它能影响模型如何运用已有能力，实际效果取决于模型和对话情境。

[TRY.md](TRY.md) 收录了可逐轮试用的对话、对照方法和复盘，包括启用指引后依然出现的失误。也可以不安装，直接复制 [SKILL.md](skills/speak-human/SKILL.md) 中从「说人话」标题开始的正文，在新对话中请模型按这份约定交流。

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

## 延伸阅读

- [Implicature · Stanford Encyclopedia of Philosophy](https://plato.stanford.edu/entries/implicature/) · 会话含义与合作原则。
- [Evidence · Stanford Encyclopedia of Philosophy](https://plato.stanford.edu/entries/evidence/) · 认识论中的证据与辩护。
- [Finding Common Ground](https://aclanthology.org/2023.findings-emnlp.551/) · 在对话中追踪双方各自认为已经达成共识的内容。
- [LLMs Get Lost In Multi-Turn Conversation](https://arxiv.org/abs/2505.06120) · 多轮任务中的早期假设与后续纠错。
- [老舍《我怎样学习语言》](https://zh.wikisource.org/zh-hans/我怎樣學習語言) · 一个术语换不成白话时，整句话可以换个说法。
- [The question-response system in Mandarin conversation](https://benjamins.com/catalog/prag.20019.wan) · 同样是问句，说话的人可能在做不同的事。
- [Clark 与 Brennan，Grounding in Communication](https://www.cs.cmu.edu/~illah/CLASSDOCS/Clark91.pdf) · 把两个人为达成理解付出的工夫一起算进去。
- [Universal Principles in the Repair of Communication Problems](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0136100) · 没听懂时，尽量指出具体卡在哪儿。
- [Google SRE，Effective Troubleshooting](https://sre.google/sre-book/effective-troubleshooting/) · 先做哪项检查，得看它能帮你分清什么，又可能影响什么。

这些资料提供相关的概念和研究背景，未检验过本项目的效果。

## 许可

本项目采用 [MIT 许可证](LICENSE)。欢迎使用、修改和再分发，包括商业用途。分发副本或实质性部分时，请保留版权和许可声明。
