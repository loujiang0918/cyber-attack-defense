# 学习仓库首次搭建 实施计划

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 按设计文档 `docs/superpowers/specs/2026-12-04-red-team-learning-repo-design.md` 搭起学习仓库：README、AGENTS.md、两个模板、阶段 0 的四个引导页和四个空笔记。

**Architecture:** 纯 Markdown 仓库，没有程序代码。README 是大纲和进度的唯一来源；引导页由 AI 写，复盘笔记由学习者写。每个文件的完整内容写在本计划里，放在 `<!-- FILE: 路径 -->` 标记之后，用一条 awk 命令从本计划里原样提取成文件，保证文件和计划一字不差。验收用 Git Bash 下的 grep 和 diff 检查内部链接、文件结构，以及 README 与设计文档是否一致。

**Tech Stack:** Markdown、Git Bash（awk、sed、grep、diff）、本地 git。

**执行约定：** 所有命令都在仓库根目录 `D:\code\cyber-attack-defense` 下用 Git Bash 执行。每次 Bash 调用都是新的 shell，所以用到提取命令的步骤都自带函数定义。这个环境里的 `grep` 是 ugrep，输出带 CRLF 行尾；grep 的输出在参与 diff 或被当作路径读取之前，先用 `tr -d '\r'` 去掉行尾的 `\r`。

**外部链接：** 引导页里的 22 个外部链接已在 2026-12-04 逐个打开核实，清单见任务 4 的 Step 3。

---

### Task 1: 模板

**Files:**
- Create: `templates/guide.md`（引导页模板，七节）
- Create: `templates/note.md`（复盘笔记模板，八节）

- [ ] **Step 1: 运行结构检查，确认现在不通过**

Run:
```bash
mkdir -p templates && grep -c '^## ' templates/guide.md
```
Expected: `grep: templates/guide.md: No such file or directory`，退出码非 0。

- [ ] **Step 2: 从计划里提取两个模板文件**

Run:
```bash
plan=docs/superpowers/plans/2026-12-04-learning-repo-bootstrap.md
extract() { awk -v target="$1" '
  /^<!-- FILE: / { path=$0; sub(/^<!-- FILE: /, "", path); sub(/ -->$/, "", path); want=(path==target); next }
  want && /^```/ { inblock=1; want=0; next }
  inblock && /^```/ { inblock=0; next }
  inblock { print > path }
' "$plan"; }
extract templates/guide.md
extract templates/note.md
```
Expected: 无输出。

<!-- FILE: templates/guide.md -->
```markdown
# <编号> <模块标题>

## 为什么学这个
<2–4 句：它在真实攻击里的位置，学完能做什么>

## 先备概念
- [ ] <概念>（不懂的话先看：<链接或仓库内文件>）

## 学习材料
- 官方：<英文原文链接>
- 中文辅助：<链接；没有可靠来源就写"暂无，可用浏览器翻译">

## 实验任务
- [ ] <具体的实验或任务>

## 完成标准
- <可检验的标准>

## 自测题
1. <问题>
2. <问题>
3. <问题>

## 卡住了怎么办
卡住超过 20 分钟：向 AI 要提示（不要答案）→ 仍不行再看官方解法 → 把"我为什么没想到"写进笔记的实验记录。
```

<!-- FILE: templates/note.md -->
```markdown
# <编号> <模块标题> 复盘

## 1. 原理
（用自己的话，不抄原文）

## 2. 术语对照
（中文 | 英文 | 一句话解释）

## 3. 实验记录
（每个实验：目标 / 思路 / 关键请求与响应 / 卡点 / 怎么解决）

## 4. 防御视角
（这个漏洞或问题怎么修）

## 5. 自测题作答

## 6. 遗留问题
（想问 AI 的）

## 7. 参考链接

## 8. AI 反馈
（AI 检查笔记后写在这里，学习者不用填）
```

- [ ] **Step 3: 运行结构检查，确认通过**

Run:
```bash
grep -c '^## ' templates/guide.md; grep -c '^## [1-8]\. ' templates/note.md
```
Expected:
```
7
8
```

- [ ] **Step 4: Commit**

Run:
```bash
git add templates && git commit -m "feat: add guide and note templates"
```
Expected: 一行提交摘要，`[main xxxxxxx] feat: add guide and note templates`。

---

### Task 2: AGENTS.md

**Files:**
- Create: `AGENTS.md`（给 AI 的协作约定，ZCode 自动读取）

- [ ] **Step 1: 运行内容检查，确认现在不通过**

Run:
```bash
test -f AGENTS.md && grep -c -E '开始下一个主题|检查笔记|portswigger\.net' AGENTS.md
```
Expected: 无输出，退出码非 0。

- [ ] **Step 2: 从计划里提取 AGENTS.md**

Run:
```bash
plan=docs/superpowers/plans/2026-12-04-learning-repo-bootstrap.md
extract() { awk -v target="$1" '
  /^<!-- FILE: / { path=$0; sub(/^<!-- FILE: /, "", path); sub(/ -->$/, "", path); want=(path==target); next }
  want && /^```/ { inblock=1; want=0; next }
  inblock && /^```/ { inblock=0; next }
  inblock { print > path }
' "$plan"; }
extract AGENTS.md
```
Expected: 无输出。

