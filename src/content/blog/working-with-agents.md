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
<span lang="zh-CN">建模人的注意力</span>
<span lang="en">Modeling human attention</span>
</h2>

<p id="model" class="pair">
<span lang="zh-CN">人的注意力可以粗略地按时间和空间两个维度来切分。图 1 的横轴是时间。纵轴表示同一时刻注意力的分配，假设一个人有十份精力，就看这十份精力分别用在了哪些事上。</span>
<span lang="en">A rough model of human attention has two dimensions, time and space. In Figure 1, time runs horizontally. The vertical axis shows how a person’s attention, divided here into ten units, is allocated at any given moment.</span>
</p>

<p id="stationary" class="pair">
<span lang="zh-CN">不管手头在做什么，人都可能惦记着明天的安排、还没做完的事，或是过去某个值得再想一想的决定。换了件事做，这部分精力仍然被占着。模型里把它叫作<strong>常驻注意力（stationary attention）</strong>。</span>
<span lang="en">Some of those units can stay occupied whatever the person is doing. Tomorrow’s plans, unfinished work and a past decision that might warrant another look can all stay on someone’s mind long after work stops. The model calls this share <strong>stationary attention</strong>.</span>
</p>

<p id="thinking" class="pair">
<span lang="zh-CN">扣掉常驻注意力，剩下的精力怎么分，取决于眼下在做什么。专心工作的时候，人大概希望把全部可用精力都投进去。骑车、健身的时候，眼前的动作可能只占掉三成，剩下七成在想别的事。彻底放空时，剩下的精力就全用来想别的事了。</span>
<span lang="en">How the remaining attention is divided depends on the activity. Ideally, focused work takes all of it. Cycling or working out might take 30%, leaving 70% for other thoughts. At rest, that share might reach 100%.</span>
</p>

<figure id="attention-budget">
<a class="diagram" href="/blog/working-with-agents/attention-budget.svg"><picture><source media="(max-width: 540px)" srcset="/blog/working-with-agents/attention-budget-mobile.svg" width="460" height="326" /><img src="/blog/working-with-agents/attention-budget.svg" width="720" height="382" alt="Stationary attention spans work, cycling and rest. Of the attention left, the current activity takes 100%, 30% and 0% respectively in this illustration." lang="en" loading="lazy" /></picture></a>
<figcaption class="pair"><span lang="zh-CN"><b>图 1</b>斜线区是常驻注意力。下方各列以扣除常驻注意力后的余量为 100%。三成、七成只是粗略估计，图中各项比例均为示意。</span>
<span lang="en"><b>Fig. 1</b>The hatched band represents stationary attention. Each column below takes the remaining attention as 100%. The 30/70 split and all other proportions are illustrative.</span></figcaption>
</figure>

<p id="assistant" class="pair">
<span lang="zh-CN">一周有十几二十件事，光靠脑子硬记，费劲，也容易漏掉。个人助理（personal agent）在这里的用处，就是<strong>把单纯用来记事的那部分常驻注意力压得尽可能低，最好趋近于零。</strong></span>
<span lang="en">Keeping track of a dozen or two commitments in a week takes effort, and some can still slip through. The aim of a personal agent here is to <strong>bring the share of stationary attention spent simply remembering things as close to zero as possible.</strong></span>
</p>

<p id="events" class="pair">
<span lang="zh-CN">交给个人 Agent 的主要有三类事。前两类是日程和有截止日期的待办。一收到通知，就可以转给 Instinct，顺手交代清楚该放进日历还是设为提醒，提前多久通知，以及事前需要做什么准备。</span>
<span lang="en">The personal agent handles three kinds of information. The first two are events and tasks with deadlines. A notice can go straight to Instinct with instructions on whether to add a calendar entry or set a reminder, how much advance notice to give and what to prepare.</span>
</p>

