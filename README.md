<details name="lang">
<summary><kbd>English</kbd></summary>

# Tutorial videos on agent development and FDE

This is a Chinese tutorial video series I started in November 2026. The voiceover and the text on screen are in Chinese, and the voiceover is my own voice, cloned with ElevenLabs.

If a clip plays without sound, click the speaker icon on the player.

https://github.com/user-attachments/assets/85493bc2-f37d-4431-8277-e396ec4ebbe6

A clip from Episode 1 (1 min 19 s) showing what Claude Code actually sends to the model after you type a single sentence. The clip turns on an official Claude Code switch that saves every request as a file, and every log on screen comes from a real run. The sentence typed in is 14 characters including punctuation, while the first request sent to the model is 42,381 characters: two thirds are descriptions of 11 tools, and the sentence itself is 0.03%.

- **For newcomers**, from building an agent prototype to delivering it on site for a client (FDE).
- **Topics draw on 100 research reports**: real job requirements, real interview questions, top university courses.
- **First drafts of 6 episodes done** (3 hours).
- **An agent with no context plays a beginner**, follows each script and flags stuck points for revision.

## How an episode is made: an agent with no context tests each script first

```mermaid
---
config:
  flowchart:
    wrappingWidth: 300
---
flowchart TB
  subgraph S1["Script"]
    direction LR
    A["List learning<br>objectives"] --> B["Fable writes<br>the script"] --> C["Opus with no context<br>plays a beginner,<br>follows the script<br>and reports stuck points"] --> D["Fable decides<br>what to change<br>and revises"] --> E["Gemini reviews<br>the script and polishes<br>the voiceover"]
  end
  subgraph S2["Visuals and final cut"]
    direction LR
    F["Opus codes the visuals"] --> G["Gemini checks the visuals"] --> H["I watch and give feedback"]
  end
  S1 --> S2
```

In the early draft of Episode 1, right after explaining that a model keeps no memory and receives the entire conversation again on every turn, the script moved straight into prompt caching. Reading the draft as a beginner, the agent with no context took this to mean the model actually remembers earlier messages and flagged the passage as a severe issue. The script was then revised to explain caching before moving on. The updated script clarifies that the server on the model side keeps the processed opening portion for a few minutes to save computation time and cost, while the full conversation is still sent on every turn, which is separate from whether the model remembers past messages.

The second stuck point in Episode 1 came from a naming clash: two of the tools that come with Claude Code are named Agent and Workflow, matching the agent and workflow concepts taught in the same episode. Following the script as a beginner, the agent with no context could not tell whether the names appearing on screen referred to those tools or to the concepts being taught. The script was then updated to make the distinction explicit. In the revised version, the voiceover states directly that those two are tool names, and small text on screen spells this out too.

## How to answer when a client asks if the AI will make things up

https://github.com/user-attachments/assets/cc02056b-1bb5-4ad3-ab20-6c6cecdaa675

Another clip from Episode 1 (1 min 38 s). Throughout the series, the client is a fictional home appliance company, and the course builds an AI customer support assistant for it. This clip shows how to answer when the client asks whether it will make things up: the answer is yes, so three measures back it up. Every answer cites its source, down to which manual and which item. Phase one is only for support staff, who review each AI draft before sending it to a customer, keeping a human in the loop. Every exchange is logged, the assistant is tested repeatedly on a set of real questions before launch, and spot checks continue regularly after launch. The clip also uses the real 2024 Air Canada chatbot case to explain why keeping a human in the loop needs such care.

## Topics come from 100 research reports, with real work ahead of interview questions

