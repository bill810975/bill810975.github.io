---
title: "How I work with AI agents"
summary: "How I use a personal agent to keep track of commitments, judge an agent’s work, and plan to run an AI-native student fieldwork team."
date: 2026-12-20
tags: ["Tutorial", "AI Agents", "中文 / English"]
tutorial:
  zhTitle: "我如何使用 AI"
  zhSummary: "我怎么用 personal agent 管理注意力，怎么判断 AI Agent 的工作质量，以及我们打算怎样组织一支 AI-native 的海外实践支队。"
  cover: "/blog/working-with-agents/crane.webp"
---

<p id="coffee-chats" class="pair">
<span lang="zh-CN">我想做这个 tutorial，一个原因是之前约了不少 coffee chat，跟不同年龄段的朋友聊过他们怎么用 AI。大家想用 AI 做的事情各不相同。聊下来我发现，很多没有 AI 背景的朋友在用 AI 的时候，明明觉得不太顺，却说不清楚到底是哪里出了问题。</span>
<span lang="en">I’ve had coffee chats with people of all ages about how they use AI. They wanted to do very different things with it, but I kept hearing a similar concern, especially from friends without a background in AI. When they couldn’t get the results they wanted, they often couldn’t tell what had gone wrong. That was one reason I wanted to put this tutorial together.</span>
</p>

<p id="field-trip" class="pair">
<span lang="zh-CN">另一个原因是，我们马上要带一群姚班的同学去做海外实践。我想跟同学们分享一下我平时怎么用 AI 处理日常的琐事和正事，给大家省些时间。也想借这次机会，试着做一个 AI-native 的团队。既然课都录了，索性整理出来，大家都可以看一看。</span>
<span lang="en">The other was an upcoming overseas field trip we’re leading for a group of Yao Class students. I wanted to show them how I use AI for everyday chores as well as for work. I hoped we could save everyone some time and try running an AI-native team. Once I’d recorded the session, I figured I might as well write it up and share it more widely.</span>
</p>

<blockquote id="principles">
<p class="pair">
<span lang="zh-CN">如果想从这篇文章里学几个使用 AI Agent 的小技巧，那大概会有些失望。</span>
<span lang="en">If you’re hoping to pick up a few tricks for using AI agents, you may be disappointed.</span>
</p>
<p class="pair">
<span lang="zh-CN">我想分享的是自己使用 AI 时遵循的一些基本 principle，当然也都是我的一家之言。</span>
<span lang="en">I want to share some of the principles I follow when I use AI. These are just my own views.</span>
</p>
</blockquote>

<p id="scope" class="pair">
<span lang="zh-CN">有些我自己觉得很好用的 practice，跟我做的 research 关系很大，换个问题未必还适用，所以这里大概就不展开了。</span>
<span lang="en">Some of the practices I’ve found most useful are specific to my research. They may not carry over to other problems, so I’ll leave them out here.</span>
</p>

<h2 id="attention" class="pair">
<span class="chapter-number">01</span>
<span lang="zh-CN">人的注意力机制 &amp; personal agent</span>
<span lang="en">Human attention and personal agents</span>
</h2>

<blockquote id="background">
<p class="pair">
<span lang="zh-CN">Disclaimer：我并非生物领域的专家，这一节的解释和建模仅限于我对自己的剖析。了解自己的注意力如何分配，有助于更好地工作和享受生活。</span>
<span lang="en">I’m no biologist. This is my attempt to model my own attention. Understanding how I divide it up helps me work better and enjoy my time off.</span>
</p>
</blockquote>

<p id="model" class="pair">
<span lang="zh-CN">假设我有十分精力可以分配。要看这十分精力都花在了哪里，可以从<strong>时间</strong>（temporal）和<strong>空间</strong>（spatial）两个维度来考虑。</span>
<span lang="en">Suppose I have ten units of attention to allocate. I think about where they go along two dimensions, <strong>time</strong> and <strong>space</strong>.</span>
</p>

