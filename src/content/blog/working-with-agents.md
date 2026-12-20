---
title: "How I work with AI agents"
summary: "A model of attention, criteria for evaluating agent work, and a proposed workflow for a student fieldwork team."
date: 2026-12-20
tags: ["Tutorial", "AI Agents", "中文 / English"]
tutorial:
  zhTitle: "我怎么用 AI Agent"
  zhSummary: "个人助理如何分担记事的负担，任务的验收标准如何影响 agent 的表现，以及实践支队如何共享讨论和工具。"
  cover: "/blog/working-with-agents/campus.webp"
---

<h2 id="attention" class="pair">
<span class="chapter-number">01</span>
<span lang="zh-CN">注意力建模</span>
<span lang="en">Attention modeling</span>
</h2>

<p id="next-week" class="pair">
<span lang="zh-CN"><strong>一场下周才开的会，今天就可能占用注意力。</strong>日历记录了会议的起止时间，却不会显示参会者在做别的事时，有多少次想起还得确认地点、准备材料。</span>
<span lang="en"><strong>A meeting scheduled for next week can take up attention today.</strong> A calendar records when the meeting starts and ends. It leaves out how often an attendee, busy with something else, remembers that the venue still needs checking or the materials still need preparing.</span>
</p>

<p id="stationary" class="pair">
<span lang="zh-CN">图 1 的横轴表示时间，纵轴表示同一时刻注意力的分配。工作、骑车、休息各占一段时间，但三个时段里都可能惦记着下周的会。这个模型把切换活动后仍用于记挂待办事项的那部分注意力称为<strong>常驻注意力（stationary attention）</strong>。</span>
<span lang="en">Figure 1 plots time horizontally and the allocation of attention vertically. The activity changes from focused work to cycling to rest, yet the same pending commitments can stay on a person’s mind throughout. The model calls the share devoted to remembering them across activities <strong>stationary attention</strong>.</span>
</p>

<figure id="attention-budget">
<a class="diagram" href="/blog/working-with-agents/attention-budget.svg"><picture><source media="(max-width: 540px)" srcset="/blog/working-with-agents/attention-budget-mobile.svg" width="460" height="326" /><img src="/blog/working-with-agents/attention-budget.svg" width="720" height="382" alt="Stationary attention spans work, cycling and rest. Of the attention left, the current activity takes 100%, 30% and 0% respectively in this illustration." lang="en" loading="lazy" /></picture></a>
<figcaption class="pair"><span lang="zh-CN"><b>图 1</b>斜线区表示常驻注意力。下方各列以剩余注意力为 100%，深蓝色表示当前活动占用的份额，绿色表示可用于其他思考的份额。比例仅作示意。</span>
<span lang="en"><b>Fig. 1</b>The hatched band marks stationary attention. Each column divides what remains between the current activity and other thoughts. All proportions are illustrative.</span></figcaption>
</figure>

<p id="thinking" class="pair">
<span lang="zh-CN">研究者骑车时想到一个问题，可以顺着这个思路推敲解法，也可能因为怕忘，一路把问题默念好几遍。推敲解法可能产生新的想法，默念只为保留已有的想法。<strong>个人 agent 代为记录，目标是把后者占用的注意力降到零。</strong></span>
<span lang="en">A researcher who thinks of a problem while cycling might explore a solution or simply repeat the question to avoid forgetting it. Exploring the problem can produce new ideas. Rehearsing it only preserves an existing one. <strong>The goal of delegating the record to a personal agent is to reduce the attention spent on rehearsal to zero.</strong></span>
</p>

<p id="events" class="pair">
<span lang="zh-CN">一条会议通知可以产生两条记录。日历保存开会的时间和地点，提醒则写明需要准备的材料，在准备工作该开始时触发。作业也有两个时间点。提交期限相同，所需工时越长，开始的时间就得越早。</span>
<span lang="en">A meeting notice can generate two records. The calendar holds the time and place. A reminder names the materials and goes off when preparation needs to begin. For an assignment, the deadline sets the latest submission time, while the work involved determines how far in advance to start.</span>
</p>

<p id="project-notes" class="pair">
<span lang="zh-CN">临时想到的研究问题往往没有截止日期。研究者口述时带上项目名，agent 就能把想法归入相应的项目笔记。下次继续这个项目时，即使忘了记录日期，也能找回当时的思路。</span>
<span lang="en">A research idea rarely comes with a date to act on it. Naming the project during dictation lets the agent file the idea with related notes. When the project resumes, the researcher can retrieve the idea without remembering when it occurred.</span>
</p>

<figure id="capture">
<a class="diagram" href="/blog/working-with-agents/capture.svg"><picture><source media="(max-width: 540px)" srcset="/blog/working-with-agents/capture-mobile.svg" width="460" height="366" /><img src="/blog/working-with-agents/capture.svg" width="720" height="376" alt="A meeting notice sets a preparation reminder before the calendar event. An idea is filed under a project name for retrieval when that project resumes." lang="en" loading="lazy" /></picture></a>
<figcaption class="pair"><span lang="zh-CN"><b>图 2</b>会议提醒按时间触发，项目笔记按项目名检索。记录想法时，无需决定何时开始处理。</span>
<span lang="en"><b>Fig. 2</b>Time triggers a meeting reminder. A project name retrieves a note, so recording an idea does not require a decision about when to act on it.</span></figcaption>
</figure>