<!-- FILE: AGENTS.md -->
```markdown
# 协作约定

这是一个个人学习仓库：兴趣驱动的红队方向学习，方式是"在线靶场 + 本地笔记"。大纲和进度在 `README.md`，设计文档在 `docs/superpowers/specs/`。

## 学习者

- 兴趣驱动，方向是红队，没有求职或实战目标，时间投入不固定
- 有基本编程基础；计算机网络学过但较浅；没用过抓包或代理工具；Linux 命令行按零基础对待
- 使用 Windows，不能使用 Docker；阶段 0–1 全部在线完成
- 英文材料的接受度待定：引导页同时给英文原文和中文辅助

## 文件约定

- `README.md`：大纲和进度表，是进度的唯一来源
- `<阶段目录>/<模块>.md`：引导页，AI 写，结构照 `templates/guide.md`
- `<阶段目录>/notes/<模块>.md`：复盘笔记，学习者写，结构照 `templates/note.md`
- 文件名和目录名用英文，内容用中文
- 阶段目录走到才建，不建空占位

## AI 的职责

- **"开始下一个主题"**（也可以指定编号）：把该模块的状态改为"进行中"，按模板写引导页和空笔记文件（已存在的跳过），更新 README 的"现在做什么"和进度
- **"检查笔记"**：对照引导页的完成标准和自测题逐项核对，反馈写进笔记第 8 节。完成标准全部满足、自测题没有理解性错误才算达标；达标后把状态改为"已完成"并更新进度
- 回答概念问题时，结合学习者正在做的实验

## 约定

- 学习者卡住时先给提示，不直接给实验答案；不替学习者写复盘笔记
- 调整阶段 2–4 的模块时，回到设计文档第 3 节的参考和"不包含的内容"核对一遍：新加的技术要么进模块，要么进"不包含"清单并写明原因。改动同步到 `README.md` 和本文件
- 新增外部链接前先打开核实。Burp Suite 只从 portswigger.net 下载，搜索会搜到冒牌的中文官网
- 法律条文以官方原文为准，先核对是不是现行版本，条文的序号会随修法变化
- 练习只在靶场或自有环境里进行
```

- [ ] **Step 3: 运行内容检查，确认通过**

Run:
```bash
grep -c -E '开始下一个主题|检查笔记|portswigger\.net' AGENTS.md
```
Expected:
```
3
```

- [ ] **Step 4: Commit**

Run:
```bash
git add AGENTS.md && git commit -m "feat: add AGENTS.md collaboration conventions"
```
Expected: 一行提交摘要，`[main xxxxxxx] feat: add AGENTS.md collaboration conventions`。

---

### Task 3: README

**Files:**
- Create: `README.md`（大纲与进度，仓库入口）

- [ ] **Step 1: 运行模块计数，确认现在不通过**

Run:
```bash
test -f README.md && grep -c -E '^\| [0-4]\.[0-9]+ \|' README.md
```
Expected: 无输出，退出码非 0。

- [ ] **Step 2: 从计划里提取 README.md**

Run:
```bash
plan=docs/superpowers/plans/2026-12-04-learning-repo-bootstrap.md
extract() { awk -v target="$1" '
  /^<!-- FILE: / { path=$0; sub(/^<!-- FILE: /, "", path); sub(/ -->$/, "", path); want=(path==target); next }
  want && /^```/ { inblock=1; want=0; next }
  inblock && /^```/ { inblock=0; next }
  inblock { print > path }
' "$plan"; }
extract README.md
```
Expected: 无输出。