<p id="dimensions" class="pair">
<span lang="zh-CN">下图的横轴是时间。沿着横轴看，我先在工作，接着去骑车，然后休息。空间这个概念稍微抽象一点。把时间固定在某一刻，我的注意力同时分给了哪几件事情，每件事情各占多少？这就是纵轴表示的内容。</span>
<span lang="en">Time is straightforward. Reading across the horizontal axis in Figure 1, I work, go for a bike ride, then rest. Space is a little more abstract. Pick any one moment along that axis. What am I spending those ten units on, and how many go to each activity? That’s what the vertical axis shows.</span>
</p>

<figure id="attention-budget">
<a class="diagram" href="/blog/working-with-agents/attention-budget.svg"><picture><source media="(max-width: 540px)" srcset="/blog/working-with-agents/attention-budget-mobile.svg" width="460" height="326" /><img src="/blog/working-with-agents/attention-budget.svg" width="720" height="382" alt="Stationary attention spans work, cycling and rest. Of the attention left, the current activity takes 100%, 30% and 0% respectively in this illustration." lang="en" loading="lazy" /></picture></a>
</figure>

<p id="stationary" class="pair">
<span lang="zh-CN">不管我在做什么，都可能惦记着明天的安排、手头还没做完的事情。有时候也会反复 recall 过去发生的某件事情，想再好好琢磨一下。手头的事情换了好几轮，惦记的可能还是那几件。我把这部分注意力称为<strong>常驻注意力（stationary attention）</strong>，也就是图里的斜线部分。</span>
<span lang="en">I might be keeping track of tomorrow’s plans and unfinished tasks, or going back over something that happened in the past. I can go from working to cycling to resting and still have the same things on my mind. I call the attention they continue to occupy <strong>stationary attention</strong>, shown by the hatched band in the figure.</span>
</p>

<p id="remaining" class="pair">
<span lang="zh-CN">刨掉常驻注意力，再看剩下的精力怎么分配。图里每一列都把<strong>剩下的这部分精力</strong>当作 100%。</span>
<span lang="en">How do I divide up what’s left? In each column, <strong>the attention left after subtracting stationary attention</strong> counts as 100%.</span>
</p>

<p id="thinking" class="pair">
<span lang="zh-CN">专心工作的时候，我希望能把这部分精力全部投进去。骑车、健身的时候，眼前的动作可能只占三成，剩下七成在想别的事情。彻底放空的时候，剩下的精力就全用来想别的事情了。这里的三成、七成都是我随手估的，只是为了说明这几种情况的区别。</span>
<span lang="en">Ideally, I can devote all of it to my work when I’m concentrating. Cycling or working out might take 30%, leaving 70% for other thoughts. When I’m doing nothing at all, I can spend the full 100% thinking about other things. Those percentages are just rough guesses.</span>
</p>

<p id="multitasking" class="pair">
<span lang="zh-CN">这时候想到的事情，过后如果还一直惦记着，也就占用了常驻注意力。有时我也确实在同时做两件事情，比如一边骑车一边听 podcast。</span>
<span lang="en">Some of those thoughts stay with me and start taking up stationary attention. Sometimes I’m simply doing two things at once, like cycling and listening to a podcast.</span>
</p>

<hr />

<p id="daily-life" class="pair">
<span lang="zh-CN">管理注意力有很多种办法，AI 是其中一种。具体到我自己，最想省下来的是花在记事情上的精力。</span>
<span lang="en">There are many ways to manage attention. AI is one of them. What I most want to save is the effort of keeping track of everything I have to do.</span>
</p>

<p id="remembering" class="pair">
<span lang="zh-CN">忙的时候，光是下周就有十几件，甚至二三十件事情要做。我会时不时地想，“我后面是不是还有什么事情要做？”这么多事情，反复惦记着也未必记得全，有时候还会影响心情。</span>
<span lang="en">When I’m busy, I might already have a dozen things lined up for next week, sometimes twenty or thirty. I keep asking myself, “Wasn’t there something else I was supposed to do?” Even then, I can miss things, and it can put me in a bad mood.</span>
</p>