<p id="voice" class="pair">
<span lang="zh-CN">这套配置用 Typeless 转写语音，用 Instinct 管理日程、提醒和项目笔记。语音输入能省下多少精力，取决于转写后还得改多少字。如果每次口述都要停下来逐字校对，记录想法本身就会打断思路。</span>
<span lang="en">In this setup, Typeless transcribes speech and Instinct manages events, reminders and notes. The cost of capturing an idea includes correcting the transcript. Having to proofread every entry can interrupt the very thought being recorded.</span>
</p>

<h2 id="work" class="pair">
<span class="chapter-number">02</span>
<span lang="zh-CN">Agent 的评估标准</span>
<span lang="en">Evaluating an agent’s work</span>
</h2>

<p id="defense" class="pair">
<span lang="zh-CN">评委能判断两套答辩幻灯片哪一套讲得更清楚，未必能说出另一套该怎么改。对负责改稿的 agent 来说，<strong>听众从哪一步开始跟不上、那一步缺了什么前提</strong>，比两套幻灯片的排名更有用。</span>
<span lang="en">A reviewer may be able to pick the clearer of two slide decks without knowing how to improve the other. An agent revising the weaker deck learns more from <strong>where the audience lost the thread and which premise was missing</strong> than from the ranking alone.</span>
</p>

<p id="criteria" class="pair">
<span lang="zh-CN">起草前，讲者把答辩目标和听众已有的背景知识写进上下文（context），agent 据此安排讲述顺序。验收时，讲者沿着论证逐步检查，确认每个必要的前提在第一次用到之前都已交代清楚。</span>
<span lang="en">Before drafting, the speaker supplies the goal of the defense and the audience’s background in the agent’s context. The agent uses both to order the material. At review time, the speaker checks whether the talk establishes each premise before relying on it.</span>
</p>

<figure id="work-review">
<a class="diagram" href="/blog/working-with-agents/work-review.svg"><picture><source media="(max-width: 540px)" srcset="/blog/working-with-agents/work-review-mobile.svg" width="460" height="538" /><img src="/blog/working-with-agents/work-review.svg" width="720" height="393" alt="Slides are judged against the planned talk, reports against their evidence, research methods against the question, and implementations against their constraints." lang="en" loading="lazy" /></picture></a>
<figcaption class="pair"><span lang="zh-CN"><b>图 3</b>同一项目可以有多套验收标准。工程实现符合设计要求，研究方法仍可能回答不了最初的问题。</span>
<span lang="en"><b>Fig. 3</b>Research and engineering often share a project. An implementation can match its specification even when the method cannot answer the research question.</span></figcaption>
</figure>

<p id="research-engineering" class="pair">
<span lang="zh-CN">研究者向 agent 提供选题依据、待解决的问题和拟采用的方法。同一方法有多种实现时，研究者还要说明如何权衡实现的简洁性与开发效率。如果某个模型反复犯同一种错，而程序又能识别并阻止这类操作，工作环境（environment）就可以直接施加相应的约束。</span>
<span lang="en">For research, the context includes the motivation, the open question and a proposed method. Choosing an implementation also involves weighing simplicity against development effort. If a model repeatedly makes an error that software can prevent, the working environment can enforce the relevant constraint directly.</span>
</p>

<p id="review" class="pair">
<span lang="zh-CN">Agent 独立工作一段时间后，程序检查可自动判定的条件，其余结果由负责人验收。<strong>若某项要求直到验收时才提出，结果不符合这项要求，并不能说明模型没有遵循指令。</strong></span>
<span lang="en">After the agent works independently for a while, software checks the conditions it can evaluate and a reviewer assesses the rest. <strong>Missing a requirement introduced only at review time does not establish that the model ignored an instruction.</strong></span>
</p>

<p id="experts" class="pair">
<span lang="zh-CN">即使上下文没写明某项标准，agent 也可能满足它。一种解释是模型在训练中学到了领域专家的偏好。更强的假设是，专项调优后的模型能在同类任务上接近参与调优的专家的平均水平。要检验这一假设，可以让模型和这批专家独立完成同一组新任务，再按同一标准评分。</span>
<span lang="en">An agent may also satisfy an unstated criterion. Training may have taught the model the preferences of domain experts. A stronger, untested hypothesis is that a model tuned for a particular task can approach the average performance of the experts involved. One way to test this is to have the model and those experts independently complete the same set of new tasks and score the results under a common rubric.</span>
</p>