<!-- FILE: README.md -->
```markdown
# 网络攻防学习仓库（红队方向）

个人学习仓库，方向是红队。学习方式是"在线靶场 + 本地笔记"：主线是在线靶场里的动手实验，遇到需要的概念就地补。大纲不设时间目标，按完成标准推进。

## 现在做什么

→ 0.1 法律与安全边界：读 [00-start/ethics.md](00-start/ethics.md)

## 阶段总览

| 阶段 | 主题 | 所需环境 | 进度 | 学完能做到 |
|---|---|---|---|---|
| 0 | 起步 | 在线 | 0/4 | 守住法律边界，装好工具，看懂 HTTP，会用基本的 Linux 命令 |
| 1 | Web 漏洞基础 | 在线 | 0/15 | 独立发现并利用常见的 Web 漏洞 |
| 2 | 基础攻击与单机渗透 | Kali 攻击机（形式到时再选） | 0/12 | 在局域网里截获流量；从一台只给 IP 的机器打到最高权限 |
| 3 | 域渗透 | 本地多机靶场 | 0/6 | 从一台边界主机出发，拿下整个 Windows 域 |
| 4 | 红队作战技术 | 本地对抗靶场 | 0/7 | 用 C2 框架组织一次完整的红队行动，并尽量不被发现 |

总进度：已完成 0 / 44 个模块

## 完整大纲

关键词是举例，不是穷尽。阶段 2–4 只列到模块一级，细目在进入该阶段时补充。

### 阶段 0 · 起步

这一阶段的"内容"一列是完成标准。

| 编号 | 模块 | 内容 | 状态 | 引导页 | 笔记 |
|---|---|---|---|---|---|
| 0.1 | 法律与安全边界 | 能说出哪些行为在中国法律下属于犯罪，并说明为什么只能在靶场和自有环境里练习 | 进行中 | [ethics.md](00-start/ethics.md) | [ethics.md](00-start/notes/ethics.md) |
| 0.2 | HTTP 最小集 | 能逐行解释一次请求和响应，说清 Cookie 的作用 | 未开始 | [http.md](00-start/http.md) | [http.md](00-start/notes/http.md) |
| 0.3 | Burp Suite 入门 | 拦截一次自己发出的请求，修改后重放，能解释看到的每一行，并能说出 Burp 在浏览器和服务器之间扮演什么角色 | 未开始 | [burp.md](00-start/burp.md) | [burp.md](00-start/notes/burp.md) |
| 0.4 | Linux 命令行入门 | 完成 OverTheWire Bandit 第 0–10 关 | 未开始 | [linux.md](00-start/linux.md) | [linux.md](00-start/notes/linux.md) |

### 阶段 1 · Web 漏洞基础

主教材是 PortSwigger Web Security Academy，先服务端、后客户端。每个漏洞模块的完成标准：做完引导页列出的实验（Apprentice 难度），并写出一篇复盘笔记。

| 编号 | 模块 | 状态 | 引导页 | 笔记 |
|---|---|---|---|---|
| 1.1 | SQL 注入 | 未开始 | — | — |
| 1.2 | 认证漏洞 | 未开始 | — | — |
| 1.3 | 路径穿越 | 未开始 | — | — |
| 1.4 | 文件包含 | 未开始 | — | — |
| 1.5 | 命令注入 | 未开始 | — | — |
| 1.6 | 业务逻辑漏洞 | 未开始 | — | — |
| 1.7 | 信息泄露 | 未开始 | — | — |
| 1.8 | 访问控制 | 未开始 | — | — |
| 1.9 | 文件上传漏洞 | 未开始 | — | — |
| 1.10 | SSRF | 未开始 | — | — |
| 1.11 | XXE 注入 | 未开始 | — | — |
| 1.12 | XSS | 未开始 | — | — |
| 1.13 | CSRF | 未开始 | — | — |
| 1.14 | CORS 与点击劫持 | 未开始 | — | — |
| 1.15 | 阶段串联复盘：把所有漏洞放进"一次完整攻击"的框架重看一遍，并用 PortSwigger 的 Mystery labs 做不提示漏洞类型的混合练习 | 未开始 | — | — |

优先级：CSRF 和 CORS 与红队目标的关系较弱，ATT&CK 的初始访问战术里没有以它们命名的技术。时间有限时可以在 XSS 之后先跳过，回头再补。

### 阶段 2 · 基础攻击与单机渗透

| 编号 | 模块 | 内容 | 状态 | 引导页 | 笔记 |
|---|---|---|---|---|---|
| 2.1 | 基础补强 | 渗透测试流程、网络协议进阶、Linux 进阶、脚本入门、密码学基础（编码、哈希、加密的区别） | 未开始 | — | — |
| 2.2 | Windows 基础 | Windows 命令行、PowerShell、Windows 内部机制 | 未开始 | — | — |
| 2.3 | 信息收集 | 被动收集（OSINT、DNS、泄露凭据）、Nmap 扫描、Web 内容发现（目录与参数模糊测试、技术指纹）、服务枚举 | 未开始 | — | — |
| 2.4 | 漏洞评估 | 漏洞扫描、结果研判 | 未开始 | — | — |
| 2.5 | 网络攻击 | 中间人攻击（ARP 缓存投毒、DHCP 欺骗、DNS 欺骗）、流量嗅探、DoS 概念 | 未开始 | — | — |
| 2.6 | 口令攻击 | 在线爆破、口令喷洒、哈希破解 | 未开始 | — | — |
| 2.7 | 漏洞利用与 Shell | 公开漏洞利用（CVE 与漏洞库检索）、Metasploit、Payload 基础、反弹 Shell | 未开始 | — | — |
| 2.8 | 常见服务与应用攻击 | FTP、SMB、RDP 等常见服务；Git 泄露、Tomcat、Jenkins、WordPress 等常见应用；VPN 等边界设备（了解为主） | 未开始 | — | — |
| 2.9 | 后渗透基础 | 本地信息收集、文件传输 | 未开始 | — | — |
| 2.10 | Linux 提权 | SUID、sudo 配置、计划任务等常见提权路径 | 未开始 | — | — |
| 2.11 | Windows 本地提权 | 错误配置、服务权限、UAC 绕过 | 未开始 | — | — |
| 2.12 | 综合靶机实战 | 独立完成若干台入门难度的靶机 | 未开始 | — | — |

### 阶段 3 · 域渗透

| 编号 | 模块 | 内容 | 状态 | 引导页 | 笔记 |
|---|---|---|---|---|---|
| 3.1 | 域基础与域内枚举 | 域的概念、Kerberos 认证流程、域内信息收集 | 未开始 | — | — |
| 3.2 | 攻入域 | LLMNR/NBT-NS 投毒、NTLM 中继（中间人攻击在域环境里的应用）、口令喷洒（2.6 的技术用于域账号）、AS-REP 与 Kerberoasting | 未开始 | — | — |
| 3.3 | 内网移动 | 代理、隧道、端口转发 | 未开始 | — | — |
| 3.4 | 凭证获取与横向移动 | 凭证转储、哈希传递、票据传递、常见的横向移动方式 | 未开始 | — | — |
| 3.5 | 域内提权与拿下域控 | 委派攻击、GPO 与 ACL 滥用 | 未开始 | — | — |
| 3.6 | 综合内网靶场演练 | 完整走一遍"从边界主机到域控" | 未开始 | — | — |

### 阶段 4 · 红队作战技术

| 编号 | 模块 | 内容 | 状态 | 引导页 | 笔记 |
|---|---|---|---|---|---|
| 4.1 | 红队基础 | 红队与渗透测试的区别、行动流程、交战规则与授权边界、OPSEC、威胁情报与对手模拟 | 未开始 | — | — |
| 4.2 | C2 框架 | 基础设施搭建、监听器、Payload、会话管理 | 未开始 | — | — |
| 4.3 | 初始访问 | 钓鱼（邮件、短信、语音）与社会工程、对抗性中间人钓鱼（AiTM，窃取会话 Cookie）、客户端攻击、武器化（恶意文档、载荷、基础免杀） | 未开始 | — | — |
| 4.4 | 权限维持 | Windows 本地持久化、域内持久化、Linux 持久化 | 未开始 | — | — |
| 4.5 | 免杀与防御规避 | AV/EDR 规避、混淆、内存加载、进程注入、应用白名单绕过、运行时检测规避、Living Off the Land、规避日志与监控、削弱防御；网络层的防火墙出口过滤、IDS/IPS 与沙箱规避（先备：Windows API 与 C# 基础） | 未开始 | — | — |
| 4.6 | 数据收集与外传 | 收集目标数据、隐蔽的外传通道 | 未开始 | — | — |
| 4.7 | 对抗演练与复盘 | 证据留存、以"证明影响"为终点的完整演练、ATT&CK 映射、行动报告 | 未开始 | — | — |

### 不在这条大纲里的内容

| 内容 | 原因 |
|---|---|
| PortSwigger 未列入的其它主题（竞态条件、NoSQL 注入、API 测试、Web 缓存欺骗、WebSocket、DOM 型漏洞，以及反序列化、SSTI、JWT、OAuth、GraphQL、原型污染、请求走私、Host 头攻击、Web 缓存投毒、Web LLM 攻击、MCP 服务器漏洞、Essential skills） | 学完阶段 1 后按兴趣扩展 |
| 二进制漏洞利用（缓冲区溢出等）与逆向工程 | 单独的方向，红队入门不需要 |
| 无线攻击与物理渗透（含 ATT&CK 初始访问里的 Wi-Fi 网络、硬件、可移动介质） | 需要专用硬件或到场，单独的细分方向 |
| 供应链攻击、水坑攻击、内容注入、利用可信关系 | ATT&CK 初始访问战术里的小众技术。4.3 只讲钓鱼、客户端攻击和公开应用漏洞这几条主线 |
| 云、移动端、工控 | 单独的方向。PEN-200 讲 AWS，这里不学 |
| DoS / DDoS | 红队演练通常禁止破坏可用性，只在 2.5 讲概念 |
| 蓝队与应急响应技能 | 本仓库只做红方；防御知识只在每篇笔记的"防御视角"一节顺带涉及 |

## 怎么用这个仓库

一轮学习的循环：

1. 你说"开始下一个主题"（也可以指定编号），AI 把这个模块的状态改为进行中，写好引导页和空笔记。
2. 你照着引导页学、做实验、写笔记。
3. 你说"检查笔记"，AI 对照完成标准和自测题核对，把反馈写进笔记第 8 节。
4. 达标后，模块的状态改为已完成；不达标，AI 列出要补的内容。

约定：

- 卡住超过 20 分钟，先向 AI 要提示（不是答案）；仍不行再看官方解法，并把"我为什么没想到"写进笔记的实验记录。
- 笔记必须用自己的话写。AI 不替你写复盘笔记，也不直接给实验答案。
- 练习只在靶场或自有环境里进行。
- 路线随时可调，改动会同步到 `README.md` 和 `AGENTS.md`。

设计依据见[设计文档](docs/superpowers/specs/2026-12-04-red-team-learning-repo-design.md)。
```

