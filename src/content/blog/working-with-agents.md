---
title: "How I Work with AI Agents"
summary: "Why I let an agent keep track of deadlines, what I still have to know to do research, and how we plan to use agents on our student fieldwork team."
date: 2026-12-20
tags: ["Tutorial", "AI Agents", "中文 / English"]
tutorial:
  zhTitle: "我怎么用 AI Agent"
  zhSummary: "我怎么让 agent 帮我记事，做研究时哪些判断得自己做，以及我们打算怎么在实践支队里用 agent。"
  cover: "/blog/working-with-agents/campus.webp"
---

<h2 id="attention" class="pair">
<span class="chapter-number">01</span>
<span lang="zh-CN">我希望花在记事上的注意力是零</span>
<span lang="en">I’d like to stop keeping track of things in my head</span>
</h2>

<p id="next-week" class="pair">
<span lang="zh-CN">假设下周有二三十件事要做，我多半记不全。比较烦的是，今天明明一件都不用做，我还得时不时琢磨一下自己是不是忘了什么。</span>
<span lang="en">Suppose I have twenty or thirty things to do next week. I doubt I could name them all. What bothers me is that even if none of them needs doing today, I’ll still catch myself wondering what I’ve forgotten.</span>
</p>

<p id="stationary" class="pair">
<span lang="zh-CN">我习惯把 attention 画成一张二维的图。横轴是时间，纵轴是同一时刻我能分配的精力。假设一共有十分精力，光是记着下周有哪几个会要开、手上还有几个 due、上次有什么问题没想完，就得用掉几分。我管这部分叫 <strong>stationary attention</strong>。</span>
<span lang="en">I like to draw attention in two dimensions. Time runs across the page. At any given moment, I have, say, ten units of attention to divide up. Just keeping track of next week’s meetings, a few deadlines and a problem I meant to come back to takes up a few of those units. I call that slice <strong>stationary attention</strong>.</span>
</p>

<figure id="attention-budget">
<a class="diagram" href="/blog/working-with-agents/attention-budget.svg"><img src="/blog/working-with-agents/attention-budget.svg" width="720" height="334" alt="A continuous strip of pending thoughts takes up part of the attention available during work, exercise and a break." lang="en" loading="lazy" /></a>
<figcaption class="pair"><span lang="zh-CN"><b>图 1</b>换件事做，最上面那一条还在。</span>
<span lang="en"><b>Fig. 1</b>The hatched strip stays put even as I switch activities.</span></figcaption>
</figure>

<p id="thinking" class="pair">
<span lang="zh-CN">干活的时候，我希望能把剩下的精力全用在手头这件事上。骑车、健身大概只用得着其中的 30%，另外 70% 我就可以想别的。完全放空的时候，想什么都行。</span>
<span lang="en">When I’m working, I want to give whatever attention I have left to the problem at hand. Riding a bike or working out might take only 30% of what’s left, leaving the other 70% free for whatever’s on my mind. On a break, I can think about anything I like.</span>
</p>

<figure id="attention-split">
<a class="diagram" href="/blog/working-with-agents/attention-split.svg"><img src="/blog/working-with-agents/attention-split.svg" width="720" height="290" alt="Of the remaining attention, focused work uses all for the task, exercise might use 30 percent with 70 percent for other thoughts, and a break leaves it free to wander." lang="en" loading="lazy" /></a>
<figcaption class="pair"><span lang="zh-CN"><b>图 2</b>这里把剩下的精力算作 100%。比例是我随手估的。</span>
<span lang="en"><b>Fig. 2</b>Each bar represents the attention left over. The percentages are rough guesses.</span></figcaption>
</figure>

<p id="ideas" class="pair">
<span lang="zh-CN">我有不少 idea 就是骑车的时候想出来的。<strong>我当然希望骑车的时候能想点别的，但我不希望想的是下周还有几个 due。</strong></span>
<span lang="en">A lot of my ideas come to me on my bike. I like having that room to think. <strong>I’d hate to spend it counting how many deadlines I have next week.</strong></span>
</p>

<p id="events" class="pair">
<span lang="zh-CN">所以我收到通知就随手转给 personal agent。开会的时间、地点加进 Calendar，有 due 就设个 Reminder。要是开会之前还得准备点东西，我就顺便告诉它，提前多久提醒我准备什么。</span>
<span lang="en">So as soon as a notice comes in, I forward it to my personal agent. The time and place of a meeting go on my calendar. A deadline gets a reminder. If I need to prepare for a meeting, I also tell the agent what to remind me to do and how far in advance.</span>
</p>