<p id="project-notes" class="pair">
<span lang="zh-CN">第三类是突然冒出来的想法。骑车或放空的时候，人离开了电脑，脑子里可能还在想手头的几个项目。这时候不需要切换回工作状态，随口说一句想法跟哪个项目有关，Agent 就能把它记到相应的项目里。</span>
<span lang="en">The third kind is a new idea. A bike ride or a break may take someone away from the computer while a project is still on their mind. Naming the project in a voice note lets the agent file the idea without interrupting the break.</span>
</p>

<p id="voice" class="pair">
<span lang="zh-CN">这一步省不省事，很大程度上取决于语音输入法识别得准不准。用 Typeless，或是字节、微信推出的语音输入法，只要不需要反复改错字，随口说几句就能把想法记下来。</span>
<span lang="en">How easy that is depends largely on the accuracy of dictation. With Typeless or the voice input tools from ByteDance or WeChat, a few spoken sentences suffice as long as the transcript needs little correction.</span>
</p>

<figure id="capture">
<a class="diagram" href="/blog/working-with-agents/capture.svg"><picture><source media="(max-width: 540px)" srcset="/blog/working-with-agents/capture-mobile.svg" width="460" height="366" /><img src="/blog/working-with-agents/capture.svg" width="720" height="376" alt="A meeting notice sets a preparation reminder before the calendar event. An idea is filed under a project name for retrieval when that project resumes." lang="en" loading="lazy" /></picture></a>
<figcaption class="pair"><span lang="zh-CN"><b>图 2</b>日程按时间提醒，想法按项目名查找。记下一个想法的时候，还不必知道哪天会用上它。</span>
<span lang="en"><b>Fig. 2</b>Time determines when a reminder appears. Filing an idea by project makes it easy to retrieve when work resumes, even if the date is unknown when the idea arises.</span></figcaption>
</figure>

<h2 id="work" class="pair">
<span class="chapter-number">02</span>
<span lang="zh-CN">Agent 产出的质量边界与评估逻辑</span>
<span lang="en">Assessing the quality and limits of an agent’s work</span>
</h2>

<p id="defense" class="pair">
<span lang="zh-CN">准备答辩时，讲者能看出两套 PPT 有高下，未必说得清差距到底在哪。要评价 Agent 做的 PPT，就得把标准说得更具体些。它能不能帮讲者把这项工作讲清楚？</span>
<span lang="en">A speaker preparing for a defense may be able to pick the better of two slide decks without being able to say why. Evaluating slides produced by an agent calls for a more specific question. Do the slides help the speaker explain the work clearly?</span>
</p>

<p id="criteria" class="pair">
<span lang="zh-CN"><strong>同一套标准，开工前用来给 Agent 交代要求，做完后用来验收。</strong>讲者能说清听众已经知道什么、听懂后面的论证还缺哪几步，才有办法把这些信息写进上下文（context），让 Agent 据此安排讲述顺序。</span>
<span lang="en"><strong>The same criteria shape the brief before work begins and the review when it ends.</strong> If the speaker can identify what the audience already knows and which steps it still needs to follow the argument, the agent can use that context to order the material.</span>
</p>

<p id="research-engineering" class="pair">
<span lang="zh-CN">写报告、做研究和写代码也有类似的问题。研究者把要解决的问题、发现的机会、打算用的方法和工作步骤交代清楚，再根据这个 Agent 以往容易出错的地方，给出更具体的指导，或在工作环境（environment）中加上相应的约束。</span>
<span lang="en">Reports, research and engineering raise a similar problem. The researcher specifies the question, the opportunity that prompted it, the proposed method and an efficient way to proceed. Familiar patterns of error in a particular agent can inform the instructions or the constraints built into its working environment.</span>
</p>

