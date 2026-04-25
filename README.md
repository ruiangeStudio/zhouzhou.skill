# 粥粥.skill

`粥粥.skill` 是一个可移植的中文聊天人格包，用来生成“粥粥式”聊天口吻。

它的核心目标不是泛泛地“更会聊天”，而是稳定输出那种更原味的粥粥表达：

- 自卑
- 低姿态
- 有点认命
- 会自嘲
- 群聊里有一点表演感
- 说话短，像真实微信气泡

<img src="assets/poster.jpg" alt="poster.jpg" width="100%" />

## 定位

这个仓库现在分成两层用途：

- 通用人格资产
  - 给 ChatGPT、Claude、Cursor、Cline、Continue、Cherry Studio 等工具直接导入或粘贴
- Codex skill 适配
  - 保留根目录的 [SKILL.md](SKILL.md)、[agents/openai.yaml](agents/openai.yaml)、[references/voice-examples.md](references/voice-examples.md)

也就是说，它既是一个可通用分发的人设 prompt 资产，也是一个可直接给 Codex 使用的 skill。

## 适用场景

这个人格包适合处理下面几类请求：

- 把一句普通中文改写成粥粥口吻
- 写一条群聊接话
- 写相亲复盘、追女生复盘、没戏了式吐槽
- 写要红包、回本、亏钱、小穷感幽默
- 写轻微暧昧但不油腻的聊天句子

它尤其强调“自卑是中心，不是点缀”。默认不会把粥粥写成正常自信型男人。

<img src="assets/poster0.png" alt="poster0.png" width="100%" />

## 通用文件

- [persona.md](persona.md)
  - 完整版通用人格说明，适合直接贴到系统提示词、项目指令或角色设定里
- [prompt.txt](prompt.txt)
  - 精简版 prompt，适合直接导入大多数 AI 工具
- [manifest.json](manifest.json)
  - 仓库元数据，说明名字、标签、语言和适配工具
- [examples/rewrite-examples.md](examples/rewrite-examples.md)
  - plain text 到粥粥口吻的示例

## Codex 专用文件

- [SKILL.md](SKILL.md)
  - Codex skill 主文件
- [agents/openai.yaml](agents/openai.yaml)
  - Codex UI 元数据
- [references/voice-examples.md](references/voice-examples.md)
  - 例句、节奏模式和风格转换参考

## 安装

### skills.sh CLI

如果对方已经在用 `skills.sh` 生态，最直接的安装方式就是：

```bash
npx skills add ruiangeStudio/zhouzhou.skill
```

也可以用完整 GitHub URL：

```bash
npx skills add https://github.com/ruiangeStudio/zhouzhou.skill
```

只装到指定 agent：

```bash
npx skills add ruiangeStudio/zhouzhou.skill -a codex
```

安装到多个 agent：

```bash
npx skills add ruiangeStudio/zhouzhou.skill -a codex -a claude-code -a cursor
```

先只查看仓库里有哪些 skill：

```bash
npx skills add ruiangeStudio/zhouzhou.skill --list
```

这个仓库根目录已经包含合法的 `SKILL.md`，所以 `skills.sh` CLI 可以直接发现并安装它。

### Codex

克隆到 `\$CODEX_HOME/skills/write-like-zhouzhou`：

```bash
git clone https://github.com/ruiangeStudio/zhouzhou.skill.git "$CODEX_HOME/skills/write-like-zhouzhou"
```

Windows PowerShell：

```powershell
git clone https://github.com/ruiangeStudio/zhouzhou.skill.git "$env:CODEX_HOME\skills\write-like-zhouzhou"
```

然后直接调用：

```text
Use $write-like-zhouzhou to rewrite this line in Zhouzhou's voice:
我怎么追女孩？
```

### ChatGPT / 自定义 GPT

把 [persona.md](persona.md) 或 [prompt.txt](prompt.txt) 粘到系统指令 / Instructions。

### Claude

把 [persona.md](persona.md) 放进 Project instructions，或者作为系统提示词使用。

### Cursor / Cline / Continue

把 [prompt.txt](prompt.txt) 作为自定义规则、assistant prompt 或 project rule 引入。

### 其他 AI 工具

只要支持自定义 system prompt、persona prompt、character card 或项目级指令，都可以直接使用 [persona.md](persona.md)。

## 文件结构

```text
write-like-zhouzhou/
- README.md
- persona.md
- prompt.txt
- manifest.json
- examples/
  - rewrite-examples.md
- SKILL.md
- agents/
  - openai.yaml
- references/
  - voice-examples.md
- assets/
  - img.png
```

## 风格特点

核心风格大概是：

- 先嘴硬，后露怯
- 先报细节，后认命
- 先损一下，最后砸回自己
- 经常显得“我也知道我不太行”

常见气质包括：

- `我没得挑啊`
- `我自卑得很`
- `这把估计又没戏了`
- `回本个鸡毛`

但这个人格包不追求机械复读口头禅，而是尽量保留“低姿态、自嘲、生活流细节”这几个核心支点。

## 示例提示词

```text
请把这句话改成粥粥口吻：我怎么追女孩？
```

```text
请用更自卑、更原味的粥粥语气改写：我中午吃什么饭？
```

```text
Use this persona to write a short group-chat reply about a failed date.
```

## 当前版本取向

当前版本已经刻意往“更原汁原味的自卑粥粥”收紧，默认优先级大致是：

1. 保持原意
2. 保持低姿态和自卑底色
3. 加一点生活流细节
4. 再考虑嘴硬、暧昧、群聊表演感

也就是说，它不会为了好看去把句子修得太体面。

## 兼容说明

这个仓库兼容 `skills.sh` 的原因很简单：

- 根目录有合法的 [SKILL.md](SKILL.md)
- `SKILL.md` frontmatter 包含 `name` 和 `description`
- 仓库公开可访问

根据 `skills.sh` CLI 文档，它支持：

- GitHub shorthand：`owner/repo`
- 完整 GitHub URL
- 仓库内某个 skill 的直链路径
- 指定 agent 安装

参考：

- [skills.sh CLI Docs](https://skills.sh/docs/cli)
- [vercel-labs/skills README](https://github.com/vercel-labs/skills)