- **The 100 research reports cover several kinds of material**: job postings and interview questions from China and overseas, Stanford and Harvard courses on agents, papers, open source projects and reports checking the external facts mentioned in Episode 1. A later group of reports was researched for the FDE part.
- **Real work comes ahead of interview questions**: before each script is written, a list of learning objectives sets out what learners should be able to do and answer by the end of the episode. Items come from real tasks and incidents at work as well as real interview questions. Both interviews and practical skills matter to me, with slightly more weight on practical skills, so items from real work come first.
- **Every item is written as a concrete scenario**: who said what to you or what went wrong, what you need to do and deliver, and what the other person is likely to ask next.
- **Material on using AI comes only from the past six months**: this covers AI technology, tools, practices and market trends, because model and agent capabilities change quickly, and a lot of advice from before then was formed when they were weaker. Material on dealing with people that holds up without AI has no such time limit.

## What I decide myself

- **I set the quality bar**: professionals in the field should see these as tutorials they would recommend to the interns and newcomers they mentor.
- **I decide how the models split the work and who checks whom**: roles are assigned by difficulty. One rule I hold firm on is that a single AI must never write code, run code and also teach, so each AI sticks to its own job.
- **After watching the first version of Episode 1, I pointed out it lacked interactive exercises**: Episode 1 now ends each section with a short question for viewers to try answering first.
- **The intro and outro music comes from my other project**: the finished intro and outro use classical music played by [AI Pianist](https://github.com/MoonMere/ai-pianist). They will go onto every episode once the whole series is done, and I will pick the pieces one by one then.

## First drafts of 6 episodes are done, and FDE research is under way

The first drafts of 6 episodes cover agent development, starting from how an agent works, moving through building a minimal agent with AI and opening it up to look inside, then covering testing, improvements and calculating costs, and ending with writing acceptance checklists and tests before handover and verifying work without reading code. Forward deployed engineering (FDE) is one of the main tracks of the series and is currently in the research stage. The full series will be released publicly once finished, and this page shares two clips from Episode 1 in the meantime.

</details>

<details name="lang" open>
<summary><kbd>中文</kbd></summary>

# Agent 开发与 FDE 教学视频

这是我从 2026 年 11 月开始做的一套中文教学视频，画面上的字和旁白都是中文，旁白是用 ElevenLabs 克隆的我自己的声音。

播放时如果没有声音，点一下播放器上的喇叭图标。

https://github.com/user-attachments/assets/85493bc2-f37d-4431-8277-e396ec4ebbe6

第 1 集片段（1 分 19 秒），展示在 Claude Code 里输入一句话后，背后到底发给了模型什么。片中打开了 Claude Code 的一个官方开关，把每次发给模型的内容另存成文件，画面上的记录都是真跑出来的。输入的一句话连标点 14 个字符，首次发给模型的有 42,381 个字符，其中三分之二是 11 样工具的说明，输入的那句只占 0.03%。

- **面向新人**，从 Agent 原型搭建讲到客户现场交付（FDE）。
- **选题依据 100 份调研报告**（真实招聘要求、面试真题、名校课程）。
- **已完成 6 集初版**，共 3 小时。
- **每集由无上下文 Agent 模拟初学者按稿实操**，按卡点反馈改稿。

## 一集是怎么做出来的：讲稿写完，先让无上下文 Agent 照稿试做一遍

```mermaid
---
config:
  flowchart:
    wrappingWidth: 300
---
flowchart TB
  subgraph S1["讲稿"]
    direction LR
    A["列学习目标"] --> B["Fable 写讲稿"] --> C["无上下文的 Opus<br>扮初学者照稿试做<br>报卡点"] --> D["Fable 判过改稿"] --> E["Gemini 通读<br>和润色旁白"]
  end
  subgraph S2["画面和成片"]
    direction LR
    F["Opus 写代码做画面"] --> G["Gemini 查画面"] --> H["我看片提意见"]
  end
  S1 --> S2
```

第 1 集初稿刚讲完模型不记事、每一轮都会把前面的对话完整重发一遍，紧接着就讲提示词缓存（prompt caching）。扮演初学者的无上下文 Agent 照稿试做到这里时，误以为模型其实记得前面说过的话，把这一处标成了严重卡点。稿子随后改成先把缓存讲清楚，再往下讲。改完的稿子说明，缓存是模型那边的服务器把已处理过的开头一大截保留几分钟，省下重算的时间和费用，每次仍会把整段对话原样发过去，这与模型记不记事是两回事。

第 1 集里报出的另一个卡点来自撞名：Claude Code 自带的工具里，有两样就叫 Agent 和 Workflow，跟这一集要讲的 Agent 和 workflow 同名。扮演初学者的无上下文 Agent 读到这里时，分不清画面里出现的是工具的名字，还是课程要讲的那两个概念。这一处随后在旁白和画面上一起改了：旁白直接说明这两个是工具的名字，画面上的小字也写明。

## 客户问「它会不会乱说」怎么答

https://github.com/user-attachments/assets/cc02056b-1bb5-4ad3-ab20-6c6cecdaa675

这段也出自第 1 集（1 分 38 秒）。整套课拿一家虚构的家电公司当客户，从头到尾讲给它做的 AI 客服助手。这一段讲客户问「它会不会乱说」时怎么答：直接答会，再用三件事兜底。第一，每句回答都带出处，标明出自哪份说明书的哪一条。第二，头一期只给客服用，AI 写完由客服看过再发给顾客，中间留人把关（human in the loop）。第三，每次问答都留记录，上线前拿一批真问题反复测试，上线后定期抽查。片中还用 2024 年加拿大航空聊天机器人的真实案例，讲为什么留人把关必须这么小心。

## 选题来自 100 份调研，工作里的真事排在面试题前面

- **100 份调研报告分这几类**：国内外的招聘启事和面试题，斯坦福和哈佛讲 Agent 的课程，论文，开源项目，还有核对第 1 集讲到的外部真实情况的报告。后面一部分报告是给 FDE 部分查的。
- **工作里真要办的事排在面试题前面**：每集写讲稿前先列一份学习目标清单，写明看完要办得成的事和答得上的题。题目来自工作里真要办的活、真出过的事，以及面试里真问过的题。面试和实际能力培养我都会抓好，但重心稍微偏向实际能力培养，所以工作里来的排在面试题前面。
- **每道题都写成具体场面**：写明谁对你说了什么或者出了什么事，你要做什么、交出什么，以及对方多半会接着问什么。
- **讲 AI 怎么用的资料只用近半年**：涉及 AI 技术、工具、做法和行情的资料只采纳近半年的，因为模型和 Agent 的能力变化很快，半年以前的经验很多是在它们还弱的时候攒下的。不带 AI 也成立、跟人打交道的资料不受这个时间限制。

## 这套课里，我负责定什么

- **这套视频要达到的水平由我来定**：让专业的人看了也觉得，这是会推荐给他们带的实习生、新生的教学视频。
- **几个 AI 怎么分工、谁检查谁，由我来定**：分工按难度来。我定的规矩里有一条，绝对不能让一个 AI 既写代码、跑代码又负责教学，必须专事专做。
- **看完第 1 集第一版，我提出缺少互动练习**：现在的第 1 集每讲完一块，都会出一道小题，让看的人先自己答。
- **片头片尾的配乐来自我另一个项目**：片头片尾已经做好，配的是 [AI 钢琴家](https://github.com/MoonMere/ai-pianist) 弹的古典乐，等整套视频做完再接到每一集上，到时候用哪几首由我一首一首挑。

## 已完成 6 集 Agent 开发初版，FDE 部分正在调研

已完成的 6 集初版讲的是 Agent 开发，从 Agent 是怎么干活的讲起，接着带着 AI 做出一个最小的 Agent 并拆开看，再讲测试、改进和算成本，最后讲交出去以前怎么写验收清单和测试、不读代码怎么验收。客户现场交付（FDE）是整套课的主线之一，目前正在做资料调研。整套视频做完后再公开发布，这一页先放第 1 集里的两个片段。

</details>
