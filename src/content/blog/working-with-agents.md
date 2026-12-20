---
title: "How I Work with AI Agents"
summary: "What I hand off to an agent, how I decide whether the work is good, and how a student team can share what it learns."
date: 2026-12-20
tags: ["Tutorial", "AI Agents", "中文 / English"]
tutorial:
  zhTitle: "我怎么用 AI Agent"
  zhSummary: "哪些事可以交给 Agent 去记？怎么判断它交回来的工作好不好？一个人摸索出来的做法，怎么让整个支队都用得上？"
  cover: "/blog/working-with-agents/campus.webp"
  coverAlt: "A student cycling across campus with a meeting, a to-do and an idea on his mind."
  chapters:
    - { id: attention, zh: "日常与注意力", en: "Everyday attention" }
    - { id: work, zh: "工作与验收", en: "Judging the work" }
    - { id: team, zh: "实践支队协作", en: "Working as a team" }
---

<p id="opening" class="pair">
<span lang="zh-CN">你骑车去上课，突然想起<strong>明天要开组会，那张图还没改。</strong>到了教室，你又想了一遍。吃午饭的时候，这件事第三次冒出来。图还没改，你倒是已经为它费了三次心。</span>
<span lang="en">You’re cycling to class when a thought pops up. <strong>“I need to fix that plot before tomorrow’s lab meeting.”</strong> You think of it again as you get to class, then a third time over lunch. You’ve spent attention on the plot three times. It still looks exactly the same.</span>
</p>

<p id="motivation" class="pair">
<span lang="zh-CN">之前和不少人喝咖啡，聊到各自用 AI 做的事。大家的需求很不一样，卡住时倒常问同一个问题。结果不满意，下一步该改什么？正好我要带一群姚班同学去做海外实践，就借这个机会把自己平时的做法写下来。</span>
<span lang="en">Over coffee, I’ve talked with people who wanted very different things from AI but kept running into the same question. When the result disappoints you, what do you change next? I’m about to take a group of Yao Class students on an overseas field trip, which gave me a reason to write down how I work.</span>
</p>

<p id="why" class="pair">
<span lang="zh-CN">这里说的 Agent，是能调用工具、替你完成具体操作的 AI 助手。我每天都用它把<strong>想起一件事的时刻</strong>和<strong>动手做这件事的时刻</strong>分开。</span>
<span lang="en">By an agent I mean an AI assistant that can use tools to take action on your behalf. Every day, I use one to separate <strong>the moment I remember something</strong> from <strong>the moment I can act on it</strong>.</span>
</p>

<h2 id="attention" class="pair">
<span class="chapter-number">01</span>
<span lang="zh-CN">有些事，为什么要一直记着？</span>
<span lang="en">Why keep it all in your head?</span>
</h2>

<p id="two-axes" class="pair">
<span lang="zh-CN">我们常常把一天切成几段，上午上课，下午做实验，晚上写报告。这是时间维度（temporal）。但同样是一个小时，有时候我能把全部精力投到实验里，有时候我还惦记着四五件别的事。把时间表排满，解决不了后一个问题。</span>
<span lang="en">We often divide the day into blocks. Class in the morning, experiments in the afternoon, a report at night. That’s the temporal dimension. But in the very same hour I might be absorbed in an experiment or trying to keep four or five other things in mind. A full calendar tells me little about the difference.</span>
</p>

<p id="stationary" class="pair">
<span lang="zh-CN">所以我画了第二根轴，表示<strong>同一时刻的精力怎么分</strong>。假设我能把精力分成十份，其中有一部分始终被占着。明天去哪里、手上还有什么没交、昨天那次讨论里哪一点值得再想想。我把这部分叫作 <strong>stationary attention（常驻注意力）</strong>。这是我给自己这种体验起的名字。</span>
<span lang="en">So I draw a second axis for <strong>how attention is divided at any given moment</strong>. Imagine I have ten units to spend. Some are always spoken for. Where do I need to be tomorrow? What haven’t I turned in? Which part of yesterday’s discussion deserves another look? I call this persistent load <strong>stationary attention</strong>. It’s a term I use for my own experience.</span>
</p>