<p id="assistant" class="pair">
<span lang="zh-CN">我想把<strong>单纯用来记事情的那部分 stationary attention 压得尽可能低，最好趋近于零</strong>。这部分工作当然也可以交给助理来做。不过我用的是 personal agent，现在基本上也已经不用自己记这些事情了。</span>
<span lang="en">I’d like to <strong>bring the share of stationary attention I spend simply remembering things as close to zero as possible.</strong> This is something an assistant can handle. In my case, that assistant is a personal agent. These days I hardly have to keep any of it in my head.</span>
</p>

<p id="tasks" class="pair">
<span lang="zh-CN">我交给 personal agent 的事情大致分为三类。</span>
<span lang="en">I ask my personal agent to remember three kinds of things.</span>
</p>

<div id="events-list" class="pair task-list">
<ol lang="zh-CN">
<li>日程，比如 meeting。</li>
<li>有截止日期的任务，比如要交一个 PPT 或者 report。</li>
<li>突然冒出来的想法。</li>
</ol>
<ol lang="en">
<li>Events, like meetings.</li>
<li>Tasks with deadlines, like submitting slides or a report.</li>
<li>Ideas that come to me unexpectedly.</li>
</ol>
</div>

<p id="events" class="pair">
<span lang="zh-CN">前两类事情，我一般收到通知就直接转给 personal agent。比如下周有个 meeting，我得把那段时间空出来，就让它加到 calendar 里。如果只是到时候有件事情要做，设个 reminder 就够了。要提前多久提醒我、到时候需要做哪些准备，我也会一起告诉它。</span>
<span lang="en">For the first two, I forward the notice to my personal agent as soon as it arrives. If I have a meeting next week, I need to keep that time free, so I ask the agent to put it on my calendar. If I just need a nudge to do something, a reminder will do. I also tell it how far in advance to remind me and what I need to prepare.</span>
</p>

<p id="instinct" class="pair">
<span lang="zh-CN">我现在用的是 Instinct，没有美国手机号可能不太方便用。我觉得国内应该也有不错的替代品。</span>
<span lang="en">I use Instinct. It can be a little inconvenient without a US phone number. I expect there are good alternatives in China.</span>
</p>

<p id="project-notes" class="pair">
<span lang="zh-CN">第三类稍微特殊一点。骑车或者放空的时候，我经常会突然冒出一个 idea。这时候我可能不在电脑前，也可能只是不想为了记一个想法就切回工作状态。如果手头有好几个 project 在同时进行，我就告诉 agent 这个想法属于哪个 project，让它先帮我记下来，回头再提醒我。</span>
<span lang="en">Ideas are a little different. They often come to me on a bike ride or when I’m letting my mind wander. I may be away from my computer, or I may simply not want to switch back into work mode just to jot down a thought. When I have several projects going at once, I tell the agent which project the idea belongs to and ask it to save the thought and remind me later.</span>
</p>

<p id="voice" class="pair">
<span lang="zh-CN">用语音输入法，我能很快记下这些想法，也能把比较复杂的任务描述清楚。对我来说，dictation 得足够准，否则说完还要反复改，就没那么方便了。</span>
<span lang="en">Dictation makes it easy to capture an idea quickly. I also use it to describe more complicated tasks. Accuracy matters to me because having to go back and correct the transcript defeats much of the purpose.</span>
</p>

<p id="dictation" class="pair">
<span lang="zh-CN">国内像字节、微信做的语音输入法，我觉得也都很好。我自己用的是 Typeless，用的比较久，会顺手一点，也就懒得换了。</span>
<span lang="en">I think the voice input tools from ByteDance and WeChat work well, too. I’ve used Typeless for so long that it feels natural, and I haven’t bothered to switch.</span>
</p>

<figure id="capture">
<a class="diagram" href="/blog/working-with-agents/thought.webp"><img src="/blog/working-with-agents/thought.webp" alt="A red thread leaves the current and coils inside a blue arc" lang="en" width="1672" height="941" loading="lazy" decoding="async" /></a>
</figure>

<h2 id="work" class="pair">
<span class="chapter-number">02</span>
<span lang="zh-CN">如何评估 AI Agent 的输出</span>
<span lang="en">How I evaluate an AI agent’s output</span>
</h2>

