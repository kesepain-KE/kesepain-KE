<div align="center">

<a href="https://github.com/kesepain-KE">
  <img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:183B4E,45:256D84,100:0095B3&height=200&section=header&text=kesepain&fontSize=60&fontAlignY=35&animation=fadeIn&fontColor=FFFFFF" alt="kesepain" />
</a>

# ✨ 你好，我是 kesepain

**个人智能基础设施构建者 · AI Agent 开发者 · 长期记忆研究者**

[![GitHub followers](https://img.shields.io/github/followers/kesepain-KE?label=Follow&style=flat-square&logo=github)](https://github.com/kesepain-KE)
[![Profile views](https://komarev.com/ghpvc/?username=kesepain-KE&style=flat-square&color=256D84)](https://github.com/kesepain-KE)
[![kemo-agent](https://img.shields.io/badge/kemo--agent-3.1.0-168AAD?style=flat-square)](https://github.com/kesepain-KE/kemo-agent)
[![Kemo Protocol](https://img.shields.io/badge/Kemo%20Protocol-2.0-2A7F9E?style=flat-square)](https://github.com/kesepain-KE/kemo-adapter-api)
[![kemo-graph](https://img.shields.io/badge/kemo--graph-2.0.0-2F7E8D?style=flat-square)](https://github.com/kesepain-KE/kemo-graph)
[![kemo-agent-app](https://img.shields.io/badge/kemo--agent--app-2.2.1-4A8C82?style=flat-square)](https://github.com/kesepain-KE/kemo-agent-app)

</div>

---

## 我在构建什么

我关注的不是一个只会回答问题的聊天窗口，而是**能够长期陪伴、持续理解并真正把事情推进下去的个人智能基础设施**。

这套探索从本地 Agent Runtime 出发：让记忆、上下文、任务、工具、环境感知和外部世界的连接能够在同一个可掌控的工作空间里协作；再以统一的模型协议网关隔离厂商差异，用知识图谱强化智能体的检索与长期记忆，以 Android 客户端把这段关系带进口袋，并把能力延伸到真实设备与嵌入式硬件。

我喜欢把复杂系统拆成边界清晰、可以独立维护的模块：**通过 API 和明确协议协作，而不是把所有东西堆进同一个仓库。**

```mermaid
flowchart TB
    gateway("Kemo Provider Gateway")
    agent("kemo-agent")
    kg("kemo-graph 知识图谱")
    app("kemo-agent-app Android 客户端")
    docs("文档与知识：kemo-agent-doc")
    hardware("硬件能力：Raspberry Pi · STM32 · ESP32")
    embodied("具身智能：SO-ARM101 · LeRobot · VLA")

    gateway --> agent
    docs --- agent
    agent --> kg
    agent --> app
    agent --> hardware
    agent --> embodied
```

- **Kemo Provider Gateway**：多厂商模型、多模态与计量。
- **kemo-agent**：记忆、任务、子代理、工具、感知、扩展与多入口交互。
- **kemo-graph 知识图谱**：为智能体提供结构化知识检索，强化 RAG 与长期记忆。
- **kemo-agent-app**：Android 生态客户端，通过 kemo_bridge 互联桥接服务把对话、任务与文件装进口袋。
- **硬件能力**：通过独立技能包和协议连接 Raspberry Pi、STM32 与 ESP32。
- **具身智能**：机械臂采集真机数据，训练视觉-语言-动作策略，把决策链路从屏幕延伸到物理执行。

---

## 最近在做

- **具身智能与 VLA 策略**：用 SO-ARM101 六轴机械臂配合 LeRobot 采集真机抓取数据，云端训练 ACT 与 SmolVLA 策略，再回到本机做真机推理与推理频率调优。目标不是「能抓一次」，而是让策略真正使用语言与视觉——在有多余物体的桌面上按指令选择目标，而不是只记住位置先验。
- **数据质量优先**：抓取失败大多不是模型不够大，而是采集覆盖不足。我在做物体初始位置的空间覆盖与颜色均衡分析，用「先看数据缺口、再决定采哪一轮」的方式减少无效训练。
- **能力标准化**：把硬件与系统能力封装成 Agent 可直接调用的技能包与拓展（树莓派 GPIO、串口协议、远程维护、桌面操控），让「智能体连上真实设备」变成装配问题，而不是每个项目重写一遍。
- **长期记忆与知识**：继续打磨记忆生命周期、上下文压缩和知识分类检索；3.1.0 已把在线整理扩展到四层，并按来源版本管理热画像失效，3.2.0 起执行归因贯通根执行标识并与用量双向关联。
- **可靠任务执行**：完善任务计划租约、会话写入锁与暂停恢复边界，让后台执行、手工补记和主对话互不覆盖。
- **Agent 工作流与规则治理**：完善 Kemo Flow 的检查点恢复、安全重放与崩溃接续；围绕 Codex 6.3 Astra 调研技能、AGENTS.md、上下文与持续执行的最佳实践。
- **文档与可复现**：把踩过的每一类坑（帧率被可视化拖垮、执行粒度与迟滞死锁、版本迁移差异）沉淀成可复现的笔记和命令，而不是只留在一次对话里。

---

## 核心项目

| 项目 | 定位 | 当前进展 |
|:--|:--|:--|
| [**kemo-agent**](https://github.com/kesepain-KE/kemo-agent) | 面向个人智能基础设施的本地多用户 Agent Runtime | `3.1.0`：记忆在线维护覆盖四层，热画像按来源版本分段失效；新增请求级 Token 用量库，按会话、轮次、工具与子任务记账；任务计划加入持久租约与会话写入锁。CardStream 升级 v11，Bridge 移动接口与 App 归档会话重开同步完善，Release ZIP、npm 与 GHCR 渠道均已发布，Apache-2.0 开放源码。 |
| [**kemo-adapter-api**](https://github.com/kesepain-KE/kemo-adapter-api) | Kemo Provider Gateway，多厂商模型协议网关 | `2.3.2`（当前源码）：原生 reasoning 回放、严格的 Chat 终态与持续运行遥测；继续承载多厂商模型发现、流式响应、工具调用、多模态 Asset 与 Token 计量，支撑 Kemo Protocol 2.0。 |
| [**kemo-graph**](https://github.com/kesepain-KE/kemo-graph) | kemo 生态知识图谱与文档检索服务 | `2.0.0`：把教学资料、文档与笔记构建为图谱 + RAG，为智能体提供结构化检索；后端按领域拆分为独立门面，协议默认升级到 2.0，支持图谱节点与关系直接创建、原始文件与图谱产物并列浏览。 |
| [**kemo-agent-app**](https://github.com/kesepain-KE/kemo-agent-app) | kemo-agent 的 Android 生态客户端 | `2.2.1`（最新正式 Release）：旧对话续发、启动加载与聊天交互动效完善；连接 kemo-agent 与 Kemo 网关，在手机上继续对话、任务、文件、拓展感知与智能体配置，支持多账号离线切换。 |
| [**kemo-agent-doc**](https://github.com/kesepain-KE/kemo-agent-doc) | kemo-agent 的 VitePress 文档站 | 已同步 3.2.0 的安装、配置、使用与扩展开发文档；[在线文档](https://kesepain-ke.github.io/kemo-agent-doc/)。 |
| [**kemo-flow-heavy**](https://github.com/kesepain-KE/kemo-flow-heavy) | Rust 工作流宿主、Studio 工作台与桌面发行版 | `0.2.1`：已正式发布，聚焦可恢复工作流、检查点、安全重放与桌面运行。 |
| [**raspberry-pi-skill**](https://github.com/kesepain-KE/raspberry-pi-skill) | 面向通用 AI Agent 的树莓派硬件技能包 | 用 `SKILL.md`、JSON Schema 与稳定 CLI 将 GPIO、PWM、设备语义控制和系统状态交给 Agent。 |

### 相关项目

| 项目 | 定位 |
|:--|:--|
| [**votx-agent**](https://github.com/kesepain-KE/votx-agent) | 面向个人部署的 AI Agent 框架（votx 系）：多用户数据隔离、Web UI、CLI、工具调用、任务计划、持久记忆、自我改进、外部消息路由和多模态。 |
| [**llm-adapter-votx**](https://github.com/kesepain-KE/llm-adapter-votx) | votx-agent 的 API 调用适配项目。 |
| [**Step 开放平台**](https://platform.stepfun.com/) | 阶跃星辰模型 API、Studio 与 Step Plan 订阅入口 | 语言、语音与图像模型统一 API；当前官网主推 Step 5、StepAudio 3 Realtime 和 Step Plan。 |

---

## 研究与延伸方向

- **具身智能与 VLA**：从 ACT 到 SmolVLA，研究视觉-语言-动作策略在低成本机械臂上的真机落地——数据采集覆盖、云端训练成本、推理延迟与控制频率，以及「语言条件真的生效了吗」这类必须用实验回答的问题。
- **嵌入式与硬件**：STM32 从标准外设库到寄存器级开发，沿着 GPIO、定时器、总线一步步把底层搞清楚；ESP32 负责把 Wi-Fi 与 Agent 能力接起来，让智能体在现实世界里能感知、也能执行。
- **ARM 与边缘部署**：把智能体放到随身设备、树莓派和服务器上，验证在内存、算力、网络都不理想时哪些设计仍然成立。
- **长期智能体**：持续打磨记忆生命周期、可恢复上下文、可控任务编排，以及本地优先的数据边界。
- **学习方式**：先建立可运行的最小闭环，再用实测数据修正认知——社区经验只作为方向参考，最终结论以自己的实测为准。

---

## 设计信念

> 真正长期的智能关系，不应依赖一次精彩的回答，而应来自无数次可靠、克制且连续的协作。

- **本地优先，数据可掌控**：对话、记忆、知识、任务和文件应由使用者查看、备份和迁移。
- **边界优先，模块独立**：核心框架、网关、文档和硬件能力各自独立，通过稳定协议连接。
- **能力增长不等于失去控制**：复杂任务先形成可理解、可干预的计划；自动化也要保留确认、暂停与回溯的权利。
- **从软件走向物理世界**：AI 的价值不只在屏幕里，也在于能否安全、可靠地理解环境并连接真实设备。
- **持续学习，尊重基础**：从 Python、协议与系统设计，到 MCU 寄存器和硬件引脚，耐心把每一层原理弄清楚。

---

## 我的工作方式

- **够用就好**：反对过度工程，不为"未来可能"提前堆砌功能。
- **文档先行**：先想清楚架构与边界条件，再动手写代码。
- **内核思维**：把 kemo-agent 当作一个长期运行的系统内核来打磨，而不是一次性脚本。
- **标准化接口，不预制连接**：基础设施提供协议与骨架，具体连接交给使用方。
- **可靠性优先于智能度**：能精确执行就不加戏，能力范围外诚实说不知道。
- **成本是设计约束**：上下文、记忆与感知的开销，和功能一样被认真对待。
- **诚实直接**：基于证据的反馈，不写空洞的大词。

---

## 技术地图

<div align="center">

<img src="https://skillicons.dev/icons?i=python,pytorch,opencv,c,cpp,kotlin,fastapi,react,ts,vite,nodejs,docker,sqlite,git,linux,bash,cmake&perline=17" alt="Python, PyTorch, OpenCV, C, C++, Kotlin, FastAPI, React, TypeScript, Vite, Node.js, Docker, SQLite, Git, Linux, Bash, CMake" />

<br><br>

<img src="https://img.shields.io/badge/✨%20AI%20Agent-Architecture-168AAD?style=for-the-badge" alt="AI Agent Architecture" />
<img src="https://img.shields.io/badge/✦%20Protocol%20Gateway-Kemo-2A7F9E?style=for-the-badge" alt="Kemo Protocol Gateway" />
<img src="https://img.shields.io/badge/🤖%20Embodied%20AI-VLA%20·%20LeRobot-3B7A8C?style=for-the-badge" alt="Embodied AI and VLA" />
<img src="https://img.shields.io/badge/⚡%20Embedded-STM32%20%2F%20ESP32-2F7E8D?style=for-the-badge" alt="STM32 and ESP32" />
<img src="https://img.shields.io/badge/★%20Hardware-Raspberry%20Pi-4A8C82?style=for-the-badge" alt="Raspberry Pi" />

</div>

---

## GitHub 活动

<div align="center">
  <img src="https://github-readme-streak-stats-eight.vercel.app/?user=kesepain-KE&theme=tokyonight&hide_border=true" width="75%" alt="kesepain GitHub contribution streak" />
</div>

---

<div align="center">

如果你也在关注长期记忆、可控智能体、多模型协议、个人 AI 基础设施，或是 AI 与嵌入式硬件、具身智能和 VLA 的结合，欢迎来交流。

[GitHub Profile](https://github.com/kesepain-KE) · [kemo-agent](https://github.com/kesepain-KE/kemo-agent) · [Online Docs](https://kesepain-ke.github.io/kemo-agent-doc/)

<a href="https://github.com/kesepain-KE">
  <img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:0095B3,45:256D84,100:183B4E&height=120&section=footer&animation=twinkling" alt="footer" />
</a>

</div>
