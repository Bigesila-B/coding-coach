# Coding Coach · 编程陪练

Coding Coach 是一款让你边写代码边学编程的 Codex 技能。完成开发任务后，它会用一张小图讲清这次改动中的一个知识点，帮你在下一次遇到类似问题时知道从哪儿下手。

Coding Coach is a Codex skill that helps you learn as you code. After a task, it uses a small diagram to explain one idea from the code change and shows where you can use it again.

**简体中文** · [Read the full guide in English](./README.en.md)

## 看看效果

> **你**　给记事本加个自动保存。打字停一秒再存，别每敲一个字就保存。

**Codex 的回复示例**

已加上自动保存。连续输入「我喜欢吃苹果」，只要中间每次停顿都不到一秒，就会在最后一个字打完一秒后保存一次。

```text
刚打出「我」，开始等一秒
├─ 还没等够，又打了「喜」 → 从「喜」重新等一秒
└─ 等满一秒，没再打字     → 保存当前草稿
```

这叫**防抖**。搜索框也能用同样的办法，等你打完一串字再搜索。

<details>
<summary>如果你追问「那一直打字会怎样？」</summary>

如果只靠上面这条规则，连续打字十分钟都没停够一秒，草稿就会一直等着。可以再定一个上限，比如每隔 30 秒，只要还有没保存的改动就存一次。

这里的 30 秒是一个可选方案，实际要看你能接受丢多少刚写的内容。
</details>

## 安装

需要 Codex 和 Git。用 PowerShell、Bash 或 Zsh 运行下面这行，把技能放进个人技能目录。

```sh
git clone https://github.com/Bigesila-B/coding-coach.git "$HOME/.agents/skills/coding-coach"
```

打开新的 Codex 对话，输入 `$coding-coach` 就能点名使用。想让它在各个项目里都主动陪练，可以把下面这段**追加**到个人 [`~/.codex/AGENTS.md`](https://learn.chatgpt.com/docs/agent-configuration/agents-md)，保留原有内容。文件不存在时可以新建。

> 编程开发、排错和重构时默认使用个人技能 `coding-coach`（`~/.agents/skills/coding-coach/SKILL.md`）。先完成任务，再结合实际改动用中文小图讲清一个值得学的知识点。简单修改、没有合适知识点或用户说“这次不用教我”时跳过教学。

再开一个新对话，试试直接说「帮我写个函数，标签重复时只留第一次出现的，别打乱顺序」。如果没有出现小图，先在技能列表里确认能找到 `coding-coach`，再检查项目自己的指令。参见 [Codex 技能文档](https://learn.chatgpt.com/docs/build-skills)。

## 工作原理

```mermaid
flowchart TD
    A["个人 AGENTS.md 或手动点名"] --> B["Codex 读取 SKILL.md"]
    B --> C["完成开发和验证，先交代结果"]
    C --> D{"本次有值得讲的改动吗？"}
    D -->|"没有，或用户要求跳过"| E["直接结束"]
    D -->|"有"| F["对照实际代码，选一个知识点"]
    F --> G["中文小图展示变化，再说技术名称"]
    G --> H["用户追问时换例子或深入一层"]
```

[教学规则](./SKILL.md)决定何时讲、怎么讲。[界面配置](./agents/openai.yaml)提供技能名称和简介。小图直接画在聊天里，无需额外安装绘图工具。

| 你可以直接说 | 陪练会怎么做 |
| --- | --- |
| 「没看懂」 | 换个更小的例子，逐步画出变化。 |
| 「这个我会」 | 跳过已经熟悉的内容。 |
| 「带我看看是哪行代码」 | 挑出关键的一两行，用刚才的例子解释。 |
| 「这次不用教我」 | 只完成这次任务。 |

偶尔会有一道可以跳过的小练习。直接提下一个需求就行。技能只根据当前对话调整难度，不建立学习档案，也不改变 Codex 本身的聊天记录设置。

## 更新与移除

如果是按上面的命令安装的，运行 `git -C "$HOME/.agents/skills/coding-coach" pull --ff-only` 即可更新。停用自动陪练时，移除自己追加的那条规则。要完全卸载，再将 `coding-coach` 文件夹移出个人技能目录，然后新开对话。

## 许可证

[MIT](./LICENSE)