<p id="project-notes" class="pair">
<span lang="zh-CN">记 idea 的时候我会多说一句。因为手上同时在做好几个 project，我得先告诉它这个想法跟哪个 project 有关，再把想法说一遍，让它记下来就行。我只是突然有了个 idea，又没打算现在就开始干活。</span>
<span lang="en">Ideas take a little more care. I usually have several projects going at once, so I name the project first, then talk through whatever just occurred to me and ask the agent to write it down. Having an idea doesn’t mean I want to start working on it right now.</span>
</p>

<figure id="capture">
<a class="diagram" href="/blog/working-with-agents/capture.svg"><img src="/blog/working-with-agents/capture.svg" width="720" height="338" alt="An event goes to the calendar, a deadline to a reminder with a preparation note, and a new idea to the relevant project through a personal agent." lang="en" loading="lazy" /></a>
<figcaption class="pair"><span lang="zh-CN"><b>图 3</b>等到开会的时候才提醒我准备，那就晚了。</span>
<span lang="en"><b>Fig. 3</b>By the time the meeting starts, it’s too late to remind me to prepare.</span></figcaption>
</figure>

<p id="voice" class="pair">
<span lang="zh-CN">我用 Instinct 做 personal agent。语音输入用的是 Typeless，主要因为用惯了。换成别的输入法也行，识别得准就好。要是说完还得逐字检查、改错，那记个事儿也太费劲了。</span>
<span lang="en">I use Instinct as my personal agent and Typeless for dictation. I’ve been using Typeless for a while, but I’d be happy with any dictation app that gets the words right. If I have to proofread every sentence, even jotting down a thought becomes a chore.</span>
</p>

<h2 id="work" class="pair">
<span class="chapter-number">02</span>
<span lang="zh-CN">你怎么知道 agent 做得好不好？</span>
<span lang="en">How do you judge an agent’s work?</span>
</h2>

<p id="defense" class="pair">
<span lang="zh-CN">看完别人的答辩，你觉得人家这套 PPT 做得比自己的好多了。好在哪儿？要是现在让你回去改自己的 PPT，你会改什么？</span>
<span lang="en">You’ve probably sat through someone else’s project defense and thought, “Their slides are so much better than mine.” What made them better? What would you change about your own slides?</span>
</p>

<p id="criteria" class="pair">
<span lang="zh-CN">能看出两套 PPT 有差距，和能回答这两个问题，是两回事。换我来做，我得先想清楚自己打算怎么讲这场答辩，才知道别人的 PPT 哪儿值得学，自己的又该怎么改。写 report 也一样。</span>
<span lang="en">I think a lot of us can spot the better deck but struggle with those two questions. I have to think through how I’d give the talk myself before I can see why the speaker made those choices and what I’d change in my own slides. I run into the same problem with reports.</span>
</p>

<p id="instructions" class="pair">
<span lang="zh-CN">我觉得现在的 agent 已经过了一个坎。先不讨论模型压根不肯干的情况。碰到它没做好，我会先想一下，<strong>那条我觉得理所当然的原则，我到底有没有告诉过它？</strong></span>
<span lang="en">I think today’s agents have crossed a threshold. Unless a model has refused the task outright, the first thing I ask myself when it does a poor job is <strong>“Did I ever tell it about the rule I took for granted?”</strong></span>
</p>

<p id="constraints" class="pair">
<span lang="zh-CN">如果我连别人的 PPT 好在哪儿都讲不出来，这条原则自然也就没法写进 context。有些要求一旦讲清楚了，甚至可以直接在 environment 里加约束。</span>
<span lang="en">If I can’t explain what I liked about those slides, I can hardly put that information into the agent’s context. Once I can articulate a requirement, I can sometimes go a step further and enforce it in the working environment.</span>
</p>

<p id="research-engineering" class="pair">
<span lang="zh-CN">做 research 和 engineering，我一般会把自己的思路从头到尾讲一遍。当初看到了什么机会，打算解决什么问题，具体怎么做。一件事有好几种做法时，我也会讲我觉得哪种实现更优雅，怎么做效率更高。这个 agent 平时在哪儿容易出问题，我就在那儿多交代几句。</span>
<span lang="en">For research and engineering, I usually walk the agent through my thinking. What opportunity do I see, why is it worth pursuing, and how would I go about it? I also have preferences about what makes an implementation elegant and how to work efficiently. Once I’ve worked with an agent for a while, I know where it tends to need more guidance.</span>
</p>