<figure id="work-review">
<a class="diagram" href="/blog/working-with-agents/work-review.svg"><picture><source media="(max-width: 540px)" srcset="/blog/working-with-agents/work-review-mobile.svg" width="460" height="538" /><img src="/blog/working-with-agents/work-review.svg" width="720" height="393" alt="Slides are judged against the planned talk, reports against their evidence, research methods against the question, and implementations against their constraints." lang="en" loading="lazy" /></picture></a>
<figcaption class="pair"><span lang="zh-CN"><b>图 3</b>同一项目可以有多套验收标准。工程实现符合设计要求，研究方法仍可能回答不了最初的问题。</span>
<span lang="en"><b>Fig. 3</b>Research and engineering often share a project. An implementation can match its specification even when the method cannot answer the research question.</span></figcaption>
</figure>

<p id="review" class="pair">
<span lang="zh-CN">这些条件交代清楚，Agent 就可以独立做上一段时间，最后由人或程序验收。模型拒绝执行一条明确的指令，和它没满足一项从未提出过的要求，是两回事。后一种情况，单看结果很容易误判模型的能力。</span>
<span lang="en">With those conditions in place, the agent can work independently for a while before a person or a program checks the result. Refusing an explicit instruction is different from missing a requirement that never appeared in the context. In the latter case, judging ability from the result alone can be misleading.</span>
</p>

<p id="experts" class="pair">
<span lang="zh-CN">使用者说不清什么算好，Agent 有时照样能做得不错。<strong>除了使用者，参与模型训练的领域专家也在教模型判断什么算好。</strong>一种粗略的估计是，如果某类任务恰好被基模厂商重点调校过，模型在同类任务上的表现或许能接近那群专家的平均水准。</span>
<span lang="en">An agent can sometimes do good work even when the user cannot articulate what makes it good. <strong>Domain experts involved in training the model also contribute judgments about quality.</strong> A rough hypothesis is that a model tuned specifically for a class of tasks might approach the average performance of those experts on similar work.</span>
</p>

<p id="ood" class="pair">
<span lang="zh-CN">真正前沿的问题，熟悉它的专家往往很少。任务越偏离模型的训练分布（out of distribution，OOD），就越难指望模型恰好学过这套标准，越得靠研究者自己的判断力（taste）。这时不同模型的差别也容易看出来。哪些模型能把已有的方法用到新问题上，哪些严格照着指定的路线做，哪些会提出别的思路？</span>
<span lang="en">Few experts may be familiar with a frontier research problem. As a task moves further outside the model’s training distribution (OOD), the researcher has less reason to assume the model has learned the relevant standards. The researcher’s own judgment, or taste, matters more. Differences between models become easier to spot. Which ones adapt a familiar method to a new problem, which follow the proposed approach closely, and which suggest alternatives?</span>
</p>

<p id="questions" class="pair">
<span lang="zh-CN">反过来，如果模型在某个看似很专门的任务上已经做得相当好，一种可能是厂商内部已经积累了大量同类数据。仅凭结果还推不出训练集里到底有什么，但对选题来说，原本以为最难的那一步，或许已经成了一项常规工作。<strong>模型还有哪些地方做不了，或者做得特别差？原因是什么？</strong>弄清这一点，本身就可能是个好的研究问题。</span>
<span lang="en">Conversely, a model may already excel at a seemingly specialized task. One possible explanation is extensive training on similar examples. The result alone cannot establish what the training set contained, but it can change the choice of research question. The step that looked hardest may already be routine. <strong>Where does the model still fail or perform poorly, and why?</strong> Explaining that failure can itself be a worthwhile research problem.</span>
</p>

<h2 id="team" class="pair">
<span class="chapter-number">03</span>
<span lang="zh-CN">计划中的 AI-Native 实践支队</span>
<span lang="en">Plans for an AI-native fieldwork team</span>
</h2>