<blockquote id="practice">
<p class="pair">
<span lang="zh-CN">这里就不具体讲我是怎么用 AI Agent 去干活的了，这个讲起来会非常复杂。并且需要随着新模型的发布，不断去更新其中的一些 know-how，所以现在写的东西大概率也会在两周到一个月之后失效。常用常新，作为一个例子，我大概一个月会花 1500 美元用于各种订阅（欢迎赞助我）并且尽量用满，从而试图理解他们（各个 Frontier Lab 的基模厂商）到底在想什么。</span>
<span lang="en">I won’t go into the details of how I use AI agents for work here. There’s a lot to cover, and I have to update what I know every time a new model comes out. Much of what I could write today would probably be out of date in two weeks to a month. To give you a sense of how I keep up, I spend about $1,500 a month on subscriptions (sponsors welcome!) and try to use each one to its limit. I’m trying to understand what the people building foundation models at the frontier labs have in mind.</span>
</p>
<p class="pair">
<span lang="zh-CN">我非常推荐关注 Humanize（<a href="https://humanfia.ai/">https://humanfia.ai/</a> ） 的一些实践，我认为它提供了很好的使用 Agent 的一些 know-how。我跟Humanize团队的成员也时常有合作和交流。但是他们 PR 比较少，令人惋惜，导致他们在 community 里的影响力并没有如我想象中那么大。</span>
<span lang="en">I highly recommend following <a href="https://humanfia.ai/">Humanize</a>. They share some very practical advice on working with agents. I often collaborate and trade ideas with members of the team. I wish they’d talk more publicly about their work. I think that’s a big reason they’ve had less influence in the community than I’d expected.</span>
</p>
</blockquote>

<p id="work-tasks" class="pair">
<span lang="zh-CN">前面还没讲到我正经干活的时候怎么用 AI。我的工作有一部分是文案，比如做答辩 PPT、写 report，另外还有 research 和 engineering。</span>
<span lang="en">I haven’t yet touched on how I use AI for work. Some of my work involves preparing slides for a defense or writing a report. Then there’s research and engineering.</span>
</p>

<p id="capability" class="pair">
<span lang="zh-CN">我觉得，现在的 agent 在能力上已经过了一个 bar。那为什么有时候还是干不好活儿？一种情况是它不想帮你干活。我用 Anthropic 的模型时，有时候就有这种感觉。</span>
<span lang="en">I think agents have reached a certain level of capability. So why do they sometimes do a poor job? One possibility is that the agent just doesn’t want to do the work. That’s how it sometimes feels when I use Anthropic’s models.</span>
</p>

<p id="context" class="pair">
<span lang="zh-CN">另一种情况是我没给它一个好的 context。比如我觉得这件事情应该按照 A 这个 principle 来做，但我压根儿没告诉它。最后它做得不好，就是我自己的 context management 出了问题。</span>
<span lang="en">Another possibility is that I haven’t given it enough context. Suppose I expect the agent to follow principle A but never tell it so. If it does a poor job, that’s a problem with how I managed the context.</span>
</p>

<p id="environment" class="pair">
<span lang="zh-CN">AI 行业里有很多黑话，我觉得在这里都不太重要。不管是做 PPT、写 report，还是做别的事情，都得管理好 AI 的 context 和它干活的环境。</span>
<span lang="en">I don’t think much of the jargon in AI matters here. Whether I’m making slides, writing a report or doing something else, I need to manage the agent’s context and the environment it works in.</span>
</p>

<p id="defense" class="pair">
<span lang="zh-CN">比如我让 agent 做一份答辩 PPT，我至少得先知道什么样的 PPT 是好的，或者说，<strong>怎样用这份 PPT 做一个好的 presentation</strong>。有了这个前提，我才能评判它做的 PPT 好不好，也才知道怎么给它搭一个好的环境。</span>
<span lang="en">Before I ask an agent to prepare slides for a defense, I need to know what makes a good slide deck. More precisely, <strong>what does it take to give a good presentation with those slides?</strong> Only then can I judge the agent’s work and set up a good environment for it.</span>
</p>