<figure id="attention-budget">
<a class="diagram" href="/blog/working-with-agents/attention-budget.svg"><img src="/blog/working-with-agents/attention-budget.svg" width="720" height="334" alt="A continuous strip of pending thoughts takes up part of the attention available during work, exercise and a break." lang="en" loading="lazy" /></a>
<figcaption class="pair"><span lang="zh-CN"><b>图 1</b>横向看一天里做了什么，纵向看那一刻还剩多少精力。顶上的斜线带代表一直惦记的事。</span>
<span lang="en"><b>Fig. 1</b>Read across for the day’s activities and down for the attention available at one moment. The hatched strip is what stays on your mind.</span></figcaption>
</figure>

<p id="scenarios" class="pair">
<span lang="zh-CN">剩下的精力怎么用，跟我正在做的事有关。认真干活时，我希望全给眼前的问题。骑车、健身时，脑子可能还在想别的。完全放空时，反倒容易想起上午卡住的地方。</span>
<span lang="en">What happens to the rest depends on the activity. When I’m working intently I want it all on the problem. During a ride or a workout, part of my mind may wander. On a break, I often find myself revisiting the question I got stuck on that morning.</span>
</p>

<figure id="attention-split">
<a class="diagram" href="/blog/working-with-agents/attention-split.svg"><img src="/blog/working-with-agents/attention-split.svg" width="720" height="290" alt="Of the remaining attention, focused work uses all for the task, exercise might use 30 percent with 70 percent for other thoughts, and a break leaves it free to wander." lang="en" loading="lazy" /></a>
<figcaption class="pair"><span lang="zh-CN"><b>图 2</b>这里分的是扣除常驻占用后剩下的注意力。十份精力和 30%／70% 都是示意值。</span>
<span lang="en"><b>Fig. 2</b>Each bar divides the attention left after the persistent load. The 30/70 split and the ten units above are illustrations, not measurements.</span></figcaption>
</figure>

<p id="goal" class="pair">
<span lang="zh-CN">最有意思的是那 70%。我挺喜欢骑车时想到一个新点子，不想把它消灭掉。我想省掉的是<strong>有了主意以后，怕忘掉，只好一直在脑子里重复</strong>的那部分。理想情况下，这部分常驻占用可以降到零。</span>
<span lang="en">The interesting part is that 70%. I like having a new idea on the way to class. What I want to drive toward zero is <strong>the effort of rehearsing it afterward for fear I’ll forget</strong>.</span>
</p>

<h3 id="routing" class="pair">
<span lang="zh-CN">一件事冒出来时，先决定它该去哪儿</span>
<span lang="en">Give each thought a destination</span>
</h3>

<p id="destinations" class="pair">
<span lang="zh-CN">日历、提醒和项目笔记各管一件事。日历留出我要在场的时间，提醒告诉我什么时候该动手，笔记让我下次做这个项目时能接着想。个人 Agent 对我最大的用处，是让我用一句话把事情送到相应的地方。</span>
<span lang="en">A calendar reserves the time I need to be somewhere. A reminder tells me when to start. A project note lets me pick up a thought the next time I work on it. My personal agent lets me put something in the right place with a single sentence.</span>
</p>

<figure id="capture">
<a class="diagram" href="/blog/working-with-agents/capture.svg"><img src="/blog/working-with-agents/capture.svg" width="720" height="338" alt="An event goes to the calendar, a deadline to a reminder with a preparation note, and a new idea to the relevant project through a personal agent." lang="en" loading="lazy" /></a>
<figcaption class="pair"><span lang="zh-CN"><b>图 3</b>一条通知可以同时产生一个日程和一条准备提醒。一个想法则需要项目名，好让将来的你找得到它。</span>
<span lang="en"><b>Fig. 3</b>One announcement can lead to both an event and a preparation reminder. An idea needs a project name so you can find it later.</span></figcaption>
</figure>

<p id="class-project" class="pair">
<span lang="zh-CN">拿一次课程项目答辩举例。假设刚收到通知，周五下午两点答辩，周四晚上八点之前交幻灯片。下面三句话可以分开说，前两句也可以连同通知一起转给 Agent。</span>
<span lang="en">Take a course project as an example. The announcement says the presentation is at 2 pm on Friday and slides are due at 8 pm on Thursday. Try the three requests below separately, or forward the announcement with the first two together.</span>
</p>