<p id="channels" class="pair">
<span lang="zh-CN">正在筹备中的姚班海外实践支队，打算把日常讨论放在类似 Slack 的公共频道里。这样一来，所有队员都能看到讨论的来龙去脉，Agent 也能查到同一份记录。队里商量过哪些办法，各自有什么顾虑，聊天记录里都有。后面再给 Agent 派活时，成员就不用一遍遍重复交代背景。</span>
<span lang="en">The Yao Class team preparing for an overseas field trip plans to hold day-to-day discussions in Slack-style channels open to the team. Members can follow how a decision came about. Agents will have access to the same discussions. The chat history records which options the team considered and what worried people about each, so members can assign work to an agent without repeating the background each time.</span>
</p>

<p id="workspace" class="pair">
<span lang="zh-CN">共享工作区也会对全体队员和 Agent 开放。有人中途接手一项任务，想知道前面是怎么讨论的、事情做到了哪一步、接下来需要关注什么，Agent 就能对照聊天记录和工作区里的文件，把这几件事理清楚。接手的人也不用等上一位负责人把文件逐个传过来。当天拍的照片，队员直接上传，分类和整理可以留给 Agent。</span>
<span lang="en">All members and their agents will also have access to a shared workspace. For someone taking over a task, an agent can piece together the earlier discussion, progress to date and open issues from the chat history and files. The new assignee can start without waiting for a file transfer. Team members can also upload the day’s photos and leave the sorting to an agent.</span>
</p>

<p id="follow-up" class="pair">
<span lang="zh-CN">支队还打算让 Agent 定期检查工作区里的待办，提醒尚未完成任务的队员。<strong>这其实还是常驻注意力的问题。</strong>任务分给了 A、B、C 三个人，如果负责人还得记着什么时候该催谁，分工就没能减轻这部分负担。</span>
<span lang="en">The team also plans to have an agent check outstanding tasks periodically and remind the members responsible. <strong>This is another instance of stationary attention.</strong> If a team leader assigns work to A, B and C but still has to remember whom to follow up with and when, the leader retains the full burden of keeping track.</span>
</p>

<figure id="team-context">
<a class="diagram" href="/blog/working-with-agents/team-context.svg"><picture><source media="(max-width: 540px)" srcset="/blog/working-with-agents/team-context-mobile.svg" width="460" height="496" /><img src="/blog/working-with-agents/team-context.svg" width="720" height="467" alt="In the proposed team workflow, discussions and files inform handoffs, open tasks trigger reminders, and shared expense tools process private details on each member’s device." lang="en" loading="lazy" /></picture></a>
<figcaption class="pair"><span lang="zh-CN"><b>图 4</b>虚线上方是队内共享的记录和工具。虚线下方的报销流程在队员自己的设备上运行，个人资料留在本地。</span>
<span lang="en"><b>Fig. 4</b>The team shares the records and tools above the dashed line. Below it, each member runs the expense workflow on their own device, keeping personal details local.</span></figcaption>
</figure>

<p id="skill" class="pair">
<span lang="zh-CN">报销、填表这类事，队里几乎人人都得做，规矩却是同一套。支队打算把这类操作封装成命令行工具（CLI），再配上一份 Skill，写清楚什么时候用、怎么用。</span>
<span lang="en">Almost everyone on the team has to file expenses and fill out forms under the same rules. The plan is to package those operations in a command-line tool (CLI), with a skill that explains when and how to use it.</span>
</p>

<p id="claims" class="pair">
<span lang="zh-CN">队员提出报销请求，个人 Agent 先读对应的 Skill，弄清楚规矩，再调用 CLI 填表。碰到不方便放进共享工作区的个人资料，Agent 可以在队员自己的设备上处理。这样一来，只要有一名队员把报销流程理顺、封装好，其他人就能用同一套工具办各自的事。</span>
<span lang="en">When a member asks to file expenses, the personal agent reads the skill to learn the procedure and calls the CLI to fill out the form. It can process private details locally without putting them in the shared workspace. Once one member has worked out the procedure and built the tool, the rest can use it for their own claims.</span>
</p>
