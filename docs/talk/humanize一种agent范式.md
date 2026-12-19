---
title: humanize一种agent范式
createTime: 2026/12/16 19:36:59
permalink: /article/rkt3a859/
---
# humanize一种agent范式

[原文链接](https://arxiv.org/abs/2610.08900)

## 背景

从ReAct提出到现在，agent变化还是挺大的，当然这跟模型的发展脱不开关系。最早模型能力还不是很强，幻觉很严重，仅靠提示词工程不足以驾驭，所以我们提出了各种框架来约束它，比如[LangGraph](https://www.langchain.com/langgraph)。但是随着模型本身训练过程中后训练融入了更多agent环境和编码环境，模型规划plan的能力和coding的能力有了质的飞跃，对于指令的遵循也越来越好，甚至现在会防御性编程。旧的agent范式有些瓦解的意思，我们不再需要约束模型的所有步骤，而是提出任务后让它自己规划，人只负责在关键节点写上门禁，比如[Hooks](https://code.claude.com/docs/zh-CN/hooks)。这样更大程度发挥了模型能力，也简化了编写agent的门槛（不过这也是有代价的，纯文字的内容十分难以工程化并维护，我在实习的时候接受过[教训](../2026summer/data_analysis_agent.md)。尤其是写在agent工具里的长篇默认系统提示词更是扯淡，直接训练进模型不就行了）。到了现在（我暂且称为Astra时期），许愿式编程已经不是贬义词，最新一代的超级（指的是巨无霸参数量）模型确实只需要一句话就可以连续地完成大段任务，且完成的十分出色，Anthropic甚至都告诉大家[不要写太多提示词](https://claude.dev/blog/the-new-rules-of-context-engineering-for-claude-5-generation-models/)。所以我实习时的任务到现在仍有简化空间，可惜我已经离职了（不过好像在职的时候就交接出去了）。

大环境如此，我们不得不反思：大模型如此强大的今天，我们人类还能做些什么呢？这篇论文以及humanize项目就给了大家一个思路。

## 思路

最早大模型的使用就是问一句答一句，简单抽象就是一个输入与一个输出。尧舜禹的ReAct告诉大家我们一次提问可以有多轮回答，由模型来决定什么时候停止，由环境反馈作为下一次输入。humanize的大意可以理解为将一次agent任务抽象成了原来的回答，把agent任务视为一个原子操作，人为加一个抽象层来做观测和操作，而每个agent任务集合我们称之为flow。这样一来我们人类就又多了很多表演的空间（老板看了可以裁慢点）。

论文给的一个最经典的表演方式就是叫[RLCR](https://humanfia.ai/flows/rlcr)的flow。灵感来自一个叫[Ralph Loop](https://ghuntley.com/ralph/)的范式，其核心思想是：不要指望模型一次就把任务做对，而是让它在一个循环中持续尝试、检查结果、修正问题，直到达到完成条件（我们可以写个stop hook）。rlcr在此基础上把完成和检查划分给了两个agent来做（不一定是同个模型）。原论文第2部分详细解释了原因：单个agent的能力范围有限，用另一个agent来“照亮”其盲区可以取得很好的效果。再有，这样可以一定程度防止reward hacking。有一个十分经验主义的结论：claude code + claude适合编码，codex + gpt适合审查。

曾经我与一个同学交流，他的论文（RL相关）被审稿人打回，原因是奖励模型选取过于单一，可能会造成同模型reward hacking，需要综合多个模型打分并取平均值（yysy我一直觉得llm as judge这个思想有点神入的），这与rlcr其实是异曲同工之妙。

当然了，补充盲区的agent不一定用来审查，也可以用来做plan。对此工程细节也在论文中有提及。

## 成果

官网已经给出了许多[成果](https://humanfia.ai/news/)，这或许也在实际意义上证明了这不是一个无用的项目。humanfia团队确实很有想法，不是那些喜欢做点虚头巴脑东西的ai嘉豪