- [ ] **Step 3: 运行模块计数，确认通过**

Run:
```bash
grep -c -E '^\| [0-4]\.[0-9]+ \|' README.md; grep -c -E '^\| [0-4]\.[0-9]+ \|.*\| 进行中 \|' README.md; grep -c -E '^\| [0-4]\.[0-9]+ \|.*\| 未开始 \|' README.md
```
Expected:
```
44
1
43
```

- [ ] **Step 4: Commit**

Run:
```bash
git add README.md && git commit -m "feat: add README with the learning outline and progress"
```
Expected: 一行提交摘要，`[main xxxxxxx] feat: add README with the learning outline and progress`。

---

### Task 4: 阶段 0 的四个引导页

**Files:**
- Create: `00-start/ethics.md`（0.1 法律与安全边界）
- Create: `00-start/http.md`（0.2 HTTP 最小集）
- Create: `00-start/burp.md`（0.3 Burp Suite 入门）
- Create: `00-start/linux.md`（0.4 Linux 命令行入门）

- [ ] **Step 1: 运行结构检查，确认现在不通过**

Run:
```bash
mkdir -p 00-start && diff <(grep '^## ' templates/guide.md) <(grep '^## ' 00-start/ethics.md)
```
Expected: `grep: 00-start/ethics.md: No such file or directory`，并且 diff 列出七行差异。

- [ ] **Step 2: 从计划里提取四个引导页**