<p id="criteria" class="pair">
<span lang="zh-CN">很多时候，用户能看出 AI 做的 PPT 跟别人做的有差距，却说不清楚差在哪里。写 report 也是这样。两者都有很多具体的 principle，可以写进 context 里去指导 agent，也可以放到环境里去约束它。</span>
<span lang="en">People can often see a gap between the slides an agent made for them and someone else’s slides, yet struggle to say where the difference lies. The same goes for reports. In both cases, I can put specific principles into the agent’s context as guidance or build them into its environment as constraints.</span>
</p>

<figure id="work-review">
<a class="diagram" href="/blog/working-with-agents/crane.webp"><img src="/blog/working-with-agents/crane.webp" alt="The spaces between angular shapes reveal a crane" lang="en" width="1672" height="941" loading="lazy" decoding="async" /></a>
</figure>

<p id="research-engineering" class="pair">
<span lang="zh-CN">research 和 engineering 也是一样。我们发现了什么样的 opportunity，打算做什么，methodology 大概是什么，我认为什么样的工作方式是高效的，这些都得跟 agent 讲清楚。再结合我对这个 agent 干活特点的了解，就能在工作方式上给它更有针对性的指导。</span>
<span lang="en">The same applies to research and engineering. What opportunity have we spotted? What are we trying to do? What methodology do we have in mind? What do I think is an efficient way to work? I explain all of this to the agent. If I know how that particular agent works, I can tailor my guidance to it.</span>
</p>

<p id="review" class="pair">
<span lang="zh-CN">把这些东西一股脑塞给 agent，让它干上一段时间，再来看它干得怎么样。有些工作还可以自动化验收。</span>
<span lang="en">I give the agent all of that in one go, let it work for a while, then come back to see how it did. I automate the checks where I can.</span>
</p>

<p id="judgement" class="pair">
<span lang="zh-CN">这里有一个前提。我自己得能定义什么是好的工作，或者说，什么样的工作算得上 elegant。我跟很多非技术背景的人聊过，发现他们想做一些技术上的事情时，最典型的问题就在这里。</span>
<span lang="en">This assumes I can define good work, or say what makes a solution elegant. When I talk to people from nontechnical backgrounds who want to do technical work, this is where they most often run into trouble.</span>
</p>

<p id="engineering" class="pair">
<span lang="zh-CN"><strong>自己不知道什么是好的工程，什么是优雅的实现，大概率无法指望一个 agent 能做出来。</strong></span>
<span lang="en"><strong>If I can’t tell what good engineering or an elegant implementation looks like, I probably can’t expect an agent to produce one.</strong></span>
</p>

<p id="experts" class="pair">
<span lang="zh-CN">当然，训练模型的人可能找得到懂行的专家。所以我觉得，agent 的产出大概取决于两个因素，<strong>一是用户的水平，二是模型厂商那边专家的水平。</strong></span>
<span lang="en">Of course, the people training the agent may be able to find someone who does know. So I think the quality of an agent’s work depends largely on <strong>the user’s expertise and that of the experts who help train the model.</strong></span>
</p>

<p id="tuning" class="pair">
<span lang="zh-CN">第二种情况比较幸运，基模厂商针对你想用的场景做过特调。我估计，模型在这个场景下的表现大致相当于参与特调的那群专家的平均偏低水平。</span>
<span lang="en">When it comes to the second factor, sometimes you get lucky. The developer has already tuned the model for exactly your task. My guess is that the model’s performance will be a little below the average of the experts involved in tuning it.</span>
</p>

<p id="taste" class="pair">
<span lang="zh-CN">第一种情况，基模厂商没做过这件事情，模型也不知道什么是好的。这时候就得凭自己的 taste，具体地告诉模型自己希望它怎么做。</span>
<span lang="en">The first factor comes into play when the developer hasn’t worked on the task and the model doesn’t know what good work looks like either. Then I have to rely on my own taste and tell the model exactly what I want it to do.</span>
</p>