<p id="ood" class="pair">
<span lang="zh-CN">前沿研究能借鉴的先例往往更少。任务一旦偏离模型的训练分布（out of distribution，OOD），已有经验能迁移多少就很难预料。此时，研究者对选题和方法的判断（taste）更重要。给不同模型相同的目标和约束，也更容易看出哪些模型严格按既定方案执行，哪些会主动提出别的路径。</span>
<span lang="en">Frontier research often offers fewer precedents. When a task falls outside a model’s training distribution (OOD), it is hard to predict how well prior experience will transfer. The researcher’s judgment, or taste, in choosing questions and methods then matters more. Giving models the same goal and constraints can reveal which follow the proposed method closely and which suggest alternatives.</span>
</p>

<p id="questions" class="pair">
<span lang="zh-CN">模型能稳定完成一项任务，可能是因为训练时接触过大量相似数据。但仅凭表现，无法反推训练集的构成。选题时，研究者可以先把模型已经擅长的部分当作常规工作，再考察<strong>哪些条件一旦改变，模型就会从稳定成功转为反复失败</strong>。解释这种变化，本身就可能是一个研究问题。</span>
<span lang="en">Reliable performance could reflect exposure to many similar examples, but the result alone cannot reveal the training data. A researcher can treat the parts the model handles reliably as routine and look for <strong>conditions that turn consistent success into repeated failure</strong>. Explaining that change can be a research problem in its own right.</span>
</p>

<h2 id="team" class="pair">
<span class="chapter-number">03</span>
<span lang="zh-CN">AI 原生组织实践</span>
<span lang="en">An AI-native organization in practice</span>
</h2>

<p id="follow-up" class="pair">
<span lang="zh-CN">实践支队把三项任务分给三名队员后，如果仍由队长逐一催办，队长就得记住三个人的待办事项。<strong>分工减少了队长亲自执行的工作，却未必减少跟进任务所占的常驻注意力。</strong></span>
<span lang="en">A team leader who assigns three tasks to three members but still sends every follow-up has to remember all three commitments. <strong>Delegation reduces the work the leader performs, yet the stationary attention spent tracking it may stay the same.</strong></span>
</p>

<p id="task-list" class="pair">
<span lang="zh-CN">支队计划让 agent 定期检查共享任务表。负责人一栏决定提醒发给谁，完成状态决定提醒何时停止。如果队员已经办完了事，却还没更新状态，agent 仍会继续提醒。</span>
<span lang="en">The fieldwork team plans to have an agent check a shared task list periodically. The assignee determines who gets a reminder, and the completion status determines when reminders stop. A task marked as open will keep triggering reminders even after the work is done.</span>
</p>

<p id="workspace" class="pair">
<span lang="zh-CN">交接任务时，文件通常能说明工作进展，却未必能解释当初为什么这样决定。支队计划在队内公开的频道里讨论方案，把材料存进共享工作区。接手任务的队员即使没参加过讨论，也能让 agent 对照聊天记录和文件，整理出已定的方案、各方的顾虑和仍待解决的问题。队员把当天拍摄的照片上传到工作区后，agent 还可以分类归档。</span>
<span lang="en">Files can show how far a task has progressed while leaving little trace of why a decision was made. The team plans to keep discussions in channels open to its members and store files in a shared workspace. An agent can consult both to brief a new assignee on decisions, concerns and open questions. It can also sort the day’s photos in the workspace.</span>
</p>

<figure id="team-context">
<a class="diagram" href="/blog/working-with-agents/team-context.svg"><picture><source media="(max-width: 540px)" srcset="/blog/working-with-agents/team-context-mobile.svg" width="460" height="496" /><img src="/blog/working-with-agents/team-context.svg" width="720" height="467" alt="In the proposed team workflow, discussions and files inform handoffs, open tasks trigger reminders, and shared expense tools process private details on each member’s device." lang="en" loading="lazy" /></picture></a>
<figcaption class="pair"><span lang="zh-CN"><b>图 4</b>虚线上方是支队共享的记录和工具。报销时，工具在队员本地运行，个人资料无需上传至共享工作区。</span>
<span lang="en"><b>Fig. 4</b>The proposed setup shares the records and tools above the dashed line. The expense tool runs locally, so personal details can stay on each member’s device.</span></figcaption>
</figure>

<p id="skill" class="pair">
<span lang="zh-CN">报销时，每名队员都得提供个人资料，整套报销流程却只需一名队员梳理一次。这名队员可以把填表操作封装成命令行工具（CLI），再把调用条件和步骤写成一份 skill。</span>
<span lang="en">Every member filing an expense claim has to supply personal details, but only one person needs to work out the procedure. That person can build a command-line tool (CLI) to fill out the form and write a skill specifying when and how to invoke it.</span>
</p>

<p id="claims" class="pair">
<span lang="zh-CN">其他队员只需提出报销请求。个人 agent 读取共用的 skill，在本地调用 CLI 生成表格。规则变更时，维护者更新一份说明或工具，其他队员就能沿用新的流程。</span>
<span lang="en">When a member requests reimbursement, the personal agent reads the shared skill and runs the CLI locally to fill out the form. If the procedure changes, the maintainer updates the shared instructions or tool once for the whole team.</span>
</p>