<p id="review" class="pair">
<span lang="zh-CN">交代完就丢给它自己干一阵，回头我再来验收。能自动验收的就自动验收。</span>
<span lang="en">I give it all of that up front, leave it to work on its own for a while, then come back to review the result. I automate whatever checks I can.</span>
</p>

<figure id="work-review">
<a class="diagram" href="/blog/working-with-agents/work-review.svg"><img src="/blog/working-with-agents/work-review.svg" width="720" height="316" alt="Four questions about giving a talk, evaluating a report, spotting a research opportunity and judging an implementation." lang="en" loading="lazy" /></a>
<figcaption class="pair"><span lang="zh-CN"><b>图 4</b>做研究和做工程时，最后两行往往得一起看。</span>
<span lang="en"><b>Fig. 4</b>In research and engineering, I usually think through the last two rows together.</span></figcaption>
</figure>

<p id="taste" class="pair">
<span lang="zh-CN">那如果你自己都不知道什么是好的工程，什么是优雅的实现，你凭什么指望一个 agent 能做出来？</span>
<span lang="en">If you don’t know what good engineering looks like, or what makes an implementation elegant, why would you expect an agent to figure it out?</span>
</p>

<p id="exception" class="pair">
<span lang="zh-CN">当然，有时候它还真能。</span>
<span lang="en">Well, sometimes it does.</span>
</p>

<p id="experts" class="pair">
<span lang="zh-CN">你不懂，训模型的人可能找过懂的人。我的直觉是，如果基模厂商恰好找了一批专家，专门针对你这个场景调过模型，那你什么都不教它，大概也能拿到这批专家的平均水平。</span>
<span lang="en">You might know very little about the task, but the people who trained the model may have hired someone who knows quite a bit. My hunch is that if a lab brought in a group of experts to tune a model for your particular use case, you might get roughly the average performance of that group without offering much guidance yourself.</span>
</p>

<p id="ood" class="pair">
<span lang="zh-CN">但越是前沿的研究，做过这件事的人就越少。碰上模型没怎么见过的任务（out of distribution，OOD），就得靠你自己的 taste 了。我觉得拿这种任务试模型也挺好。哪个听话，哪个有自己的想法，各自擅长干什么，这时候反倒容易看出来。</span>
<span lang="en">The further you push into a research problem, though, the fewer people have done the work before. On tasks that are unfamiliar to the model, often called out-of-distribution (OOD) tasks, your own taste matters a great deal. I like trying different models on these problems. It’s easier to tell which ones follow instructions closely, which go their own way, and what each is good at.</span>
</p>

<p id="questions" class="pair">
<span lang="zh-CN">这也影响我怎么选题。假如我想研究一件事，随便拿个模型一试，它已经做得很好了，我会怀疑模型厂商内部是不是早就有大量类似的数据了。那我倾向于先把这件事当成一个常规任务。</span>
<span lang="en">That also affects how I choose research problems. If I try an off-the-shelf model on a task I want to study and it already does very well, I start to wonder how much similar data the lab might have had. I’m inclined to treat the task itself as routine for now.</span>
</p>

<p id="failure" class="pair">
<span lang="zh-CN">我更感兴趣的是，<strong>它还有什么做不了？有没有哪件事它做得特别差？为什么？</strong>搞清楚这个“为什么”，本身就可能是个很好的研究问题，或者工程问题。</span>
<span lang="en">I’m much more interested in a few follow-up questions. <strong>What can’t the model do yet? Where does it do particularly badly, and why?</strong> Figuring out why could be a research or engineering problem in its own right.</span>
</p>

<h2 id="team" class="pair">
<span class="chapter-number">03</span>
<span lang="zh-CN">我们打算在实践支队里怎么用 agent</span>
<span lang="en">How we plan to use agents on our fieldwork team</span>
</h2>

<p id="follow-up" class="pair">
<span lang="zh-CN">假设我给 A、B、C 各分了一件事。过两天，我还得记着提醒 A、提醒 B、提醒 C。明明是三个人的 TODO，怎么我还得再记一遍？</span>
<span lang="en">Say I give A, B and C a task each. A couple of days later I have to remember to remind A, then B, then C. How did three other people’s to-do lists end up back in my head?</span>
</p>