Run:
```bash
plan=docs/superpowers/plans/2026-12-04-learning-repo-bootstrap.md
extract() { awk -v target="$1" '
  /^<!-- FILE: / { path=$0; sub(/^<!-- FILE: /, "", path); sub(/ -->$/, "", path); want=(path==target); next }
  want && /^```/ { inblock=1; want=0; next }
  inblock && /^```/ { inblock=0; next }
  inblock { print > path }
' "$plan"; }
extract 00-start/ethics.md
extract 00-start/http.md
extract 00-start/burp.md
extract 00-start/linux.md
```
Expected: 无输出。

<!-- FILE: 00-start/ethics.md -->
```markdown
# 0.1 法律与安全边界

## 为什么学这个

从这里开始学的每一种技术，用在别人的系统上都可能构成犯罪。"只是试试""没有恶意""发现漏洞后告诉他"都不能让未经授权的访问变成合法行为。靶场之所以可以放手去打，是因为平台把自己的环境授权给了你。

学完这一课，你能判断一个练习环境是否可以合法地动手，并能说清越界的后果。

## 先备概念

- [ ] 授权：系统所有者明确允许你测试，并且说清了范围（测哪些地址、用哪些手段、在什么时间）。
- [ ] 靶场：专门用来练习的环境，平台已经授权用户对它攻击。
- [ ] "违反国家规定"：刑法条文里这个短语的意思是没有合法依据地做某件事。

## 学习材料

官方原文，都是中文：

- 《中华人民共和国刑法》第二百八十五条、第二百八十六条、第二百八十七条之一、第二百八十七条之二。全文见[国家税务总局政策法规库](https://fgk.chinatax.gov.cn/zcfgk/c100009/c5212248/content.html)，已含刑法修正案（十二）。也可以在[国家法律法规数据库](https://flk.npc.gov.cn/)搜"中华人民共和国刑法"。
- 《中华人民共和国网络安全法》第二十九条、第六十六条。全文见[网信办公布的修正后版本](https://www.cac.gov.cn/2025-12/29/c_1768735112911946.htm)。这部法律在 2025 年 10 月 28 日修正，[修正决定](https://www.cac.gov.cn/2025-10/29/c_1763461514768457.htm)自 2026 年 1 月 1 日起施行，条文的顺序调整过。网上许多文章按修正前的编号引用那条禁止性规定，当时它是第二十七条，现在是第二十九条。
- 最高人民法院、最高人民检察院《关于办理危害计算机信息系统安全刑事案件应用法律若干问题的解释》：它规定了刑法里"情节严重"的门槛。可以先读[最高法官网的答记者问](https://www.court.gov.cn/zixun/xiangqing/7493.html)。

中文辅助：上面的材料已经是中文。读法条吃力时，先做下面的任务一和任务二，自己整理出白话对照，再回原文核对。

## 实验任务

- [ ] 通读刑法第二百八十五条、第二百八十六条的每一款。在笔记第 3 节做一张表：这一款禁止做什么，最高判多久。
- [ ] 通读网络安全法第二十九条和第六十六条。在笔记第 3 节记下：同样的行为不构成犯罪时，会受到什么行政处罚。
- [ ] 从答记者问里找出"情节严重"的两个门槛，记进笔记第 3 节。
- [ ] 列出你打算用来练习的环境（PortSwigger 的实验、OverTheWire 等）。逐个打开它的服务条款或使用说明，找到它对"用户可以攻击什么"的说明，把链接和原句记进笔记第 7 节。找不到明确说明的，写进笔记第 6 节。
- [ ] 写下三条你自己的练习规则，例如"只对靶场给的地址发包"。记进笔记第 1 节。
- [ ] 在笔记第 4 节写：一家公司要请人测试自己的系统，授权书里应该写清哪些内容。

## 完成标准

- 能说出至少四类属于犯罪的行为，并说出对应的条文。
- 能说出不构成犯罪时的行政处罚。
- 能说明为什么只能在靶场和自有环境里练习。
- 笔记里有你自己写下的三条练习规则。

## 自测题

1. 有人说"我只是进那个系统看了一下，什么都没改"。按刑法第二百八十五条，这种行为有没有风险？
2. 把一个专门用来入侵的工具分享给别人，自己从没用过。刑法和网络安全法里各有没有对应的条款？
3. 刑法第二百八十七条之一惩罚的是哪三类行为？建一个群专门教人入侵别人的系统，算不算其中之一？
4. PortSwigger 的实验可以放手打，随便找的一个网站不行。两者的区别在哪？
5. 非法控制 20 台别人的服务器，算不算"情节严重"？

## 卡住了怎么办

卡住超过 20 分钟：向 AI 要提示（不要答案）→ 仍不行再看官方解法 → 把"我为什么没想到"写进笔记的实验记录。
```

