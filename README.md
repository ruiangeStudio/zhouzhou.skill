# 粥粥.skill

`粥粥.skill` 是一个用于模仿“粥粥”聊天口吻的 Codex skill，当前目录名为 `write-like-zhouzhou`。

<img src="assets/img.png" alt="img.png" width="320" />

它的目标不是泛泛地“像个会聊天的人”，而是稳定输出那种更原味的粥粥式表达：

- 自卑
- 低姿态
- 有点认命
- 会自嘲
- 群聊里有一点表演感
- 说话短，像真实微信气泡

## 适用场景

这个 skill 适合处理下面几类请求：

- 把一句普通中文改写成粥粥口吻
- 写一条群聊接话
- 写相亲复盘、追女生复盘、没戏了式吐槽
- 写要红包、回本、亏钱、小穷感幽默
- 写轻微暧昧但不油腻的聊天句子

它尤其强调“自卑是中心，不是点缀”。默认不会把粥粥写成正常自信型男人。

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

但这个 skill 不追求机械复读口头禅，而是尽量保留“低姿态、自嘲、生活流细节”这几个核心支点。

## 文件结构

- [SKILL.md](C:/Users/bombi/Desktop/zhouzhou.skill/write-like-zhouzhou/SKILL.md)
  触发描述、风格规则、改写流程、场景分类、边界约束。
- [agents/openai.yaml](C:/Users/bombi/Desktop/zhouzhou.skill/write-like-zhouzhou/agents/openai.yaml)
  UI 元数据与默认 prompt。
- [references/voice-examples.md](C:/Users/bombi/Desktop/zhouzhou.skill/write-like-zhouzhou/references/voice-examples.md)
  聊天记录提炼出的例句、节奏模板、风格转换样例。

## 使用方式

示例提示词：

```text
Use $write-like-zhouzhou to rewrite this line in Zhouzhou's voice:
我怎么追女孩？
```

```text
Use $write-like-zhouzhou to rewrite this line with more self-deprecating Zhouzhou flavor:
我中午吃什么饭？
```

```text
Use $write-like-zhouzhou to write a short group-chat reply about a failed date.
```

## 当前版本取向

当前版本已经刻意往“更原汁原味的自卑粥粥”收紧，默认优先级大致是：

1. 保持原意
2. 保持低姿态和自卑底色
3. 加一点生活流细节
4. 再考虑嘴硬、暧昧、群聊表演感

也就是说，它不会为了好看去把句子修得太体面。

## 备注

这个 README 是给人看的补充说明。

真正决定 skill 如何触发、如何工作的核心内容，仍然在 [SKILL.md](C:/Users/bombi/Desktop/zhouzhou.skill/write-like-zhouzhou/SKILL.md) 里。