<blockquote id="calendar" class="pair example">
<span lang="zh-CN"><strong>日程</strong>　把这周五下午两点的课程答辩加到日历。地点按通知填，把通知原文附在备注里。</span>
<span lang="en"><strong>Event</strong>　Add this Friday’s 2 pm project presentation to my calendar. Use the room in the announcement and include the original message in the notes.</span>
</blockquote>

<blockquote id="deadline" class="pair example">
<span lang="zh-CN"><strong>截止日期</strong>　周四晚上八点交 slides。周三晚上七点提醒我找队友过一遍，周四晚上七点半提醒我确认提交、检查回执。周三的提醒附上我发来的项目目录链接。</span>
<span lang="en"><strong>Deadline</strong>　Slides are due Thursday at 8 pm. Remind me at 7 pm on Wednesday to rehearse with my teammates and at 7:30 pm on Thursday to confirm submission and check the receipt. Include the project folder link in Wednesday’s reminder.</span>
</blockquote>

<blockquote id="idea" class="pair example">
<span lang="zh-CN"><strong>想法</strong>　记到“系统课大作业”的项目笔记里。下一次改答辩稿，试试先放小 batch 下变慢的那张图，再解释原因。先记下来就好。</span>
<span lang="en"><strong>Idea</strong>　Put this in the notes for my systems course project. In the next draft, try opening with the plot where small batches get slower, then explain why. Just save the idea for now.</span>
</blockquote>

<p id="capture-cost" class="pair">
<span lang="zh-CN">我会趁消息刚到就转过去，把“到时候要准备什么”也说清楚。第一次用，打开日历和提醒看一眼，确认时间对了、备注在、提醒真的会响。只有相信它会在合适的时间出现，我才敢把这件事从脑子里放下。</span>
<span lang="en">I forward the message as soon as it comes in, while I still know what I need to prepare. The first time, I open the calendar and reminders, check the time and notes, and test an alert. I can let the task go once I trust it to come back when I need it.</span>
</p>

<p id="voice" class="pair">
<span lang="zh-CN">我自己用 Instinct 做个人助理，用 Typeless 做语音输入。如果你用不了同一套工具，可以试试手边能写入日历、设提醒、分项目记笔记的助手。比如刚健完身，掏出手机说完第三句就能走，没必要打开电脑、找到仓库、把实验重跑一遍。选语音输入法时，我最在意的是说完还得改几个字。</span>
<span lang="en">I use Instinct as my personal assistant and Typeless for dictation. If those tools are unavailable to you, try an assistant that can write calendar entries, set reminders and file notes by project. After a workout, I want to say that third sentence into my phone and leave. Opening my laptop, finding the repo and rerunning the experiment can wait. What I care about in a dictation tool is how much editing I have to do afterward.</span>
</p>

<h2 id="work" class="pair">
<span class="chapter-number">02</span>
<span lang="zh-CN">你怎么知道它做得好不好？</span>
<span lang="en">How do you know the work is good?</span>
</h2>

<p id="review" class="pair">
<span lang="zh-CN">到周三晚上，提醒响了。你打开 Agent 做好的答辩稿，看了两眼，觉得“跟隔壁组比，还是差点意思”。如果这时你只会说“做得更好一点”，第二稿大概率还得靠运气。</span>
<span lang="en">It’s Wednesday evening. Your reminder goes off. You open the slides the agent made and think, “The other team’s deck is still better.” If all you can tell the agent is “make it better,” you’re leaving the second draft to chance.</span>
</p>

<p id="talk" class="pair">
<span lang="zh-CN">我会先把 PPT 合上，问自己一个问题。<strong>答辩结束时，我希望听众能回答什么问题？</strong> 比如，“为什么同一个优化在大 batch 上能加速，在小 batch 上反而变慢？”带着这个问题再看稿子，你可能一下就知道哪里不对了。</span>
<span lang="en">I would close the deck and ask myself one question. <strong>What should someone in the audience be able to answer by the end?</strong> For example, “Why does the same optimization help at large batch sizes and hurt at small ones?” Open the deck with that in mind and the problem may be obvious.</span>
</p>

