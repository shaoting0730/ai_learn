# 解释三种范式

**User:** Anonymous  
**Created:** 12/6/2026 12:49:50  
**Updated:** 12/6/2026 12:51:52  
**Exported:** 12/6/2026 12:53:08  
**Link:** [https://chatgpt.com/c/6b14e96d-9378-83ea-bb2c-14359ca463f0](https://chatgpt.com/c/6b14e96d-9378-83ea-bb2c-14359ca463f0)  

## Prompt:
2026/12/6 12:51:33

AI中，ReAct、Plan-Execute、Reflexion 三种范式的通俗、解释

## Response:
2026/12/6 12:51:35 · gpt-6

在 AI Agent（智能体）中，**ReAct、Plan-Execute、Reflexion 是三种不同的 Agent 工作范式（设计模式）**。

它们最大的区别在于：**AI 是边思考边行动、先规划再行动，还是行动后反思并改进。**

先用一个生活中的例子理解：假设你让 AI 帮你规划一次旅行。

## 一、三种范式的通俗解释

### 1\. ReAct：边思考，边行动

(Think → Act → Observe)

ReAct = Reasoning（推理）+ Acting（行动）。

简单来说：**AI 每做一步之前先思考，然后执行操作，根据执行结果决定下一步。**

[![What Are AI Agents? Architecture Explained](https://images.openai.com/static-rsc-4/fH99QCCYt2obXAAA9Xa3NHGY36zFXOyQxUHwnGmTN8qlYg1GG7YMB8iP2f2mX3-VDH5-izob_Ht2Wy5firnPfRMHAuMrBuCVHBkqUvvWyblpsuwJIqf9Pn1VcR7sf8AmURUoKBHxQJIyZ_EQF6agFR-GfYf4cQOkPg260eAnF3W36IrZAbvUsjhBCK4iaaRJ?purpose=fullsize)](https://automationswitch.com/ai-workflows/what-are-ai-agents-how-do-they-work)

举个例子：你让 AI 帮你查找新加坡到东京的机票。

1. 思考：我需要先查询航班信息。
2. 行动：调用机票查询工具。
3. 观察：发现有多个航班。
4. 思考：还需要比较价格。
5. 行动：调用价格查询工具。
6. 观察：得到价格信息。
7. 最终：整理并推荐航班。

**核心特点：**

- 思考和行动交替进行。
- 根据每一步的结果动态调整下一步。
- 适合需要不断调用工具、获取实时信息的任务。

可以理解为：一边走路，一边决定下一步往哪里走。

### 2\. Plan-Execute：先规划，再执行

(Plan → Execute)

Plan-Execute = 规划 + 执行。

简单来说：**AI 先把整个任务拆解成多个步骤，制定计划，然后按照计划逐步执行。**

[![AI Agent 完整指南｜架構、Workflow、安全與企業落地](https://images.openai.com/static-rsc-4/hN4jg5UgHKMHtMmzuEgbw6UopDWGO646HL81rfXeBmEo-OWLXELxCV3XrtbNtQAD-E3-P6QdP2IG8gbqEHf_1tiICJX7RevlYVmVz8Lf6_CNyz9-tQKd1ejJzlnLoDa8m4IvzOtjHV5q7UQ1ikM-BhyzdIIWIq_O7RP7TPyXyZioRLIGljdfw6HCfNjOaXod?purpose=fullsize)](https://ai-coding.wiselychen.com/ai-agent/)

举个例子：你让 AI 帮你规划一次东京旅行。

首先，AI 制定计划：

| 步骤 | 任务 |
|--------|--------|
| 1 | 查询东京热门景点 |
| 2 | 查询景点地理位置 |
| 3 | 查询交通路线 |
| 4 | 查询酒店信息 |
| 5 | 生成三日旅行计划 |

然后进入执行阶段：

- 执行步骤 1，查询景点。
- 执行步骤 2，整理地理位置。
- 执行步骤 3，查询交通。
- 依次完成后续任务。
- 最后整合结果。

**核心特点：**

- 先制定整体计划。
- 将复杂任务拆分成子任务。
- 按照计划执行，必要时重新规划。
- 适合步骤较多、目标明确的复杂任务。

可以理解为：先制定旅行攻略，再按照攻略出发。

### 3\. Reflexion：行动后反思，持续改进

(Act → Evaluate → Reflect)

Reflexion = 反思 + 改进。

简单来说：**AI 完成任务后，检查自己的结果，发现问题，总结经验，再尝试改进。**

[![What Agents Actually See When They Watch Themselves | by Micheal Lanham | Apr, 2026 | Medium](https://images.openai.com/static-rsc-4/mS7fl3mrQYyBO6x3z8Q_m8_NrqLHyWiLamPJYkROJ0DWQFm1DLW7j7A0c1sodefVlrOib_rD8ZN57wgAH570VmHaeReTyFPZGr-JHqmVrv4Tw_a2yAYx2T27W7HCPexGzEZO6lPRR24TYneSHJtNNVDMA4i8JTieEVIsC_0fuiZeAuzIMKD4Lw04gvbH1XD2?purpose=fullsize)](https://medium.com/%40Micheal-Lanham/what-agents-actually-see-when-they-watch-themselves-299076fdf5b7)

举个例子：你让 AI 写一个 Python 爬虫程序。

第一轮：

- AI 编写代码。
- 执行代码。
- 发现程序报错。

第二轮：

- AI 分析报错原因。
- 总结错误：请求超时处理不完善。
- 修改代码。
- 再次执行。

第三轮：

- 再次检查执行结果。
- 发现问题已经解决。
- 输出最终代码。

**核心特点：**

- 关注执行结果的质量。
- 能够总结失败经验。
- 根据反馈调整后续行为。
- 适合需要反复尝试、优化结果的任务。

可以理解为：做完事情后复盘，发现问题，下次做得更好。

---

## 二、三种范式横向对比

| 对比维度 | ReAct | Plan-Execute | Reflexion |
|--------|--------|--------|--------|
| 中文理解 | 思考与行动 | 规划与执行 | 反思与改进 |
| 核心逻辑 | 边想边做 | 先计划再做 | 做完再反思 |
| 执行方式 | 动态执行 | 分步骤执行 | 迭代执行 |
| 主要关注 | 下一步行动 | 整体任务规划 | 执行质量 |
| 是否反思 | 可以 | 可以重新规划 | 核心机制 |
| 适合任务 | 工具调用、信息查询 | 复杂多步骤任务 | 代码调试、结果优化 |

## 三、用一张图理解三者区别

**ReAct：边思考边行动**

**思考**

**行动**

**观察结果**

根据结果继续下一轮

---

**Plan-Execute：先规划再行动**

**制定整体计划**

**拆分子任务**

**逐步执行**

**整合结果**

---

**Reflexion：行动后反思**

**执行任务**

**评估结果**

**反思总结**

**改进后重新执行**

## 四、它们之间有什么关系？

这里有一个容易混淆的地方：

这三种范式并不是互相排斥的，也不是三个不同的 AI 模型。

它们属于 Agent 的不同设计思路，可以组合使用。

例如，一个比较复杂的 AI Agent 可以这样工作：

1. **Plan-Execute**：先规划任务，拆分执行步骤。
2. **ReAct**：执行每个步骤时，思考并调用工具。
3. **Reflexion**：完成后检查结果，发现问题就反思和修正。

这三者组合起来，就可以形成一个更加完整的 Agent 工作流程。

**最后记住三个关键词：**

- ReAct：边想边做。
- Plan-Execute：先想好怎么做，再去做。
- Reflexion：做完之后反思，争取做得更好。

如果你正在学习 LangChain Agent，可以把这三种范式看成三种不同的 Agent 架构设计思路，而不是三种独立的模型。



---
Powered by [ChatGPT Exporter](https://www.chatgptexporter.com)