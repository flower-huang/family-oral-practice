# 亲子英语陪练 Skill 3.0

跟孩子说英语时，「吃完了吗」明明会说，换成「牙刷完了吗」又要想半天。我练了一年亲子英语，攒下的句子越来越多，晚上复习的那几句，第二天却未必有机会用。

后来我开始练一个能换场景用的问法。晚饭后问 **Have you finished your dinner?**，刷牙时就能接着问 **Have you finished brushing your teeth?**

![把 Have you finished …? 用在吃饭、刷牙和喝奶三个场景](docs/images/one-pattern.png)

这个 Skill 是一套给 AI 的练习规则和一份空白学习档案。它会从对话里挑出值得反复练的句型，每次换一个情境让你开口，再看看你在下次聊天时能不能自然用上。

[下载分享版 ZIP](https://github.com/flower-huang/family-oral-practice/archive/refs/heads/main.zip) · [在 SkillHub 查看](https://skillhub.cn/skills/user_5af6d209/family-oral-practice) · [配套微信小程序](https://github.com/flower-huang/personal-corpus)

## 第一次练，先试一道题

下载 ZIP，解压后用能读写本地文件的 AI 工具打开包含 `AGENTS.md` 的文件夹。把下面这段话发给 AI，就可以从自带的三个候选句型中先练一个。

```text
请先阅读当前目录的 AGENTS.md。把 P-003 加入学习，开始今天的练习。
每次只给我一道题，等我回答后再反馈，把进度保存在这个文件夹里。
```

P-003 练的是「做完一件事，就可以做另一件事」。假设孩子想玩积木，你想让她先收好蜡笔。试着用英语跟她说，再展开看一种说法。

<details>
<summary>看看可以怎么说</summary>

You can play with the blocks after you put your crayons away.

换个场景再试一次。孩子想听故事，你想让她先刷牙，这次你会怎么说？

</details>

中途有事就告诉 AI「先停一下」，下次打开同一个文件夹说「继续练习」。下面是一轮练习的示例，题目和数量会随自己的进度变化。

![AI 先介绍今天练习的句型，再给出一道洗澡时的英文情境题](docs/images/daily-practice.png)

## 复盘一段对话

把一小段录音转写贴给 AI，并告诉它哪句话当时没说出来。可以先用这段虚构对话试试。

```text
请帮我复盘这段亲子对话。
孩子说 “Can I play a little longer?”
我说 “OK. 再玩五分钟就去洗澡。”
我当时不知道后半句怎么用英语说。请帮我挑出下次还能用的说法。
```

复盘会告诉你最近练的句型有没有用上，挑出最值得改的一两处，区分适合做闪卡的词和适合跟读的整句，再推荐能换场景用的句型。真实对话复盘还会附一段角色提示词，复制给语音 AI，就能让它扮演孩子再练一遍。

没有录音也能练。把语音模拟报告里的场景和双方原话发给 AI，说「帮我复盘这场模拟」。如果就在当前对话里模拟，结束后可以直接请它复盘。

## 什么时候算练会了？

- 你确认后，候选句型才会加入练习。同时最多练 5 个，每周最多新加 5 个。说「给我看完整候选」就能自己挑。
- 同一个句型，在 3 场不同练习里独立造句正确，再在 2 场不同的真实或模拟对话中自然用对，就会退出日常练习。同一场里连答三题也只算一场。
- 已掌握的句型后来又说错了，下次会换个场景再考一次。

## 想在手机上复习？

句型可以一直在这里练。想随手刷单词、听示范或循环跟读，可以另外部署[我的英语语料库](https://github.com/flower-huang/personal-corpus)。

复盘后说「把刚才的闪卡和跟读分别生成 JSON」。把闪卡数组粘贴到小程序的「添加闪卡 → 批量录入」，把跟读数组粘贴到「添加句子 → 批量录入」。每批最多 50 条，复制时保留最外层的方括号。详见[导入格式和示例](learning/batch-import.md)。

## 选择 AI 工具和保存进度

推荐用能读写本地文件夹的 AI 工具，进度会自动保存：

- **Codex 或其他本地 AI 工具**：直接打开这个文件夹。
- **腾讯 WorkBuddy**：新建任务，把工作目录选为这个文件夹（[目录说明](https://www.tencentcloud.com/zh/document/product/1316/84504)）。
- **豆包工作（任务模式）**：点「新工作任务」→ 运行环境选「本地电脑」→ 在输入框下方「项目」里通过本地文件夹创建项目（[介绍](https://www.feishu.cn/content/article/7677519271848610746) · [添加步骤](https://www.qipou.com/22621.html)）。
- **只能聊天的网页 AI**：也能用。先把 `AGENTS.md`、`learning/review.md` 和 `learning/patterns.md` 发给它，聊完把 AI 给出的更新内容存回本地即可。

> 首次用新工具或开新对话时，如果 AI 没自动读项目规则，先发这一句：
>
> `请先阅读当前目录的 AGENTS.md，按里面的规则带我练习或复盘，并把进度更新回本地文件。`

请用解压出来的个人副本练习，给 AI 的材料先去掉姓名等私人信息。练习会改写档案和进度文件，也可能保存部分原话。请把练过的文件夹留在自己手里，分享时用上方的空白版 ZIP。

<details>
<summary>查看文件夹结构</summary>

- [SKILL.md](SKILL.md) 是支持 Skill 的工具读取的入口。
- [AGENTS.md](AGENTS.md)：给 AI 看的详细规则（怎么出题、怎么复盘、怎么记进度）
- [learning/profile.md](learning/profile.md)：你的学习目标、基础和练习偏好
- [learning/review.md](learning/review.md)：正在练的句型、当前进度和下次安排
- [learning/patterns.md](learning/patterns.md)：所有通用句型清单（在练、候选、已掌握）
- [learning/scenes.md](learning/scenes.md)：按生活场景整理的表达目录，初始为空
- `learning/history/` 与 `records/`：开始使用后按需建立。
- [learning/batch-import.md](learning/batch-import.md)：小程序闪卡和跟读的 JSON 导入格式

</details>