<p id="difference" class="pair">
<span lang="zh-CN">比如两条曲线被拆到了两页，纵轴的范围还不一样。听众得记住上一页的刻度，才能在脑子里完成比较。现在你可以把不满意的地方说得很具体了。</span>
<span lang="en">Suppose the two curves are on separate slides with different vertical scales. The audience has to remember the previous axis and compare the two plots in their heads. Now you can describe exactly what to change.</span>
</p>

<blockquote id="slide-prompt" class="pair example">
<span lang="zh-CN"><strong>试着这样改稿</strong>　把基线和优化版的延迟画在同一张图上，横轴用 batch size，纵轴用毫秒。标出优化版更慢的实测点。图上能看出的现象写在标题里，原因留到下一页讲。没有实验支持的解释标成假设。</span>
<span lang="en"><strong>Try this revision</strong>　Plot baseline and optimized latency together, with batch size on the horizontal axis and milliseconds on the vertical. Mark the measured points where the optimized version is slower. Put the observation in the title. Save the explanation for the next slide and label any untested explanation as a hypothesis.</span>
</blockquote>

<figure id="compare-plots" class="plot-demo" lang="en">
<fieldset>
<legend>Compare the same data</legend>
<input type="radio" name="plot" id="apart" /><label for="apart">Separate scales</label>
<input type="radio" name="plot" id="together" checked /><label for="together">Shared axes</label>
<a class="diagram separate" href="/blog/working-with-agents/apart.svg"><img loading="lazy" src="/blog/working-with-agents/apart.svg" width="720" height="344" alt="Separate plots of baseline and optimized latency. The scales go up to 16 and 10 milliseconds respectively." /></a>
<a class="diagram shared" href="/blog/working-with-agents/together.svg"><img loading="lazy" src="/blog/working-with-agents/together.svg" width="720" height="344" alt="On shared axes the optimized version is slower for batches of 1 and 2, faster for 4, 8 and 16." /></a>
</fieldset>
<figcaption class="pair"><span lang="zh-CN"><b>试一试</b>切换上面的两种画法。batch size 为 1 时，延迟从 2 ms 增至 3 ms。图中数据是为演示编的。图能展示现象，原因还得靠实验验证。</span>
<span lang="en"><b>Try it</b>Switch between the two views. At batch size 1, latency rises from 2 ms to 3 ms. These numbers are illustrative. The plot shows what changed. It takes an experiment to explain why.</span></figcaption>
</figure>

<p id="principles" class="pair">
<span lang="zh-CN">这里真正有用的判断是，<strong>要让听众比较两组数据，就让他们一眼看出差别</strong>。有了这条原则，换一组数据、换一个题目，你仍然能指导 Agent，也能验收它交回来的东西。</span>
<span lang="en">The judgment that carries over is simple. <strong>If you want people to compare two things, make that comparison visible at a glance.</strong> With that principle you can brief an agent and evaluate the result even when the topic and data change.</span>
</p>

<h3 id="context" class="pair">
<span lang="zh-CN">你知道的事，它知道吗？你能做的事，它做得到吗？</span>
<span lang="en">Does it know what you know? Can it do what you can?</span>
</h3>

<p id="brief" class="pair">
<span lang="zh-CN">在我的经验里，碰到 Agent 接了任务却交不出合格结果，值得先查两件事。<strong>Context（上下文）</strong>里有没有目标、依据和评判标准？<strong>Environment（工作环境）</strong>里有没有它用得上的材料、工具和检查手段？</span>
<span lang="en">When an agent accepts a task and the result disappoints me, I check two things first. Does its <strong>context</strong> include the goal, evidence and criteria I’ll use? Does its <strong>environment</strong> give it the materials, tools and checks it needs?</span>
</p>

<figure id="work-review">
<a class="diagram" href="/blog/working-with-agents/work-review.svg"><img src="/blog/working-with-agents/work-review.svg" width="720" height="345" alt="Slides, reports and engineering each need a goal, working materials and a concrete test, such as comparing curves, tracing a claim or rerunning a benchmark." lang="en" loading="lazy" /></a>
<figcaption class="pair"><span lang="zh-CN"><b>图 4</b>从答辩、报告到工程实现，都可以倒过来想。先确定最后要检查什么，再决定开始时该交给 Agent 什么。</span>
<span lang="en"><b>Fig. 4</b>For slides, reports and engineering, work backward from the review. What you’ll check at the end determines what the agent needs at the start.</span></figcaption>
</figure>