<p id="ood" class="pair">
<span lang="zh-CN">有的模型擅长处理 out-of-distribution 的问题（也可能是这种模型的 world knowledge 非常大，大到了不会有 OOD 的情况），有的遇到这类问题就做不好。有的模型听话，有的不太听话。有的有自己的想法，有的没有。各自擅长的事情也不一样。碰到一个没怎么经过专家特调的任务，反而更容易摸到模型干活的真实水平。</span>
<span lang="en">Some models handle out-of-distribution problems well. (Or perhaps their world knowledge is so extensive that nothing they encounter is really out of distribution.) Others struggle with them. Some follow instructions more closely than others. Some have ideas of their own. Each has its strengths. I get a better feel for what a model can do on tasks that have seen little expert tuning.</span>
</p>

<p id="quality" class="pair">
<span lang="zh-CN">所以，要么指望别人已经把模型训到了专家的平均水平，要么就得自己能判断什么是好的。</span>
<span lang="en">So either I’m counting on someone having trained the model to perform at the level of an average expert, or I need to be able to judge the work myself.</span>
</p>

<p id="research" class="pair">
<span lang="zh-CN">不幸而又万幸的是，在一些 research 方向上，懂这个问题的专家本来就很少。厂商在这一步大概率也做得比较差，基本上就得靠做 research 的人自己去把握了。当然，这也是 research 不被基模吞噬的机会了。</span>
<span lang="en">In some areas of research, very few experts understand the problem. That cuts both ways. I doubt model developers have done much effective tuning for those problems, so researchers largely have to rely on their own judgment. That’s also what gives this research a chance to stay ahead of what foundation models can already do.</span>
</p>

<p id="general-tasks" class="pair">
<span lang="zh-CN">我最近也观察到，一些美国的模型厂商在数据上下了很多苦功夫，模型在某些很具体的任务上已经做得非常好了。我猜，他们内部可能已经为我想做的这类任务生成了大量数据。这时候我就会把它当成一个 general 的任务。继续沿着这个方向做 research，可能就没太多做头了。</span>
<span lang="en">Lately I’ve seen some US model developers put a lot of work into their data. Their models do remarkably well on certain very specific tasks. My guess is that they’ve already generated a great deal of data internally for tasks like the one I had in mind. I’d treat that as a general task. There might be little research left in that direction.</span>
</p>

<p id="questions" class="pair">
<span lang="zh-CN">除非我发现模型有些事情做不了，或者做得特别差，<strong>而且还找到了一些原因</strong>。那我觉得，这就是一个很好的 research 或者 engineering 问题。</span>
<span lang="en">One exception is when I find something the model can’t do or does particularly badly <strong>and figure out some of the reasons why.</strong> That could make a good research or engineering problem in its own right.</span>
</p>

<h2 id="team" class="pair">
<span class="chapter-number">03</span>
<span lang="zh-CN">计划中的 AI-Native 实践支队</span>
<span lang="en">Plans for an AI-native fieldwork team</span>
</h2>

<p id="plans" class="pair">
<span lang="zh-CN">拿我们这次的海外实践支队举个例子。我们想试试 AI-native 的组织方式。具体到支队里的事情，我的计划大概分为下面几个部分</span>
<span lang="en">Take our upcoming overseas field trip. We’d like to try running an AI-native team. Here’s how I plan to use AI in our day-to-day work.</span>
</p>

<p id="channels" class="pair">
<span lang="zh-CN">第一个是 <strong>IM</strong>，也就是即时通信系统。我们打算采用类似 Slack 的管理方式。用 public channel 有两个好处。</span>
<span lang="en">First, <strong>instant messaging (IM)</strong>. We’re planning to use public channels like those in Slack. That has two advantages.</span>
</p>

<p id="members" class="pair">
<span lang="zh-CN">一是对成员透明。大家都能看到之前是怎么讨论的，通过 minimize 大家拥有的信息差，可以让大家明白我们做各种事情的 motivation 和 chain of thought 是什么。</span>
<span lang="en">First, everyone on the team can see how the discussion unfolded. When people have access to the same information, it’s easier to understand why we’re doing something and how we reached that decision.</span>
</p>

