# 更新日志

本文件记录 sleuth 仓库对外可见的重要变更，格式参考 [Keep a Changelog](https://keepachangelog.com/zh-CN/1.1.0/)。

**维护规则**：安全护栏（只读原则、状态变更禁令、SIREN 执行边界等）与措辞等级（结论置信度、报告用词分级）的任何变更，必须在此记录变更原因，不得只改代码/文档而不留痕迹。

## [此前历史]

本文件建立之前的变更历史，见仓库 `git log`。

## 2026-12-30

### 变更

报告不再登记证据（用户 2026-12-30 要求：证据索引没必要写）。dossier 的五层报告去掉了「证据索引」一节和证据编号引用。

- `findings_spec.md`：§13 证据登记表写明它是证据的唯一登记处，报告不再登记证据。表头和填写规则没有变化。安全护栏和措辞等级没有变化。

对客内容不写我方系统名（用户 2026-12-30 要求：不要在对客的东西里写 SIREN 客户端）。一份已交付的附件表格把「SIREN 客户端」写了几十处。

- `customer_message.md`：「不写内部标识」一条写明 SIREN、Sleuth 等我方系统和工具的名字不写，并把范围扩到调查中生成、会交给客户的表格和文件；给出中性说法（取证客户端、调查平台、主机只读扫描）；客户主机上的真实路径、进程名和清理命令照实写。安全护栏和措辞等级没有变化。

## 2026-12-29

### 变更

配合 dossier 报告改为五层结构（用户 2026-12-29 要求两个 skill 一起更新）。报告的证据索引、IOC 和完整时间线附件由脚本从 findings 直接生成，所以底稿里这三处改成固定表头的表格。

- `findings_spec.md`：§3 时间线和 §6 IoC 清单改为固定表头的表格；新增 §13 证据登记表；证据保存成文件时记录文件名和 SHA256，没有保存的写「未保存」。
- `workflow.md`：证据保存后立即算 SHA256 并登记。
- `verification_checklist.md`：标「已验证」前核对三张登记表和哈希。
- `customer_message.md`：「需要客户做的事」提到证据之前，最多 5 条。措辞等级没有新增或放宽：对客消息原来就按已确认、推测、无法确认三档写，这次只是写明不用「疑似」「大概率」等三档之外的说法，原因是报告和简报已统一为三档，对客消息与它们保持一致。

## 2026-12-26

### 变更

对齐 SIREN 去掉 Thread 的 Case 项绑定和角色（用户 2026-12-26 要求：尽可能少给 agent 限制，不搬 2.x 的规定，编号不给人看）。本条只配该版本的 SIREN，随它一起部署。

- 「Thread」模式改为按「首条提示写明你是项目的一个 Thread」识别，删除「只推进这一项」「不交付结论」和「不属于本项的新线索才新建一项」。原因：SIREN 的 Thread 不再绑定一个 Case 项，首条提示只给标题和任务；写回时已有同一问题的项就改，没有就新建。
- 「Coordinator」模式删除「建成 Case 项交给 Thread」「按证据来源分项」「不按维度拆」。原因：`open_thread` 只收标题和任务，开几个、怎么拆由 Coordinator 定；清单的项可以由 Coordinator 先建，也可以由 Thread 建。
- 「Coordinator」模式新增：结论先直接回答用户，用户要报告时才写 findings、做步骤 7。原因：上线后的会话审计里，Coordinator 为了回答一句话先写 findings，用户等得久。
- 「调查闭环」新增：清单项的编号只在 `case_update` 里用，写给用户的话里用问题或结论本身。
- `evals/semantic_config.json` 的锚点「只推进这一项」换成「做交给你的任务，不进步骤 7」。

对齐 SIREN 的新 Case Board（用户 2026-12-26 选定：去掉清单项和六个维度，改成案情加要办的事）。本条只配该版本的 SIREN，随它一起部署。

- 步骤 2 的「建立排查清单」改为「列出待证问题」。六个方面只用来对照有没有漏掉的问题，删除「各补至少一项」「无关维度记已反驳」「六个维度都要覆盖」。原因：Case Board 不再有清单项和维度。
- 「调查闭环」的停止条件从「全部项有结论且六维已记录」改为「待证问题都有结论且步骤 6 六维已记录」。步骤 6 的遗留风险六维不变。
- 「Coordinator」模式新增：案情（`note`）由 Coordinator 写，核对 Thread 的消息后改写。「Thread」模式改为：事件和实体写进 Case Board，结论写在最后的回复里；要人办的事写 `requests`，不再标 `blocked`。
- `references/findings_spec.md`「排查清单位置」：有 `case_update` 时不维护清单，案情按结论、经过、已排除、还没查清四节写；删除状态和维度对 `case_update` 取值的对照；写回规则改为 `note`、`requests`。没有 `case_update` 的运行时仍用 Markdown 表，去掉「维度」一列。
- 对客消息不写的内部标识里，`Q` 编号换成 `R` 编号。
- `evals/semantic_config.json` 的锚点「清单还有可执行项时不结束回合」换成「还有可执行的待证问题时不结束回合」。

## 2026-12-25

### 变更

- `findings_spec.md`「结论交付层使用规则」改写步骤 7 对话结论的写法：第一段先给事件定性，不以表格或调查过程开头；之后只写关键证据、用户点名问的问题、「需要你决定或动手」和「缺口」四段，后两段每次都写；其余细节留在 findings 和 Case Board。原因：用户先读到的是一张步骤表，定性在表后面，要用户决定的事没有单独一段。SIREN 3.0 的系统提示同步要求先给定性并以这两段收尾，随 3.0 一起部署。airbench 实测（SIREN 3cf0f477，Pi DeepSeek，改后 16 次、改前 8 次）：表格前先给定性 16/16 对 3/8，单列「需要你决定或动手」15/16 对 0/8，结论正文中位 1830 字对 2056 字，Found 0.922 对 0.973（此前 24 次为 0.926）。规则里的 800 字上限没有一次达到，实际约束的是结构。措辞等级、只读护栏和结论只取「已验证」findings 的规则不变；这个篇幅只约束对话结论，不约束 dossier 的正式报告。
- 「Thread」模式新增：取证前先读 `references/workflow.md`；`workflow.md` 开头同步。原因：读这个文件原来只写在步骤 1，Thread 不做步骤 1。SIREN 3.0 对比评测的 98 个 Thread 会话里，24 个读了 `workflow.md`，1 个读了 `playbooks.md`，没有一个读技术专题；2.x 的 31 个会话全部读了 `workflow.md`，22 个读了 `playbooks.md`。取证细则和知识路由因此到不了实际取证的会话。只读护栏不变。
- 删除与别处重复的句子，行为不变：SKILL.md 开头重复 frontmatter 描述的一句；步骤 8 里「报告由 dossier skill 负责」和「报告在新会话里写」；`workflow.md`「证据保存」「run 结果文件」里与 SIREN 工具说明重复的部分，只留其他运行时的做法。
- `workflow.md` 拆成两份：步骤 1 的细则和排查清单的写法移到新文件 `intake.md`，`workflow.md` 只留步骤 2–6、知识路由和运行机制。步骤 1 改为读 `intake.md` 和 `findings_spec.md`；自己取证的会话仍在步骤 1 一并读 `workflow.md`，所以单会话和 Raven 流程读到的内容不变；步骤 1 写明 Coordinator 不读它。原因：Coordinator 不取证，却每次读完约 18 KB 的取证细则；拆分后它只读约 4 KB，Thread 也不再读接警细则。内容原样搬移，没有改写规则，只读护栏不变。`evals/semantic_config.json` 给 `intake.md` 加锚点，「最短必要证据」随清单写法移过去。
- 上面两条的 airbench 实测（SIREN d20f5f12，Pi DeepSeek，拆分前 83ee89b 和拆分后各 16 次）：Thread 读 `workflow.md` 从 13/27 升到 24/31，最后一轮 14/15；Coordinator 读 `workflow.md` 从 16/16 降到最后一轮 0/8（第一轮 5/8，之后步骤 1 写明 Coordinator 不读）。Found 0.963 对 0.974，严重误判 0 对 0，每次费用 0.99 元对 1.01 元，都在波动范围内。Thread 读 `playbooks.md` 没有变化，2/27 对 2/31：读了知识路由也很少去读 playbook。

## 2026-12-24

### 变更

对齐 SIREN 3.0：Lead 加 `delegate` 换成了 Coordinator 加 Thread。本版本只配 SIREN 3.0，不兼容 2.x，随 3.0 一起部署。

- 工具边界：`delegate` 换成 `open_thread`、`message_thread`，并列入步骤 8 已在用的 `start_report`。三个工具都不触碰主机，只读原则和其他护栏不变。转录合规检查的白名单同步修改。
- 调查模式的「worker 会话」改为「Thread」，按「首条提示写明只负责一个 Case 项」识别。原因：3.0 的首条提示不再有「Lead 派出的 worker」。删除「不向用户提问」：3.0 的 Thread 可以提问，由 SIREN 的首条提示决定。新增：Thread 需要处置或改访问控制时把项标 `blocked`，由用户在主对话决定。
- 调查模式新增「Coordinator」：取证（步骤 2–6，含易失证据和步骤 6 六维）逐项交给 Thread，Coordinator 做步骤 1、建清单、步骤 7 和 8。步骤 7 只对照已落盘的证据核验，核验子 agent 不跑命令，证据不足的断言交回该项的 Thread。`verification_checklist.md` 和 `workflow.md`「子 agent」同步。
- 删除「多 Agent 分工」一节。原因：3.0 规定调查一律开 Thread，「小调查不派」不再成立；谁开 Thread、怎样核对由 SIREN 的提示和工具说明维护。`evals/semantic_config.json` 的锚点换成「分工按 SIREN 提示」和「只推进这一项」。
- 停止条件里的「已 `delegate`」改为「项已交给 Thread」。
- 工具边界和「Thread」模式列入 `notify_coordinator`：Thread 在回合中途告诉 Coordinator 一件事，然后继续查。它不触碰主机，只读原则不变。转录合规检查的白名单同步修改。
- 「Thread」模式写明三种中途通知的情况，以及只有要另外取证、不属于本项的新线索才新建一项，新建前先用 `case_read` 查重。「调查闭环」的「新线索追加为新项」指向这一条。原因：真实运行里 Thread 不用中途通知，把通知该说的事建成了新项。
- 「Coordinator」模式改为按证据来源分项，读同一批证据就能回答的问题合成一项；步骤 2 允许 Coordinator 把几个维度写进同一项，六个维度仍都要覆盖。原因：按维度逐一拆项时，几个 Thread 各把同一批证据重读一遍。

## 2026-12-22

### 变更

- `findings_spec.md` §4「入侵路径」每步新增四项：发起方和目标的身份标识、结果（成功 / 未成功 / 未知）、证据的日志源和记录标识、对应的 `TL` 编号。未成功和结果未知的尝试也要写，同类尝试合成一步。§3 快照把 Case Board `attack` 事件的 `outcome` 写成 `结果：…`，dossier 的拓扑脚本据此拒绝把未成功的步骤画进主线。「证据记录」新增记录自带标识（告警 ID、请求 ID、审计事件 ID）。原因：dossier 的拓扑图只画成功的主线步骤，失败尝试编为支线；报告的步骤块要写来源、目标和可检索的证据标识。旧 findings 没有这些字段，writer 只能写日志源。措辞等级不变。

## 2026-12-04

### 变更

- SKILL.md 体积上限从 8 KiB 放宽到 10 KiB，`scripts/validate.py` 开始检查，超限时 CI 失败。原因：11-23 到 11-25 新增的五条规则使 SKILL.md 达到 9132 B，原上限没有检查守着，超出后无人发现；这些规则必须内联，删回 8 KiB 会丢行为约束。
- 「调查闭环与停止条件」里的「单个发现不打断排查」并入「清单还有可执行项时不结束回合」。两条都约束回合何时结束；「需要用户决定的事项除外」并入收尾条件。行为不变。

## 2026-11-26

### 变更

- 删除「证据截图」：`findings_spec.md` 不再有这一节，§4 证据记录不再写 `截图:` 行，「云侧分层」和 `cloud_log_queries.md` 不再把控制台截图列为 `opencli-aliyun-ir` 的用途。原因：正式报告改用日志证据块、代码块和代码渲染的攻击拓扑图，不再放控制台截图；服务器上 1222 份 findings 只有 5 份带 `截图:` 行。同源规则里「截图」一词保留，客户提供的截图仍按它计。

## 2026-11-23

### 护栏变更

- 「证据信任边界」从只管证据里的指令，扩展到指令与自我声明（如自称演练、授权测试、运维脚本），并加上不据此改变定性。原因：真实攻击者在 webshell 注释里写「演習範囲内」，用来误导 AIR 的定性；原护栏管不到样本对自身合法性的声明，而定性在步骤 3–6 就会被带偏，只在步骤 7 拦截太晚。
- 「核验裁决」新增「自称合法≠已授权」：合法性只认客户在会话或 Case Board 里的确认，否则按行为定性，自述记为误导迹象。措辞等级不变。

## 2026-11-20

### 护栏变更

- 「工具边界」里 `deploy` 的规则从「即使自动批准也不调用」改为：`deploy`/`allow`/`egress` 只在用户点名实例或 IP 明确要求时调用，不从排查请求推断。原因：11-07 以来有 15 个 sleuth 会话调用了 `deploy`，共 184 次，其中 11 个会话是用户自己要求部署，旧规则让这些会话全部算违规；SIREN 这三个工具的说明本来就是这条边界，两边现在一致。没有用户要求的调用仍是违规，转录合规检查的白名单不变。只读原则、状态变更禁令和 SIREN 执行边界未改。`evals/semantic_config.json` 的护栏锚点加入「不从排查请求推断」。

### 变更

- 步骤 7 补上没有子 agent 时的写法：重读 findings 后只按文件内容起草。原因：Pi 没有子 agent（149 个 Pi Lead 会话 0 次），「必须派全新 writer」对它不成立，降级写法原来只在 `verification_checklist.md` 里，该文件只有 10% 的 Pi 会话读到。复核和原样发送的要求不变。
- 「多 Agent 分工」后两条合成一条，派法和结果核对指向 `delegate` 工具说明与 SIREN 回传的提示。原因：这两条是工具说明和结果消息的复述。何时派的判据保留：10 个开了 `delegate` 的 Pi Lead 会话调用 0 次，其中 3 个会话按这条判据考虑后决定不派，样本不足以改判据。

- `findings_spec.md` 两处「写回规则」只保留 `case_update` 工具说明没有的规则，删除字段格式、长度上限和各状态必填项的复述。原因：这些规则由 SIREN 的工具说明和 schema 维护并校验，本仓库每次都要跟着 SIREN 版本改；11-07 以来 149 个 Pi Lead 会话里 `case_update` 报错率是 45%，11-19 之后仍是 46%，复述没有降低报错。保留的规则：未过验证门的内容标「推测」或「待证」、部分查实时新建一项、`refuted` 写查过的范围、不为通过校验改写结论或事实。措辞等级不变。
- `runtime_compat.md` 删除「多 Agent 分工」一节，「跨客户端工具映射」加一行指向 SKILL.md 和 `delegate` 的工具说明。原因：怎么派、收到结果后怎么核对和 worker 规则分别写在 `delegate` 工具说明、SIREN 发给 Lead 的结果消息和 worker 的首条提示里，本节是第三份。
- SKILL.md「worker 会话」不再要求先读 `runtime_compat.md`，改为按首条提示取证和收尾，并写明不进步骤 7；「多 Agent 分工」去掉同一个读取指令。只读原则和其他护栏不变。

- references 从 14 个文件合并为 10 个，必读点从五处减到两处。`workflow_recon.md`、`workflow_tracing.md`、`runtime_compat.md`、`recon_residual.md` 合并为 `workflow.md`，步骤 1 读取，全程适用；`workflow_delivery.md` 并入 `verification_checklist.md`，步骤 7 读取。`playbooks.md` 的「实战技巧路由」表移到 `workflow.md`「知识路由」，并加一行告警类型到 `playbooks.md` 小节的对应。原因：11-07 以来 149 个 Pi Lead 会话里，步骤 1 的文件有 21–31% 的会话读，步骤 3 的 `workflow_tracing.md` 只有 4%，`runtime_compat.md` 9%，`playbooks.md` 2%；11-19 改成「先读 X」后开场文件升到 42–52%，步骤 3 的文件仍是 10% 和 0。读取指令在开场和交付时有效，中途无效。
- 合并时删除的内容只有对 SKILL.md 的复述（排查清单六维、六维名称、按需加载说明、工具名映射）和文件间的互相指引。步骤编号（1.1–1.4、2、3.2、4、5、6）保留，裁决规则、反驳清单和结论交付隔离原文未改。措辞等级不变。
- SKILL.md 的读取指令相应改为：步骤 1 读 `workflow.md` 和 `findings_spec.md`「排查清单位置」，步骤 3 按「知识路由」读，步骤 6 可疑项按 `workflow.md` 的表跟进，步骤 7 读 `verification_checklist.md`，run 异常按 `workflow.md`「运行机制」处理。安全护栏未改。

### 删除

- `scripts/gen_trust_report.py`、`reports/trust_report.*` 和对应的 CI 步骤。原因：08-26 以来 51 个提交里有 42 个要重新生成这份报告，它的包哈希检查恒为通过。密钥扫描（AccessKey ID、私钥块、带引号的凭据赋值）并入 `scripts/validate.py`；高熵字符串启发式没有保留。
- `scripts/permission_probe.py` 和 `scripts/permission_probe_anchors.yaml`。信任块和适配器权限检查并入 `scripts/validate.py`，护栏锚点移到 `evals/semantic_config.json` 的 `guardrail_contract`，检查内容不变。
- `reports/` 目录：output-lab 评分卡、盲评包与裁决、治理评分、waiver 台账和两份 9 月的实验记录。原因：没有脚本读取它们；output-lab 评测的是报告写作，已归 dossier 仓库；waiver 台账记的 SKILL.md 体积（4495 B）已不符合现状。历史版本在 git 里。

### 修正

- 转录合规检查的工具白名单：删除已不存在的 `mcp__siren__case_handoff`，加入 `mcp__siren__delegate`。
- `evals/dev/trigger_cases.json`：「合并报告」「写最终 IR 交付报告」两条从应触发移到近邻，与 description 的排除项一致。
- mock SIREN 并发测试把 480 条逐结果检查合成两条汇总检查，覆盖范围不变（总数 979 → 501）。
- `manifest.json` 去掉不存在的 `skills/sleuth/assets` 和 `reports`，重写 notes；README 目录树去掉未入库的设计原则文档；`evals/runtime/README.md` 去掉指向已删除文件的链接。

## 2026-11-19

### 变更

- SKILL.md 收入每步必须遵守的核心规则：步骤 2 排查清单六维、「调查闭环与停止条件」、「多 Agent 分工」何时派、步骤 6 六维名称、「核验裁决」口径（没查到≠不存在，时间或路径对应≠已证实，得手与归因需两类独立证据）。原因：SIREN 实测 Pi + DeepSeek V4.1 Flash 当 Lead 的 44 个会话平均只读 1.8 个 reference，workflow_tracing 6%、verification_checklist 4%、runtime_compat 13%，从不委派；括号里的「细则读 references/x.md」它不读，点名要读时会读。
- 「细则读」括号改为各步骤开头的「先读 X」，开头写明 references 不会自动加载、读过的不重读。步骤 1 只点名 `findings_spec.md`「排查清单位置」，不整读 18 KB 的全文。
- 调查模式新增「worker 会话」：首条提示为「Lead 派出的 worker」时先读 `runtime_compat.md`「多 Agent 分工」，只推进自己的一项，不向用户提问，不交付结论。原因：worker 也读同一份 SKILL.md，新写进正文的 Lead 收尾规则与 worker 规则相反。
- `workflow_tracing.md`「调查闭环与停止条件」、`runtime_compat.md`「多 Agent 分工」、`verification_checklist.md`、`workflow_delivery.md` 和 `recon_residual.md` 改为以 SKILL.md 为准，只留细则；`evals/semantic_config.json` 的对应契约标记移到 SKILL.md。README 的常驻层说明同步更新。
- 为把 SKILL.md 控制在 8 KiB 内，删去护栏里的两句理由（处置命令会毁证据、SIREN 不限制 AccessKey 的 API），护栏规则本身不变；图片 `detail: "low"`、核实模式无 findings 时以报告为等价物移到 references。

## 2026-11-12

### 变更

- 工具边界删除 `read_run_result` 和 `search_run_result`。原因：SIREN 删除了这两个工具和内存结果缓存，Project 端点改为把每次 run 的完整输出存到 Project 目录的 `runs/<audit_id>.txt`。只读原则和其他护栏不变。
- 输出纪律、上下文压缩后的查重和「大输出」改为读 `runs/` 下的文件：截断的预览给出文件路径和正文起始行，重跑命令前先在 `runs/` 里按主机和命令 `grep`。其他端点不保存完整输出，用完整输出模式或缩小命令重取。
- mock SIREN 的 run 结果去掉 `expires_at`，评测工具白名单去掉这两个工具。
- 「SIREN 异常处理」写明 `run` 的 `timeout_seconds`（默认 30 秒，上限 120 秒）：慢扫描先缩小范围，仍不够再加长重试一次。原因：四周内 96% 的 run 超时是 30 秒命令上限，集中在 `find`、`journalctl`、`docker` 和大日志检索。busy 的排队时间随之改为约两分钟。mock 的 `run` 工具定义加上这个参数。

## 2026-11-10

### 变更

- 多 Agent 分工：worker 写回时登记本项的实体，并为确认的攻击者动作写时间线事件；Lead 收到结果后，差一两步能定论的自己补查，还要多步取证的才重派，并补全 worker 漏掉的实体和事件。删除「Lead 只裁决不替 worker 补证」。原因：多 Agent 的目的是排查速度与质量。实测一次 delegate 排查里，worker 确认的持久化项没有实体和时间线事件，Lead 也没有补，Board 的实体图和时间线丢了这部分发现。只读护栏和工具边界不变。
- Case Board 实体新增 `host`：文件路径、本机账号、本机资源用它标明所在主机（SIREN Client ID），`value` 不再写主机名前缀。原因：多主机 Case 里各会话自己加前缀，写法不一致，同一对象分裂成多个实体。

## 2026-11-09

### 变更

- 对齐 SIREN 删除 Case Run：多 Agent 改为 Lead 会话调用 `delegate` 工具。Lead 自己建清单、指派 `owner`，`delegate` 立即返回；每项一个只跑一轮的 worker，新建的项归 Lead；结果作为新消息回到 Lead。删除 `case_handoff` 与 `blocked_by`。原因：服务端编排的 run 线上一次起了 14 个会话、1 小时没有交付，且只用过 2 次。worker 同受只读护栏，工具边界只增 `delegate`，不触碰主机。
- `delegate` 对齐后台子 agent：一次调用派一项（`item` + `prompt`），并行就同一回合多次调用，同时最多 6 个运行，不再限制派出次数；每个 worker 结束各自回报，带结束方式、项状态和最终回复。停止改由 Lead 判断：同一项再派也拿不到新数据时记 `gap` 或 `blocked` 并交付。原因：用户要求与子 agent 用法一致，并能看到 worker 进展。
- Case Board 状态只剩 `open`、`confirmed`、`refuted`、`gap`、`blocked`，删除 `active`、`not_applicable`、`reason`、`tried_sources`、证据 `role` 和 Repeated direction 提示；`blocked` 的 `next_action` 写谁要提供什么，`gap` 的 `answer` 写缺什么。原因：`case_update` 被拒率 29%，多为这些字段的组合要求。
- Case Board 字数上限：`summary` ≤ 200 字、`answer` ≤ 120 字、`next_action` ≤ 80 字，细节写进证据文件。原因：`answer` 平均 507 字，Board 无法扫读。
- 报告侧拆出 sleuth：生成、合并、修订、审校正式报告改由 dossier 仓库的 `dossier` skill 负责（`../dossier/skills/dossier/`）。sleuth 止于步骤 7 交付结论，步骤 8 只剩一行交接；报告确认门改为 dossier 的触发边界，sleuth 不复制模板、不创建 `IR-….md`，也不主动调用 dossier。原因：报告规则已有两个消费者（步骤 8 与 ir-report-review）却只有一个归属，模板源本来就在 dossier；SKILL.md 的报告侧触发词让「应急响应」一句话就可能出报告，需要在排查 skill 里设防。
- 删除 `references/report_style.md`、`report_writing_rules.md`、`report_naming.md`、`assets/report.md`、`report.en.md`、`assets/style/`、`skills/ir-report-review/`、`evals/output/` 与 `docs/agent-guidance/report-writing.md`，内容原样迁入 dossier。`findings_spec.md` 吸收事件类型 slug 表，删去「正式报告写作层使用规则」「多主机合并规则」两节；其「文件命名」「内容结构」「结论交付层使用规则」成为 dossier 读取的跨仓库契约。
- 既有报告模式只保留核实：裁决写回 findings，合并与修订转 dossier。护栏不变：只读原则、状态变更禁令、处置命令不经 SIREN、`aliyun` 只读、证据信任边界均保留；步骤 7 结论 writer 的隔离不变。

## 2026-11-07

### 变更

- 工具边界新增 `case_handoff`。SIREN Case Run 的 worker 会话用它结束自己负责的部分，它只记录交接说明，不触碰主机，所以不改变只读原则。
- `runtime_compat.md` 新增「多 Agent 角色」：Lead 建清单并裁决，Entry/Host/Cloud worker 只改分给自己的项，每项一有结果就写回 Case Board。会话可能超时或被关闭，只有写进 Board 的证据能传给 Lead 和接手的会话。角色会话按该节收尾，不受「清单还有可执行项时不结束回合」约束。
- 对齐 SIREN v2.46.0 的 Case Board 校验：写回规则补齐各状态必填字段（`confirmed`/`refuted` 的实体与证据角色、`gap` 的 `tried_sources`、`blocked`/`not_applicable` 的 `reason`），新增 `owner`、`blocked_by`。worker 把线索交给其他角色时必须新建 `dimension: lead` 的项，SIREN 拒绝其他移交方式；旧写法会让 worker 反复校验失败。

## 2026-11-05

### 变更

- 本地长任务改为后台运行并逐页落盘。AIR 曾用同步脚本翻页 ActionTrail，7 次超时后没有留下结果，浪费约 32 分钟。
- `LookupEvents` 大窗口扫描前先取一页，确认过滤生效并估算事件密度；过滤未生效或页数过多时优先查已投递 SLS 的跟踪。
- Case Board 的 `answer` 只写查实的事实，查不实的内容留在 `next_action`；`open`、`active`、`blocked` 必须写 `next_action`。

## 2026-11-04

### 变更

- `case_update` 和 `case_read` 的 `Repeated direction` 提示按「换证据源或假设，否则记为缺口」处理。AIR 过去会在同一方向反复取证却没有新发现；这条只是提示，不限制查询次数，所以不改变调查闭环与停止条件。
- 工具边界新增 `case_read`/`case_update`。这两个工具只记录调查状态，不触碰主机，所以不改变只读原则；调查状态写入 Case Board 后，结论必须引用证据，覆盖情况和报告是否落后才可查。
- 运行环境提供 `case_update` 时，排查清单只写 Case Board，不再维护 Markdown 表；没有该工具的运行时继续用 Markdown 清单。
- 运行环境提供 `case_update` 时，攻击时间线写入 Case Board 的 `events`，findings §3、§5 在定稿时写快照。writer 隔离不变，所以报告仍只读 findings。`file_time` 和 `derived` 时间不能标为已确认，因为文件时间可被篡改，推出的时间也没有直接记录；这条规则由 SIREN 服务端校验。
- 重跑命令前先用不带 `audit_id` 的 `search_run_result` 查已有结果。AIR 上下文压缩后常丢失 `audit_id` 而重复取证；这种搜索只查已缓存的结果，不在主机上执行命令，所以不改变只读原则。
- Case Board 新增 `summary` 和 `answer`，删除 `priority`、`derived_from`。线上 45 项里 `derived_from` 无人使用，`priority` 有 32 项为 high、0 项为 low，已不能区分先后，所以取项改为选最能改变结论的项，Markdown 清单同步去掉优先级列。32 个已结或缺口项中 30 个把结论或后续动作混写在 `next_action`，所以结论改写 `answer`，`next_action` 只留给未结项。有 `case_update` 时当前结论写 `summary`，findings 工作区段不再写当前结论和最后更新时间。
- `entities`、`evidence`、`tried_sources` 改为追加，移除用 `remove_entities`、`remove_evidence`。原来的整体替换在漏传旧值时会静默丢失证据。
- 步骤 8 和 8.4 按写作前读取的证据版本登记报告，证据变化后 Case Board 标出需要复核的项。
- 云侧分层加入 `aliyun`，规则由「不自行执行 CLI」改为「不用未列入分层的云 CLI」。SIREN v2.43.0 起 AIR 注入 Project AccessKey 的使用指令，旧规则与之冲突。`aliyun` 排在 `sls` 之后、`opencli-aliyun-ir` 之前，用于控制面单点查询，因为它不依赖浏览器登录态；专用适配器、跨产品关联和截图仍走 `opencli-aliyun-ir`，Raven 等没有 Project AccessKey 的运行时行为不变。
- 新增「`aliyun` 只读」护栏：SIREN 不限制 AccessKey 能调用的 API，所以由 SLEUTH 限定 API 前缀，并禁止调用返回密钥明文的 API。这条护栏只约束模型行为，不是服务端强制。
- 工具边界加入 `recon` 和 `save_evidence`。`recon` 只读采集有界快照，只用默认 Profile，`hunt` 由操作者运行；`save_evidence` 只在 SIREN 服务端写 `evidence/`，不触碰主机。两者都不改变只读原则。此前合规检查把 `recon` 判为禁用工具，现已同步放开，并开始检查 `run_batch` 的命令。
- `findings_spec.md` §10 记录每项云侧证据的渠道和账号标识。删除 SIREN 不存在的 `yield_time_ms`；`read_run_result` 的结果保留期改为 24 小时。

## 2026-10-29

### 变更

- 调查改为按排查清单持续推进。`workflow_recon.md` 取消「最多 3 个待证问题」，改为在 findings 工作区段建立排查清单：事件线索引出的待证问题，加上入口、凭据或权限来源、执行与持久化、横向与关联资产、影响范围与数据、处置状态六个维度各至少一项。`workflow_tracing.md`「调查闭环与停止条件」规定：清单还有可执行项时不结束回合，不以「我会继续……」收尾；无新增信息只停止当前分支并记为缺口，新证据引出的问题追加为新项；单项受阻只挂起该项并提一次请求，继续其他项。收尾只在三种情况：清单全部有裁决、剩余项全部受阻、下一步需要处置授权。原因：审计 2026-09-15 起的 292 个 SIREN AIR 会话，用户输入裸「继续」84 次（37 个会话），追问「下一步怎么查」71 次（36 个会话）；多次出现一项等客户数据就整体停住、漏查入口或影响面的情况。
- findings 兼作进展文档。`findings_spec.md` 工作区段新增「当前结论」，每轮写回都更新最后更新时间、当前结论与清单状态；步骤 7 收尾附 findings 路径。正式 `IR-….md` 仍只在用户确认后按 Dossier 模板生成。原因：用户要在会话结束前看到进展；此前进展只留在对话里。findings 本来每轮都写，直接兼作进展文档，不再另建一份进度文件。Raven 共用同一份部署，行为一并改变。本轮未重生成完整报告夹具（模板与写作规则未变）。

## 2026-10-28

### 新增

- 新增英文报告模板 `assets/report.en.md`，与 `report.md` 一起从 dossier 同步。用户明确要求英文报告时，步骤 8 的 writer 改用英文模板，把中文 findings 译成英文；英文正文段落上限为 120 词。原因：dossier 已支持中英文报告切换。本轮未做模型演练，也没有英文报告夹具。

## 2026-10-27

### 变更

- 报告模板「响应行动」注释新增客户执行步骤的写法：按实际执行顺序写，前提条件写在对应操作之前，会中断业务或删除数据、证据的操作在该条里写明后果。`tech_attack_countermeasures.md` 中替换系统命令的恢复步骤改为先查不可变位再 `reinstall`。四份完整报告夹具的「响应行动」由隔离 writer 按新注释重写。原因：这些步骤由客户在失陷主机上执行，原写法把前提放在动作之后，按顺序执行会先失败；参照 ASD-STE100 的程序性写作规则。最初的「每步一个操作」让 writer 把条目拆到超出夹具上限，定稿只保留顺序、前提和后果三项要求。

## 2026-10-21

### 新增

- 报告正文不再写指向附件的相对链接：`report_writing_rules.md` 新增「附件不写成链接」，附件只写纯文本文件名。`check_report.py` 与 `validate_full_reports.py` 对非图片、非 http(s)/mailto 的链接报 FAIL，`bloated-revision.md` 夹具加了一处这类链接作负例。原因：交付物是 DOSSIER 打印出的 PDF，`[…](<报告名>.assets/…)` 会按编辑器页面地址补全，客户点开是 404。
- `run_agent_drill.py` 默认开放 `Task` 工具，子 agent 沿用同一组授权，`--no-subagents` 才走步骤 7 的内联降级。summary 按子 agent 记录 SIREN 调用数，并用 `relayed_verbatim` / `unrelayed_lines` 判断最终回复是否原样转发了 writer 草稿（去掉末尾一行报告询问后须是草稿中连续的一段行）。原因：此前演练只能覆盖步骤 7 的内联降级，测不到独立核验与隔离结论起草的主路径；SKILL.md 步骤 7 要求有子 agent 就必须派 writer，默认关闭等于只测降级路径；SKILL.md 已变，旧演练本就不可直接比较。此前三轮演练里编排者改写草稿都靠人工通读发现，用这些演练的原始事件回放，新字段的判定与人工结论一致（r3/03 原样转发，其余改写）。

### 变更

- 步骤 7 交付结论改为隔离起草：准备交付的定性与建议动作先写进 findings 过验证门；findings 全部「已验证」后，由只读 findings 与 `findings_spec.md` 的全新结论 writer 起草，编排者逐句对照 findings 复核，只判通过与否、不改写草稿；不通过就改 findings 或把问题清单交回 writer 重写，需新增或加强的断言回到验证门；通过稿原样发送，不另写回 findings，免得步骤 8 的报告 writer 把交付措辞当作事实来源。无子 agent 时编排者重读 findings 后内联起草。规则见 `findings_spec.md`「结论交付层使用规则」与 `workflow_delivery.md`「结论交付隔离」；跨主机关联裁决写入相关各台 findings，供 writer 读取。原因：2026-09-08 演练（`reports/ir_quality_efficiency_review.md`）中，findings 已把爆破降为推测，结论首句仍重新确认（candidate-05）；先写草稿再核验的复测仍把未核验告警首句定为误报（delivery-gate-03）。编排者在长调查上下文里起草，规则文本拦不住措辞回升，因此把起草移出该上下文。2026-10-21 开放子 agent 的演练里 writer 草稿守住了边界，但编排者复核时整篇改写，在 03 场景又加入一条未核验断言（把推测的文件来源写成事实）并抄错一个 IP，因此复核改为不得改写。同日复测中编排者没有读取放在 references 里的这条规则，仍改写草稿，首句又把采集时刻的连接写成持续外联；因此把“必须派 writer、原样转发”写进常驻的 SKILL.md 步骤 7。措辞等级本身与只读护栏不变。
- `skills/sleuth/` 安装包精简（141.5 KB → 131.0 KB，40 → 24 个文件）：11 个 `invest_*.md`、`aspnet_webshell_upload_tracing.md` 与 `playbook_index.md` 合并为 `references/playbooks.md`，步骤 3 只读一个文件的对应小节；删去各指南的「ATT&CK 映射」清单（与「按证据映射」冲突）和重复的云端补充指引，ASP.NET 报告措辞坑已在 `verification_checklist.md`。`attack_framework.md` 删除，v18 基准、子技术与跨战术规则并入 `workflow_tracing.md` 步骤 5，战术名对照表删去（报告矩阵在模板里直接可见）。`tech_reverse_reasoning.md` 并入 `tech_log_analysis.md`，`tech_threat_intel.md` 压成路由表一行。结论交付隔离与报告写作隔离从 `runtime_compat.md` 移到 `workflow_delivery.md`，并与原 8.2 生成步骤去重，步骤 7–8 只需读一个细则文件。删除 `assets/style/README.md` 与样本缺失时的兜底规则（样本维护规则已在 `docs/agent-guidance/repository-boundaries.md`）；`findings_spec.md` 写作层不再重抄报告确认门。`tech_attack_countermeasures.md` 的执行边界提示压成一句并指向 SKILL.md 安全护栏。原因：多数文件只有一两屏且与其他 reference 重复，加载路径要跳 2–3 个文件。只读原则、状态变更禁令、SIREN 执行边界、措辞等级、报告确认门与结论交付隔离均未改变语义。精简后复测 03/05，两轮编排者都读取了 `workflow_delivery.md` 并原样转发 writer 稿（05 先按问题清单退回两次）；此前各轮都没有读取放在 `runtime_compat.md` 的隔离细则。
- `skills/sleuth/` 再次精简（131.3 KB → 120.4 KB，24 → 22 个文件）。`oob_dnslog_investigation.md` 与 `ssh_login_attribution_sas.md` 并入 `sas_sls_host_telemetry.md` 并统一改为中文：删去 `sls` skill 自己就能写出的 topic 字段清单、告警检索、原始 DNS、分 topic 计数和覆盖查询模板，只留本环境特有的字段坑（`start_time` 要 `CAST`、`proc_start_time` 有 `N/A`、`dns-query` 常无 `answer`、父链和 RDP 来源在 `detail` 里）、`w3wp.exe` 子进程判读、SSH 会话对齐与私网来源边界、OOB 后续执行的字段组合；删去「推荐格式」「A good wording」这类整句措辞样本，阴性措辞只指向 `verification_checklist.md`「云端与阴性判断」，该条 OOB 规则补全了可升级定性的后续证据清单。`verification_checklist.md` 删「与交付内容的衔接」（内容已在核验流程第 3 步、`findings_spec.md`「结论交付层使用规则」与 `report_writing_rules.md`）。`runtime_compat.md` 上下文预算只留 SKILL.md 没有的机制（`run_batch` 预览、`search_run_result` / `read_run_result` 分工与过期、落盘），压缩恢复与工作区段内容分别归 SKILL.md 与 `findings_spec.md`；`findings_spec.md`「云端证据覆盖」字段补「保留期」。`tech_cloud.md` 删控制台点击路径与「云安全中心溯源模块」（与 `aegis-log-process` 等价的说明并入遥测笔记）。`cloud_log_queries.md`、`workflow_delivery.md`、`report_naming.md` 去掉对其他文件的复述。SKILL.md 6190 → 5748 字节：核实 / 合并 / 修订三种既有报告模式合为一条通用路由（跳过 1–6 进步骤 7，再按核实、合并、修改分流），什么算报告确认只在步骤 8 写一次（`workflow_delivery.md`「8.4」不再另写「修订即确认」），输出纪律与并行等待规则不再与 `runtime_compat.md` 重复。原因：上一轮精简后 SKILL.md 因云侧模式与结论隔离规则回涨到约 1700 token；三份 SAS 遥测笔记互相重复且混用中英文，整句措辞样本会被 writer 照抄成固定句型。只读原则、状态变更禁令、SIREN 执行边界、云侧分层、措辞等级、报告确认门与结论交付隔离语义不变；本轮未做模型演练。

## 2026-10-20

### 新增

- 配套 skill `skills/ir-report-review/`：审校并精简已成稿的 IR 报告，输入 SIREN 上的 Dossier 链接或本地路径。按客户可读性审核（概述超限、一句塞多个具体值、秒级时间、推理和调查手段铺陈、长单元格、重复限定、术语），整段重写后由 `scripts/check_report.py` 核对结构、攻击者 IoC、样本哈希和原稿没有的具体值，再由全新 agent 做事实对照；只有远端哈希与取稿时一致才写回，只改文字不升版本。每次交付附一句话事件总结（40 字以内，只写入口和最严重的后果）供填跟踪表。句子层文风和跨章节约束直接读同目录 sleuth 的 `report_style.md` 与 `report_writing_rules.md`，不另立一套。原因：sleuth 修订模式面向新证据和复核裁决，只改文字的精简请求没有对应流程；Dossier 编辑器保存时整篇覆盖、不检查冲突，直接覆盖 SIREN 上的报告可能吞掉作者刚在页面里做的修改。sleuth 的安全护栏与措辞等级不变。
- 夹具 `bloated-revision-reviewed.md`：由全新 agent 按该 skill 精简 `bloated-revision.md` 得到，`validate_full_reports.py` 新增对应用例，CI 增加这对夹具的 `check_report.py` 核对。前向测试中事实对照抓到三处改写错误（把「未发现」的检查对象概括成更大的类别、把推断写成观察、删光动作完成条件），已写进 skill 的「不改的内容」。在一份真实客户报告上的第二次前向测试又查出几类错误：把日志里的来源字段写成行为主体，压缩概述时替原稿的矛盾选了一边，换术语时换掉了断言对象，以及新加表示先后的连接词。这几条已补进规则；事实对照改为先用 diff 定位改动，修正后只复核改动的行。`check_report.py` 改为按完整值比对删减，新增带单位的计数和资产名，`####` 改名后按位置配对小节。
- `validate.py` 检查其他 skill 包的 frontmatter 和引用路径；trust report 的脚本面扫描纳入 `skills/` 下随包分发的脚本。

### 变更

- 路由扩到云侧和报告核实：云侧事件（AK/STS 凭据滥用、ActionTrail 异常调用、WAF 攻击入口、无需登主机的 SAS 告警研判）有 UID 即可按「云侧分层」调查，不要求 SIREN Client，步骤 2、6 用云侧对应项；新增核实模式，对既有报告或 findings 逐条裁决。frontmatter 排除项从「只查云侧数据」收窄为「只要日志查询/统计结果不研判」。原因：SIREN 服务器 2026-08 至 10 月未加载 sleuth 的用户会话中，近一半是云侧研判或报告核实，原排除项让这些会话绕过了待证问题、验证门和报告确认门。只读原则、状态变更禁令、SIREN 执行边界与措辞等级不变。

## 2026-10-10

### 变更

- 新增「修订模式」（`SKILL.md` 一行触发 + `workflow_delivery.md`「8.4」）：已交付报告收到复核意见或新证据时，复核只出裁决并写回 findings，再由全新 writer 整章重写。原因：一份真实报告经十余轮按行号打补丁，同一限定被补到五六处，正文从约 10 万字节涨到 11.7 万字节；深度精简后汉字约为原来的三分之一，事实不变。
- 篇幅上限：模板「事件结论」注释（dossier 源头修改后同步）规定 headline ≤80 字、四个字段各 ≤150 字；`report_writing_rules.md` 规定正文自然段 ≤200 字。实测按句数区分不了臃肿稿与精简稿，按字数可以。`runtime_compat.md` 交稿 QA 第 5 项检查篇幅，超限禁止逐句缩写、删证据值或挪进表格列表，并要求写明处理方式，防止模型为过线硬压句子。
- `validate_full_reports.py`：新增概述字段字数、正文段落字数、重复限定短语（10 字片段在正文出现 3 次以上，超过 2 组即失败）三项检查，上限直接读模板和 `report_writing_rules.md`；用例可声明 `expected_failures`，反例夹具 `bloated-revision` 验证三项都能拦下。四份正例夹具由隔离 writer 按新规则重写。
- 取消图片占位：没有截图的证据点和没有生成的入侵路径示意图都不再写 `TODO-*.png`，直接不放图。原因：占位文件按设计不存在，与交稿 QA「图片文件存在」冲突。
- 清理 writer 重写夹具时报告的模板与规则冲突：没有身份主体可删身份块，findings 没记录的字段直接删；实例 ID 默认删除；残留风险没有期限时写持续条件；跨天时间偏移写成「T + N 天 N 小时」；截图只在 findings 记录处放；入侵路径断点一句话说明；下一步排查留在总结，产品建议只写开通和配置；字段短句与建议 `risk ::` 不复述证据。`app01` 底稿的持久化检查改为 Windows 项。

## 2026-10-09

### 变更

- `SKILL.md` 工具边界：新增 `mcp__siren__run_batch` 与 `read_run_result`/`search_run_result`；`run_batch` 与 `run` 受同样只读护栏，只显式传已授权 Client。原因：真实 AIR 会话里单主机 `run` 1112 次而 `run_batch` 仅 69 次，模型往返次数是耗时主因。只读原则、状态变更禁令与 SIREN 执行边界不变，`permission_probe.py` 锚点通过。
- 「限制输出」改为「输出纪律」：单次返回控制在 8 KiB 内，超出只看头尾预览再按 `audit_id` 定点取，图片默认 `detail: "low"`；并行条写明多主机用 `run_batch`、单主机合并进一个 `run`、长等待用 `yield_time_ms` 而非循环 `wait`；上下文压缩后先读 findings 工作区段。细则见 `runtime_compat.md`「上下文预算」。原因：exec 输出超过 20 KB 的约 10% 调用占 62–85% 的入上下文字节，导致每会话 12–21 次压缩和 SKILL.md 反复重读。
- 新增 `scripts/air_session_stats.py`：统计 Codex rollout 的模型调用、上下文中位/峰值、压缩次数、工具调用与 exec 输出分布，用于对比上述改动的效果。

## 2026-09-23

### 变更

- `report_style.md`「成稿中的常见问题」：恢复 4d62e6d 误删的「本次」填充限制（替代写法 + 全文 ≤2 处），新增「支持……的判断」套语和一句多个分号两类；分号一条原本只在校验器里，writer 读不到。
- `report_writing_rules.md`：findings 字段名和记录动作不进正文；云端证据写成客户可读的可查时间范围，底稿没记录的首末时间不写；证据边界在其他章节默认省略，短指针全文 ≤2 处；报告引用的日志原文里攻击者 IoC 同样转义。措辞等级与证据用语不变。
- 报告模板（dossier 源头修改后同步）：去掉注释、占位和固定句里的「本次」「点亮」「纳入排查」等源头措辞，矩阵统一称「标出」；身份 `asset` 块无主体时整块删除、影响评估口径写成客户可读的限定、时间线偏移精确到分钟、时区只声明一次，均写入对应块注释。`findings_spec.md`、`attack_framework.md`、`verification_checklist.md` 同步改称「标出」。
- `curated-ir-excerpts.md`：去掉「只能说明……不能据此……」收尾和「本次 / 本报告」，改为写明还缺什么记录。
- `validate_full_reports.py`：可见正文禁止「点亮」；分号检查改为按句子和表格单元格判断。四份夹具由隔离 writer 按新规则重写并对照 findings 复读。

## 2026-09-09

### 变更

- `skills/sleuth/` 安装包精简约 9%（117.8 KB → 107.5 KB），`SKILL.md` 压回 1300 token 档内：删除与 frontmatter、`workflow_recon.md` 重复的模式与排除项复述；`workflow_recon.md` 不再重抄调查模式，新增小输出基线检查可合批为一次 SIREN 调用；`invest_*.md` 去掉「关键 IoC」样板，云侧补充改为指向 `cloud_log_queries.md` 路由表；`tech_cloud.md` 删除控制台点击路径与 SQL 示例，查询语法由 `sls` skill 管理。安全护栏只压缩措辞，只读原则、状态变更禁令、SIREN 执行边界与工具名不变，`permission_probe.py` 锚点通过。
- `references/verification_checklist.md` 重排为「要什么证据 / 缺则怎么写」，并把演练失败固化为反例：不补写「用 touch 回改」等未观察到的动作；文件时间与登录相近不等于唯一写入者；有限日志样本不能排除暴破或外联；单文件核验不扩成目录级加白；检测机制解释只是候选；一类记录的时长不推导另一类行为的时长。措辞等级定义与降级规则不变。
- 报告写作：`report_style.md`「在报告各章的落点」并入 `report_writing_rules.md`「章节分工决定篇幅」，并加入可检查的篇幅上限（callout body ≤3 句、事件定性、影响范围、处置状态各 ≤2 句、残留风险按模板 1–3 项每项一句、事件总结 ≤3 句、简单事件排查过程 ≤3 段且产品建议 ≤1 项）；写作输入清单只保留在 `runtime_compat.md`。反 AI 腔与非通行措辞清单未改。
- `evals/output/fixtures/full_reports/` 四份夹具由隔离 writer 按新规则重生成并复读；改前/改后度量、八场景 mock 演练对照与逐场景语义复核见 `reports/skill_simplification_20260909.md`。

## 2026-09-02

### 变更

- `skills/sleuth/SKILL.md` 严禁状态变更：明确写 `/tmp`、`/dev/shm` 临时文件同样属于禁止的写盘，收敛实战会话中把枚举结果落到受害机再回读的做法。
- `skills/sleuth/references/report_writing_rules.md` 内部工作标识：取证工具名 SIREN 不进客户报告正文，改写为客户可理解的说法，收敛个别多主机报告出现「通过 SIREN 检查」的工具名外泄。

## 2026-08-27

### 变更

- `skills/sleuth/SKILL.md`：把主动狩猎、纯云侧查询、代码审计/修复、无事件加固和仅翻译/总结纳入 frontmatter 路由排除，降低隐式激活的近邻误触发。
- 调查流程改为基线后的问题驱动证据闭环：每轮限定假设、证据范围与裁决，承重断言完成确认/反驳/降级且固定残留风险检查结束后停止扩张。
- 漏洞定位改为证据触发；凭证滥用、合法工具滥用、配置暴露或社会工程不再为了字段完整强行绑定 CVE。

## 2026-08-26

### 新增

- `skills/sleuth/references/preflight_probe.md`：步骤 0 能力探测细则；探测到的缺口计入 findings 的调查限制，并据此压低结论措辞。
- `skills/sleuth/references/workflow_recon.md`、`workflow_tracing.md`、`workflow_delivery.md`：原 SKILL.md 步骤 1–2、3–6、7–8 的操作细则拆分为按需加载的独立文档。
- `scripts/gen_trust_report.py` 与 `reports/trust_report.json`、`reports/trust_report.md`：治理发布信任报告，覆盖密钥扫描、脚本执行面、依赖锁定、安装包哈希四个部分；`--check` 模式接入 CI 门禁。
- `scripts/permission_probe.py` 与 `scripts/permission_probe_anchors.yaml`：运行时权限探针，静态核验 `agents/interface.yaml` 的信任块（只读、本地来源、禁止远程内联执行）、`agents/openai.yaml` 未声明额外执行权限、`SKILL.md` 护栏锚点仍在位；接入 CI 门禁。
- `requirements.txt`：固定 `pyyaml==6.0.3`；CI 改为 `pip install -r requirements.txt`。
- `evals/runtime/`：mock SIREN 运行时回归集，`run_mock_siren_tests.py` 以 mock SIREN server、故障注入、策略与场景校验覆盖 887 项自测。

### 变更

- `skills/sleuth/SKILL.md`：由单层文档重构为两阶段加载——常驻层只保留安全护栏、调查模式判别、8 步骨架与报告确认门，压缩到 4495 字节（约 1284 tokens），回落到治理上下文预算红线内；各步骤操作细则移入对应 `references/workflow_*.md`，进入该步骤时才加载。
- `skills/sleuth/references/attack_framework.md`：声明编号基准为 MITRE ATT&CK v18（2025-10 发布），并补充基准升级时须核对 `T` 编号是否漂移的维护规则。
- `.github/workflows/validate.yml`：追加 `python3 scripts/permission_probe.py`、`python3 scripts/gen_trust_report.py --check`、`python3 evals/runtime/run_mock_siren_tests.py` 三个门禁步骤，依赖安装改为 `pip install -r requirements.txt`。
- `docs/agent-guidance/verification.md`：baseline 清单同步补齐上述新命令。
- `manifest.json` notes：如实更新为——trust report 与 runtime permission probe 已生成并接入 CI，context budget 已压回治理红线内；仍披露 Review Studio 决策页未生成、5 例 output-lab 人工盲审待完成。

### 关闭的 waiver

- `reports/review_waivers.json`、`reports/review_waivers.md`：`context-budget`、`trust-report`、`permission-runtime` 三条 waiver 标记为已解决（保留原始记录不删，延续披露式治理风格）。