<p id="report" class="pair">
<span lang="zh-CN"><strong>写报告。</strong> 如果我要求“每个性能结论都能追溯到实验”，我就得把实验日志给它，再让它把每张图对应到一份原始记录。验收时我挑一句“在小 batch 下更慢”，顺着图去找，能不能找到同一台机器、同一组输入下的两次测量？</span>
<span lang="en"><strong>For a report,</strong> if I expect every performance claim to be traceable, I need to give the agent the logs and ask it to link each plot to its source. I pick a claim like “slower at small batch sizes” and follow the figure back. Can I find both measurements on the same machine with the same inputs?</span>
</p>

<p id="engineering" class="pair">
<span lang="zh-CN"><strong>做研究或工程。</strong> 我会说清楚看到了什么机会、打算怎么验证、哪些条件必须固定，再给它能运行的基线和测试。比如要查刚才的性能回退，可以先让它只做复现。</span>
<span lang="en"><strong>For research or engineering,</strong> I describe the opportunity, how I want to test it and what must stay fixed. Then I supply a runnable baseline and tests. For that slowdown, I might start with reproduction alone.</span>
</p>

<blockquote id="experiment" class="pair example">
<span lang="zh-CN"><strong>给 Agent 的第一轮任务</strong>　先不要改实现。在同一块 GPU 上，用相同输入和计时方式跑基线与优化版。先对照参考输出检查正确性，再对每个 batch size 重复计时。交回运行命令、原始记录和一张对比图。复现不了就列出差异，先别猜原因。</span>
<span lang="en"><strong>First assignment for the agent</strong>　Leave the implementation alone. Run both versions on the same GPU with the same inputs and timing method. Check correctness against the reference output first, then repeat the timings for each batch size. Return the commands, raw logs and one comparison plot. If you can’t reproduce the slowdown, list the differences before speculating about causes.</span>
</blockquote>

<p id="acceptance" class="pair">
<span lang="zh-CN">这样我可以离开一段时间，让它自己干。输出对不对、数据有没有缺项，能写成检查的就让程序先查。等我回来，我要看的是实验控制得怎么样，以及现有证据到底能支持哪一句话。</span>
<span lang="en">I can now step away. Checks for incorrect outputs or missing measurements can run automatically. When I come back, I want to know whether the comparison was controlled and which claims the evidence actually supports.</span>
</p>

<h3 id="expert" class="pair">
<span lang="zh-CN">如果我自己也不知道什么算好呢？</span>
<span lang="en">What if I don’t know what good looks like either?</span>
</h3>

<p id="taste" class="pair">
<span lang="zh-CN">有时候你什么都没交代，Agent 还是做得挺好。我的理解是，质量标准有两个可能的来源。一个是你自己的判断力（taste），另一个是模型在训练中可能学到的领域专家的判断。常见任务上，第二个来源有时就够用了。</span>
<span lang="en">Sometimes you give almost no guidance and get a good result anyway. I think of quality standards as coming from two places. One is your own judgment, or taste. The other is the judgment the model may have learned from domain experts during training. For a familiar task, the second can sometimes carry you.</span>
</p>

<p id="ood" class="pair">
<span lang="zh-CN">换到很少有人做过的研究问题上，我更愿意自己把标准讲清楚。在这类可能落在训练分布之外的任务上（out of distribution，OOD），我会看它能不能遵守实验约束，能不能主动提出有用的反例。我也会拿一份自己认可的工作和一份不满意的工作并排看，先写出一条能解释差别的标准。</span>
<span lang="en">I’m less willing to bet on that for a research question very few people have worked on. On potentially out-of-distribution (OOD) tasks, I look at whether the model respects the experimental constraints and suggests useful counterexamples. I also put one piece of work I admire next to one I’m unhappy with and try to write down a criterion that explains the difference.</span>
</p>