<!-- FILE: 00-start/http.md -->
```markdown
# 0.2 HTTP 最小集

## 为什么学这个

Web 上的攻击，到最后几乎都落在"改一个 HTTP 请求"上：把参数换成别的值、加一个头、换一条路径。阶段 1 的每个漏洞，都要在请求和响应里看出来，Burp 给你看的也是这些文本。

学完这一课，打开任意一次请求和响应，你都能说出每一行的作用。

## 先备概念

- [ ] 客户端和服务器：浏览器发出请求，服务器返回响应。
- [ ] URL 的组成：协议、主机名、路径、查询参数。

## 学习材料

官方，都是中文：

- [HTTP 概述](https://developer.mozilla.org/zh-CN/docs/Web/HTTP/Overview)
- [HTTP 消息](https://developer.mozilla.org/zh-CN/docs/Web/HTTP/Messages)：请求和响应的结构
- [HTTP 响应状态码](https://developer.mozilla.org/zh-CN/docs/Web/HTTP/Status)
- [HTTP Cookie](https://developer.mozilla.org/zh-CN/docs/Web/HTTP/Cookies)

中文辅助：上面的材料已经是中文。

## 实验任务

- [ ] 读完上面四篇，重点看"HTTP 消息"里的请求示例和响应示例。
- [ ] 用浏览器抓一次请求。Chrome 或 Edge 里按 F12，切到"网络"（Network）面板，勾选"保留日志"，刷新页面，点列表里的第一条请求，查看"标头"（Headers）和"响应"（Response）。
- [ ] 把这一次请求和响应完整复制到笔记第 3 节，逐行加注释：这一行是什么，谁发的，起什么作用。请求行、Host、User-Agent、Cookie、Accept 都要说清楚，状态码要说出它属于哪一类。
- [ ] 找一个登录后会记住你的网站，观察响应里的 Set-Cookie 和后面请求里的 Cookie。在笔记第 3 节写清：这个 Cookie 在帮服务器记住什么。
- [ ] 在笔记第 4 节写：Cookie 带上 HttpOnly 和 Secure，分别是在防什么。

## 完成标准

- 能逐行解释一次请求和响应。
- 能说出 200、301、302、401、403、404、500 各表示什么。
- 能说清 Cookie 的作用：它从哪里来，为什么要随每一次请求带回去。

## 自测题

1. GET 和 POST 的请求体有什么不同？登录为什么通常用 POST？
2. HTTP 是无状态的，服务器怎么知道两次请求来自同一个人？
3. 收到 302 之后，浏览器通常会做什么？
4. 把请求里的 Cookie 头删掉再发出去，服务器会怎样对待这个请求？
5. Host 头的作用是什么？User-Agent 可以没有吗？

## 卡住了怎么办

卡住超过 20 分钟：向 AI 要提示（不要答案）→ 仍不行再看官方解法 → 把"我为什么没想到"写进笔记的实验记录。
```

<!-- FILE: 00-start/burp.md -->
```markdown
# 0.3 Burp Suite 入门

## 为什么学这个

Burp Suite 是 Web 渗透里最常用的工具。它是一个拦截代理：浏览器不再直接连服务器，而是先把请求交给 Burp，由 Burp 转发给服务器，再把响应转回来。你站在了浏览器和服务器中间，经过的每一个请求都看得见，也改得动。

这也是你第一次处在"中间人"的位置上。HTTPS 本来是用来防中间人的，Burp 能看到内容，是因为你让浏览器信任了它。弄懂这一点，后面学中间人攻击时会轻松很多。

## 先备概念

- [ ] HTTP 请求和响应的结构（0.2）。
- [ ] 代理：替浏览器转发请求的中间程序。

## 学习材料

官方，英文：

- [下载 Burp Suite Community Edition](https://portswigger.net/burp/communitydownload)：免费版，够用。只从这个地址下载。
- [入门教程](https://portswigger.net/burp/documentation/desktop/getting-started)，按顺序做前五节：
  1. [Download and install](https://portswigger.net/burp/documentation/desktop/getting-started/download-and-install)
  2. [Intercept HTTP traffic with Burp Proxy](https://portswigger.net/burp/documentation/desktop/getting-started/intercepting-http-traffic)
  3. [Modifying HTTP requests with Burp Proxy](https://portswigger.net/burp/documentation/desktop/getting-started/modifying-http-requests)
  4. [Set the target scope](https://portswigger.net/burp/documentation/desktop/getting-started/setting-target-scope)
  5. [Reissue requests with Burp Repeater](https://portswigger.net/burp/documentation/desktop/getting-started/reissuing-http-requests)
- [Burp's browser](https://portswigger.net/burp/documentation/desktop/tools/burps-browser)：Burp 自带的浏览器，代理和证书都已经配好。
- [Managing CA certificates](https://portswigger.net/burp/documentation/desktop/tools/proxy/manage-certificates)：想让别的浏览器走 Burp 时再看。
- [Web Security Academy 入门](https://portswigger.net/web-security/getting-started)：阶段 1 的主教材，先认识一下。

中文辅助：暂无经过核实的中文教程，可以用浏览器翻译。

## 实验任务

- [ ] 安装并启动 Burp Suite Community Edition，启动时选"临时项目"（Temporary project）即可。
- [ ] 按"Intercept HTTP traffic"一节，用 Burp 的浏览器拦截一个请求，点 Forward 放行。然后关掉拦截，在 HTTP history 里找到刚才的请求。
- [ ] 按"Modifying HTTP requests"一节，改掉请求里的一个参数再放行。这一节需要先注册 PortSwigger 账号（免费），它会带你打下第一个实验。
- [ ] 按"Set the target scope"一节，把实验的站点加入范围，并在 HTTP history 里只显示范围内的请求。
- [ ] 按"Reissue requests with Burp Repeater"一节，把一个请求发到 Repeater，改参数后点 Send 重放，比较几次响应的差别。
- [ ] 把你拦截、修改、重放的这一次请求复制到笔记第 3 节，逐行加注释。
- [ ] 在笔记第 4 节写：HSTS 和证书固定（certificate pinning）分别在防什么。

## 完成标准

- 拦截一次自己发出的请求，修改后重放。
- 能解释看到的每一行。
- 能说出 Burp 在浏览器和服务器之间扮演什么角色。

## 自测题

1. 打开拦截后网页一直转圈，是哪里卡住了？
2. Burp 为什么能看到 HTTPS 的内容？浏览器为什么愿意信任它？
3. 一个陌生人用同样的办法拦截你和银行网站之间的通信，会在哪一步失败？
4. Repeater 适合做什么？和直接改地址栏相比，它强在哪里？
5. 拦截关掉以后，HTTP history 还会记录请求吗？

## 卡住了怎么办

卡住超过 20 分钟：向 AI 要提示（不要答案）→ 仍不行再看官方解法 → 把"我为什么没想到"写进笔记的实验记录。
```