<p id="team-agents" class="pair">
<span lang="zh-CN">二是对 agent 透明。我们希望 agent 能看到所有的对话。之前讨论过什么、有什么 concern，它都知道。再给它指派任务时，就不用重复交代 context 了。</span>
<span lang="en">For another, we want the agents to see the same conversations. When we assign a task, the agent already knows what we discussed and what concerns we had. We don’t have to repeat the context.</span>
</p>

<p id="workspace" class="pair">
<span lang="zh-CN">第二个是 <strong>workspace</strong>。我们希望它对全体成员和所有 agent 都透明。</span>
<span lang="en">Second, we want a <strong>workspace</strong> that every team member and every agent can access.</span>
</p>

<p id="handoff" class="pair">
<span lang="zh-CN">这样，不管谁接手一项任务，都可以直接问 AI，“我接下来要做这件事情，你能不能帮我整理一下之前的 context，看看有哪些事情需要关注？”AI 就去 IM 和 workspace 里找，再一条一条地告诉队员。</span>
<span lang="en">Whoever takes over a task can ask the agent to pull together the context and flag anything that needs attention. It can look through the chat history and the workspace and report back point by point.</span>
</p>

<p id="sharing" class="pair">
<span lang="zh-CN">有了共享的 workspace，大家也不用花那么多时间等别人传文件。谁还有什么 TODO 没做完，可以让 agent 定期检查，提醒一下。</span>
<span lang="en">We’ll spend less time waiting for others to send files. An agent can also check periodically for unfinished tasks and remind whoever is responsible.</span>
</p>

<p id="follow-up" class="pair">
<span lang="zh-CN">这还是前面讲的 <strong>stationary attention</strong> 的问题。我要提醒 A 干什么，提醒 B 干什么，提醒 C 干什么，原来都得自己记着。现在只要跟 agent 说一声，让它定期去提醒。大家各自处理 pop up 到自己面前的事情，就都轻松一些。</span>
<span lang="en">That brings us back to <strong>stationary attention</strong>. I used to have to remember what to remind A about, what to remind B about, and what to remind C about. With an agent, I only need to ask once for regular follow-ups. Everyone can deal with things as they come up.</span>
</p>

<p id="photos" class="pair">
<span lang="zh-CN">再比如，我今天拍了一堆照片，直接扔到 workspace 里，分类、整理和管理都可以交给 AI。</span>
<span lang="en">If I take a lot of photos in a day, I can drop them into the workspace and let the agent sort and organize them.</span>
</p>

<figure id="team-context">
<a class="diagram" href="/blog/working-with-agents/weave.webp"><img src="/blog/working-with-agents/weave.webp" alt="A common red thread passes through interwoven blue bands" lang="en" width="1672" height="941" loading="lazy" decoding="async" /></a>
</figure>

<p id="skill" class="pair">
<span lang="zh-CN">第三个是<strong>封装</strong>。我们把高频、有规律的操作封装成一个 CLI，再配上一个 skill。</span>
<span lang="en">Third, <strong>packaging up recurring tasks</strong>. For frequent tasks that follow a regular procedure, we can build a command-line interface (CLI) and write a skill to go with it.</span>
</p>

<p id="claims" class="pair">
<span lang="zh-CN">比如我跟模型说，“你去帮我报销一下。”它就知道先读报销的 skill，看看怎么报销，再调用相应的 CLI。填各种表格也是一样。</span>
<span lang="en">I can tell the model, “File my expenses for me.” It knows to read the reimbursement skill for instructions, then call the appropriate CLI. The same goes for filling out forms.</span>
</p>

<p id="reuse" class="pair">
<span lang="zh-CN">这里面提效的点是，<strong>一个人把这件事情封装好，支队里所有人就能几乎以 zero effort 完成各自的规定动作。</strong></span>
<span lang="en">This is where we save time. <strong>One person can package the procedure once, and everyone on the team can get their own paperwork done with almost zero effort.</strong></span>
</p>