<p id="question" class="pair">
<span lang="zh-CN">这也影响我怎么选研究问题。如果一个模型随手就能把那张图画对，我会把画图当成常规工作，接着追问，<strong>改动哪个条件，它就会稳定地做错？为什么？</strong> 比如它能找到变慢的点，却总把两条曲线的交点当成原因。把这种失败复现出来，再设计能区分几种解释的实验，就有了值得继续做的事。</span>
<span lang="en">This also shapes the questions I choose to study. If a model can readily make the right plot, I treat plotting as routine and ask, <strong>what change in conditions makes it fail reliably, and why?</strong> Suppose it can spot the slowdown but keeps mistaking the crossover for an explanation. Reproducing that failure and designing an experiment that distinguishes competing explanations gives me a question worth pursuing.</span>
</p>

<h2 id="team" class="pair">
<span class="chapter-number">03</span>
<span lang="zh-CN">支队换个人接手，还要从头讲一遍吗？</span>
<span lang="en">Can a teammate take over without a full recap?</span>
</h2>

<p id="proposal" class="pair">
<span lang="zh-CN">前面是我个人的用法。最后讲一个我们<strong>打算在实践支队里试</strong>的方案。假设明天由你接手活动总结，原来负责的同学正在路上。你最需要的可能只有三样东西。大家谈妥了什么，还有什么拿不准，材料在哪儿。</span>
<span lang="en">So far I’ve described my own habits. Here’s a setup <strong>we plan to try with our student fieldwork team</strong>. Imagine taking over the write-up for an event tomorrow while the previous lead is traveling. You probably need three things. What did the team agree on? What’s still open? Where are the materials?</span>
</p>

<h3 id="channels" class="pair">
<span lang="zh-CN">让讨论和材料都找得到</span>
<span lang="en">Make discussions and files easy to find</span>
</h3>

<p id="im" class="pair">
<span lang="zh-CN"><strong>即时通信（IM）留讨论。</strong> 我们想用类似 Slack 的团队公开频道。比如大家讨论过哪些照片可以放到推送里，最后为什么没选某一组。这些判断只留在两个人的私聊里，第三个人接手就得再问一遍。放在团队频道里，成员和获授权的 Agent 都能查到当时的顾虑。</span>
<span lang="en"><strong>Keep decisions in team channels.</strong> We want Slack-style channels open to the team. Think of a discussion about which photos to publish and why a particular set was left out. If it stays in a private chat, the next person has to ask all over again. In a team channel, members and authorized agents can look up the original concerns.</span>
</p>

<p id="workspace" class="pair">
<span lang="zh-CN"><strong>共享工作区（workspace）放材料。</strong> 活动结束，把可以共享的照片放进去，让 Agent 按活动和日期归档。分工表、文稿也放在大家找得到的位置。这样交接时，你可以直接把下面这段话发给 Agent。</span>
<span lang="en"><strong>Keep materials in a shared workspace.</strong> After the event, upload the photos cleared for sharing and ask an agent to sort them by event and date. Put the task list and drafts where the team can find them too. Now a handoff can start with a request like this.</span>
</p>

<blockquote id="handoff" class="pair example">
<span lang="zh-CN"><strong>交接示例</strong>　我要接手这次活动的总结。请查一下支队频道和共享文件，列出已经定下来的事、还需要确认的问题、对应的负责人。每一项附上原消息或文档链接。把能用的照片目录和最新版文稿也找出来。</span>
<span lang="en"><strong>Handoff example</strong>　I’m taking over the event write-up. Search the team channels and shared files. List decisions, open questions and who owns each one. Link each item to the original message or document. Find the folder of approved photos and the latest draft too.</span>
</blockquote>

<figure id="team-context">
<a class="diagram" href="/blog/working-with-agents/team-context.svg"><img src="/blog/working-with-agents/team-context.svg" width="720" height="340" alt="Team channels and a shared workspace feed a handoff with links, task follow-ups and organized photos. Private files remain on the owner’s device." lang="en" loading="lazy" /></a>
<figcaption class="pair"><span lang="zh-CN"><b>图 5</b>频道解释为什么这样决定，工作区保留目前做到哪一步。交接时把两边的记录对应起来，接手的人就能自己核实。</span>
<span lang="en"><b>Fig. 5</b>The channel explains why a decision was made. The workspace shows where the work stands. Linking the two lets the next person verify the handoff.</span></figcaption>
</figure>