<!-- FILE: 00-start/linux.md -->
```markdown
# 0.4 Linux 命令行入门

## 为什么学这个

渗透的目标机，以及你以后用的攻击机（Kali），大多是 Linux。拿到一个 shell 之后，你能做的就是敲命令：找文件、看配置、查进程、找有没有可以提权的地方。这一课只求够用：认识十几个最常用的命令，在命令行里不迷路。

学完这一课，连上一台陌生的 Linux 机器后，你知道怎么看清它上面有什么。

## 先备概念

- [ ] 命令行：不用鼠标，靠输入命令操作电脑。
- [ ] SSH：加密地登录另一台机器。你这台电脑的 Git Bash 里已经自带 ssh 命令。

## 学习材料

官方，英文：

- [OverTheWire Bandit](https://overthewire.org/wargames/bandit/)：用 SSH 登录练习机，每一关的答案就是登录下一关的密码。从 [Level 0](https://overthewire.org/wargames/bandit/bandit0.html) 开始，用户名和密码都是 bandit0。
- 登录命令：`ssh bandit.labs.overthewire.org -p 2220`

中文辅助：

- [Linux 101](https://101.lug.ustc.edu.cn/)（中国科学技术大学 Linux 用户协会）。读"一：初识 Linux"、"三：软件安装与文件操作"、"五：用户与用户组、文件权限、文件系统层次结构"。

## 实验任务

- [ ] 在 Git Bash 里用上面的命令登录 Bandit 第 0 关。
- [ ] 依次通过第 0 到第 10 关。每一关先读 Level Goal，再自己动手。
- [ ] 每过一关，在笔记第 3 节记下：这一关要做什么，用了什么命令，每个参数是什么意思。
- [ ] 遇到新命令，用 `man 命令名` 或 `命令名 --help` 查用法，把最常用的写法记进笔记第 2 节。
- [ ] 读 Linux 101 的第五章。在 Bandit 上进入 /tmp 目录，建一个文件，用 chmod 改它的权限，再用 ls -l 看变化；用 ps 看机器上正在运行的进程。
- [ ] 在笔记第 4 节写：为什么不应该允许 root 直接登录 SSH；把文件权限设成 777 有什么问题。

## 完成标准

- 完成 OverTheWire Bandit 第 0–10 关。
- 不查资料，说出这些命令的用途：ls、cd、cat、grep、find、chmod、ps、ssh、man。

## 自测题

1. `cat`、`more`、`less` 都能看文件，它们有什么区别？
2. `grep -i` 的 `-i` 是什么意思？怎样在一个目录的所有文件里找一个词？
3. `chmod 644 file` 里，三个数字分别表示谁的什么权限？
4. 管道符 `|` 做什么用？`ps aux | grep ssh` 的输出是什么？
5. `find / -name readme.txt 2>/dev/null` 里，`2>/dev/null` 在做什么？

## 卡住了怎么办

卡住超过 20 分钟：向 AI 要提示（不要答案）→ 仍不行再看官方解法 → 把"我为什么没想到"写进笔记的实验记录。
```

- [ ] **Step 3: 运行结构检查和链接清单检查，确认通过**

Run:
```bash
for f in 00-start/ethics.md 00-start/http.md 00-start/burp.md 00-start/linux.md; do diff <(grep '^## ' templates/guide.md) <(grep '^## ' "$f") > /dev/null && echo "OK $f" || echo "MISMATCH $f"; done
```
Expected:
```
OK 00-start/ethics.md
OK 00-start/http.md
OK 00-start/burp.md
OK 00-start/linux.md
```

Run:
```bash
diff <(grep -h -o -E 'https?://[^ )]+' 00-start/ethics.md 00-start/http.md 00-start/burp.md 00-start/linux.md | tr -d '\r' | LC_ALL=C sort -u) <(cat <<'EOF' | LC_ALL=C sort -u
https://101.lug.ustc.edu.cn/
https://fgk.chinatax.gov.cn/zcfgk/c100009/c5212248/content.html
https://flk.npc.gov.cn/
https://overthewire.org/wargames/bandit/
https://overthewire.org/wargames/bandit/bandit0.html
https://portswigger.net/burp/communitydownload
https://portswigger.net/burp/documentation/desktop/getting-started
https://portswigger.net/burp/documentation/desktop/getting-started/download-and-install
https://portswigger.net/burp/documentation/desktop/getting-started/intercepting-http-traffic
https://portswigger.net/burp/documentation/desktop/getting-started/modifying-http-requests
https://portswigger.net/burp/documentation/desktop/getting-started/reissuing-http-requests
https://portswigger.net/burp/documentation/desktop/getting-started/setting-target-scope
https://portswigger.net/burp/documentation/desktop/tools/burps-browser
https://portswigger.net/burp/documentation/desktop/tools/proxy/manage-certificates
https://portswigger.net/web-security/getting-started
https://developer.mozilla.org/zh-CN/docs/Web/HTTP/Cookies
https://developer.mozilla.org/zh-CN/docs/Web/HTTP/Messages
https://developer.mozilla.org/zh-CN/docs/Web/HTTP/Overview
https://developer.mozilla.org/zh-CN/docs/Web/HTTP/Status
https://www.cac.gov.cn/2025-10/29/c_1763461514768457.htm
https://www.cac.gov.cn/2025-12/29/c_1768735112911946.htm
https://www.court.gov.cn/zixun/xiangqing/7493.html
EOF
) && echo "URLS OK"
```
Expected: `URLS OK`。这 22 个链接在 2026-12-04 逐个打开核实过：刑法全文含修正案（十二）；网络安全法是修正后的版本，修正决定自 2026 年 1 月 1 日起施行；Burp 教程的每一页都能打开；MDN 四篇是中文；Bandit 第 0 关的登录信息是主机 `bandit.labs.overthewire.org`、端口 `2220`、用户名和密码均为 `bandit0`。