<p id="task-list" class="pair">
<span lang="zh-CN">这就是前面说的 stationary attention。所以在这次实践支队里，我想让 agent 定期去看大家的 TODO，谁的事情还没做完，就直接去提醒谁。</span>
<span lang="en">That’s stationary attention again. For our upcoming fieldwork, I’d like an agent to check the team’s to-do list periodically and remind the people who still have something outstanding.</span>
</p>

<p id="channels" class="pair">
<span lang="zh-CN">还有一件事我觉得挺浪费时间。大家已经在群里讨论了半天，各自有什么顾虑也都讲过了。轮到我让 agent 干活，为什么还得由我把刚才那一大段讨论重新讲给它听？</span>
<span lang="en">There’s another thing that bothers me. We’ve just spent ages in a group chat discussing a task. Everyone has laid out their concerns. Why should I have to retell the whole conversation when I ask an agent to do the work?</span>
</p>

<p id="workspace" class="pair">
<span lang="zh-CN">我们打算用类似 Slack 的 public channel 讨论支队的事，文件放进共享的 workspace。两边都对支队成员和 agent 开放。这样哪怕我之前根本没参与讨论，今天刚接到任务，也可以直接让 agent 去翻记录。</span>
<span lang="en">We plan to discuss team business in public channels, much like the ones in Slack, and keep our files in a shared workspace. Team members and agents can read both. Even if I missed the whole discussion, I can ask the agent to catch me up when I take on a task.</span>
</p>

<p id="handoff" class="pair">
<span lang="zh-CN">“我现在要做这件事，你去 IM 和 workspace 里帮我翻一下，之前大家都讨论过什么？有什么是我需要特别注意的？”</span>
<span lang="en">“I’m taking this on now. Can you look through our chats and the workspace? What did people discuss, and what should I watch out for?”</span>
</p>

<p id="photos" class="pair">
<span lang="zh-CN">当天拍的照片也可以直接扔进 workspace，让它自己去分类归档。</span>
<span lang="en">We can also drop the day’s photos into the workspace and have the agent sort and file them.</span>
</p>

<figure id="team-context">
<a class="diagram" href="/blog/working-with-agents/team-context.svg"><img src="/blog/working-with-agents/team-context.svg" width="720" height="340" alt="The team agent can summarize past discussions, follow up on tasks and sort photos using team channels and a shared workspace. Private files stay on each person’s device." lang="en" loading="lazy" /></a>
<figcaption class="pair"><span lang="zh-CN"><b>图 5</b>支队内部共享讨论和材料，涉及个人隐私的数据留在各自的设备上。</span>
<span lang="en"><b>Fig. 5</b>The team shares discussions and files. Personal data stays on each member’s device.</span></figcaption>
</figure>

<p id="claims" class="pair">
<span lang="zh-CN">再说报销。假如支队里每个人都要报销，是不是每个人都得学一遍怎么报销？</span>
<span lang="en">What about expenses? If we all need to file expense claims, do we all have to learn the whole procedure from scratch?</span>
</p>

<p id="skill" class="pair">
<span lang="zh-CN">我觉得像报销、填表这种高频又有规律的事，支队里有一个人搞明白就够了。把具体操作封装成 CLI（命令行工具），再写一个 skill，告诉 agent 什么时候用这个工具、怎么用。</span>
<span lang="en">For things we do often that follow a predictable procedure, like filing claims or filling out forms, I’d like one person to work out the steps. They can build a command-line tool (CLI) to carry them out and write a skill that tells the agent when and how to use the tool.</span>
</p>

<figure id="skill-cli">
<a class="diagram" href="/blog/working-with-agents/skill-cli.svg"><img src="/blog/working-with-agents/skill-cli.svg" width="720" height="230" alt="A team member asks for help filing expenses. The agent reads the shared skill, runs the CLI and fills in the form locally." lang="en" loading="lazy" /></a>
<figcaption class="pair"><span lang="zh-CN"><b>图 6</b>大家可以共用一套报销工具，各自在本地填自己的信息。</span>
<span lang="en"><b>Fig. 6</b>Everyone can use the same tool and fill in their personal details locally.</span></figcaption>
</figure>

<p id="expense-request" class="pair">
<span lang="zh-CN">这么一来，支队里其他人用不着知道这个 CLI 怎么调，甚至用不着知道有这么个 CLI。跟自己的 agent 说一句“你去帮我报销一下”，它自己就会去读 skill、调 CLI。</span>
<span lang="en">Nobody else on the team needs to learn the commands, or even know there’s a CLI. They can just say, “Help me file my expenses.” The agent reads the skill and runs the tool.</span>
</p>