<p id="reminders" class="pair">
<span lang="zh-CN">再看开头那张注意力图。假设我得提醒甲传照片、乙补文稿、丙确认时间，那么在他们做完之前，我还得一直记着“我要提醒他们”。把负责人、截止时间和完成状态填在同一张表里，Agent 就能定期查未完成项，按约定提醒相应的人。<strong>连“记得提醒别人”这件事，也可以交出去。</strong></span>
<span lang="en">This brings us back to the attention diagram. If I need to nudge one person for photos, another for a draft and a third for a time, I’m carrying three reminders until they finish. With owners, deadlines and status in one list, an agent can check open items and follow up as agreed. <strong>Even remembering to remind someone can be delegated.</strong></span>
</p>

<h3 id="reuse" class="pair">
<span lang="zh-CN">一个人走通过的流程，下一位直接用</span>
<span lang="en">Let the next person reuse the procedure</span>
</h3>

<p id="expense" class="pair">
<span lang="zh-CN">像报销、填表这种经常重复、规则又比较稳定的事，我希望支队里有一个人走通过，其他人就能直接复用。拿报销举例，把需要哪些材料、缺了什么该问谁、按什么顺序检查写成 <strong>Skill（操作说明）</strong>，把校验字段、生成表格等动作做成 <strong>CLI（命令行接口）</strong>。</span>
<span lang="en">For frequent tasks with stable rules, like expense claims or standard forms, I’d like one teammate to work out the procedure once. For expenses, a <strong>skill</strong> describes the required documents, whom to ask about missing items and the order of checks. A <strong>command-line interface (CLI)</strong> performs operations such as validating fields and generating the form.</span>
</p>

<figure id="skill-cli">
<a class="diagram" href="/blog/working-with-agents/skill-cli.svg"><img src="/blog/working-with-agents/skill-cli.svg" width="720" height="230" alt="A team member requests an expense claim. An agent reads a skill, runs a CLI to validate fields and produces a draft for the member to review." lang="en" loading="lazy" /></a>
<figcaption class="pair"><span lang="zh-CN"><b>图 6</b>“帮我报销”这句话能变短，是因为有人事先把规则写清楚、把动作做成了工具。</span>
<span lang="en"><b>Fig. 6</b>“Help me file a claim” can be short because someone has already written down the rules and built the tools.</span></figcaption>
</figure>

<p id="privacy" class="pair">
<span lang="zh-CN">下一个人说“帮我报销一下”，Agent 就可以读说明、调工具、把缺的材料列出来，生成一份让本人核对的表。<strong>共享的是流程。</strong> 像个人账号、含隐私的票据，可以留在各自设备上本地处理，不进支队的共享目录。</span>
<span lang="en">The next person can ask for help filing a claim. The agent reads the instructions, runs the tools, flags missing documents and prepares a form for review. <strong>The team shares the procedure.</strong> Personal account details and sensitive receipts can be processed locally on each person’s device and kept out of the shared folder.</span>
</p>

<h3 id="practice" class="pair">
<span lang="zh-CN">今晚就能试的一件事</span>
<span lang="en">One thing to try tonight</span>
</h3>

<p id="exercise" class="pair">
<span lang="zh-CN">找一条你刚收到、还得时不时想起来的通知。把它交给 Agent 的时候，顺便说清楚<strong>下次什么时候、带着哪些材料来找你</strong>。等提醒真的响了，看看自己能不能直接开始做事。</span>
<span lang="en">Pick an announcement you’ve just received that keeps coming back to mind. When you hand it to an agent, specify <strong>when it should come back and what it should bring</strong>. When the reminder goes off, see whether you can start immediately.</span>
</p>

<p id="ending" class="pair">
<span lang="zh-CN">如果周三晚上七点，你点开提醒就能找到那份答辩稿、原始数据和想改的图，你和队友就可以直接讨论那个有意思的问题了。<strong>为什么小 batch 反而慢了？</strong></span>
<span lang="en">If the Wednesday 7 pm reminder already has the deck, raw data and plot you wanted to fix, you and your teammates can go straight to the interesting question. <strong>Why did small batches get slower?</strong></span>
</p>