- [ ] **Step 4: Commit**

Run:
```bash
git add 00-start && git commit -m "docs: add stage 0 guide pages"
```
Expected: 一行提交摘要，`[main xxxxxxx] docs: add stage 0 guide pages`。

---

### Task 5: 四个空笔记

**Files:**
- Create: `00-start/notes/ethics.md`、`00-start/notes/http.md`、`00-start/notes/burp.md`、`00-start/notes/linux.md`（按模板生成，只填好标题）

- [ ] **Step 1: 运行结构检查，确认现在不通过**

Run:
```bash
test -f 00-start/notes/ethics.md && head -1 00-start/notes/ethics.md
```
Expected: 无输出，退出码非 0。

- [ ] **Step 2: 从模板生成四个空笔记**

每个笔记由 `templates/note.md` 生成，只把第一行的标题换成对应模块。

Run:
```bash
mkdir -p 00-start/notes
note() { sed "1s/.*/# $2/" templates/note.md > "00-start/notes/$1.md"; }
note ethics "0.1 法律与安全边界 复盘"
note http "0.2 HTTP 最小集 复盘"
note burp "0.3 Burp Suite 入门 复盘"
note linux "0.4 Linux 命令行入门 复盘"
```
Expected: 无输出。

- [ ] **Step 3: 运行结构检查，确认通过**

Run:
```bash
for f in ethics http burp linux; do head -1 "00-start/notes/$f.md"; diff <(grep '^## ' templates/note.md) <(grep '^## ' "00-start/notes/$f.md") > /dev/null && echo "  OK 8 sections"; done
```
Expected:
```
# 0.1 法律与安全边界 复盘
  OK 8 sections
# 0.2 HTTP 最小集 复盘
  OK 8 sections
# 0.3 Burp Suite 入门 复盘
  OK 8 sections
# 0.4 Linux 命令行入门 复盘
  OK 8 sections
```

- [ ] **Step 4: Commit**

Run:
```bash
git add 00-start/notes && git commit -m "docs: scaffold stage 0 note files"
```
Expected: 一行提交摘要，`[main xxxxxxx] docs: scaffold stage 0 note files`。

---

### Task 6: 验收

**Files:** 不创建文件，只运行检查。

- [ ] **Step 1: README 里的内部链接都指向存在的文件**

Run:
```bash
grep -o -E '\]\([^)]+\.md\)' README.md | tr -d '\r' | sed -E 's/^\]\((.*)\)$/\1/' | LC_ALL=C sort -u | while read -r p; do [ -f "$p" ] || echo "MISSING: $p"; done; echo "link check done"
```
Expected: 只有 `link check done` 一行，没有 `MISSING`。

- [ ] **Step 2: 引导页和笔记的结构与模板一致**

Run:
```bash
for f in 00-start/ethics.md 00-start/http.md 00-start/burp.md 00-start/linux.md; do diff <(grep '^## ' templates/guide.md) <(grep '^## ' "$f") > /dev/null || echo "MISMATCH: $f"; done; for f in 00-start/notes/*.md; do diff <(grep '^## ' templates/note.md) <(grep '^## ' "$f") > /dev/null || echo "MISMATCH: $f"; done; echo "structure check done"
```
Expected: 只有 `structure check done` 一行，没有 `MISMATCH`。

- [ ] **Step 3: README 的完整大纲与设计文档第 3 节逐行一致**

Run:
```bash
spec=docs/superpowers/specs/2026-12-04-red-team-learning-repo-design.md; diff <(grep -E '^\| [0-4]\.[0-9]+ \|' "$spec" | tr -d '\r' | cut -d'|' -f2,3) <(grep -E '^\| [0-4]\.[0-9]+ \|' README.md | tr -d '\r' | cut -d'|' -f2,3) && echo "modules OK"; diff <(grep -E '^\| (0|2|3|4)\.[0-9]+ \|' "$spec" | tr -d '\r' | cut -d'|' -f4) <(grep -E '^\| (0|2|3|4)\.[0-9]+ \|' README.md | tr -d '\r' | cut -d'|' -f4) && echo "descriptions OK"
```
Expected:
```
modules OK
descriptions OK
```

- [ ] **Step 4: 工作区干净**

Run:
```bash
git status --short; echo "status check done"
```
Expected: 只有 `status check done` 一行。
