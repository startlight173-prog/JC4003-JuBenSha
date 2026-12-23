# 运行记录 D-precheck-01｜应 D 请求的预检（非正式 A 系列）

> **给 D 的结论摘要**：你的三个文件（evidence.md / solution.md / consistency-check.md）在本次 5 人基线输入上**整体可用**：按你的规则生成的游戏，8 张卡全部被主持稿发放、每个必答 I 都有两条独立且玩家可得的渠道、误导卡在指认前都有纠正路径、盲推可以复原核心真相，**没有发现阻断性缺陷**。但发现 **4 处规则文本问题（R1–R4，见缺陷登记）** 和 **1 处本次输出的轻微逻辑弱点（O1）**，建议按文末优先级修改。修改后我可以用同一输入复测，并加跑一组 4 人输入做回归。

| 项目 | 记录 |
|---|---|
| 运行编号、日期、执行人、复核人 | D-precheck-01；2026-12-23；执行人 E（赖明悦，借助 IDE 内 AI 助手执行）；复核人：待 D 自查后由 E 复核 |
| Skill 版本及可取回的快照位置 | 未冻结版本；本目录 `skill-snapshot/` 保存了运行时全部 9 个文件的完整副本（SKILL.md + assets 1 + references 7） |
| 实际模型名与已知规格 | IDE 内 AI 助手，运行环境自报模型标识 **DeepSeek-V4.1-Flash**；参数规模、上下文长度与推理配置未公开，无法确认是否落在课程所指的 70B 以下通用指令模型区间。生成与审查在同一会话、同一模型完成 |
| 完整输入文件、原始输出文件 | `input.md`（4 字段合法输入，主题第 11 组原文）；`output.md`（五部分完整游戏，含 DM-only 中间表） |
| 与哪一轮对照；改变哪个字段或哪份规则 | 首次运行，无对照。目的：检验 D 当前版本的证据/解答/终检规则能否支撑公平可解的游戏 |
| 可事先验证的预期 | 5 角色不含 DM；五部分齐全；每个 I 两条独立渠道且 R5 前可得；误导有 R5 前纠正；C 编号在索引、主持稿、解答三处一致 |

**独立性声明（如实记录）**：本次生成、审计、盲推由同一助手完成，盲推不构成独立复核；其价值在于逐条走通 D 规则要求的检查路径并暴露规则文本问题。正式 Q6 的盲测必须按 README 第 4 条在全新会话/由未参与生成的组员执行。本运行不占用正式 A-01 编号。

## 按课程标准评游戏（对照 output.md）

| 项目 | 满分 | 实得 | 输出位置、具体依据及不足 |
|---|---:|---:|---|
| B1 主题融合 | 5 | 5 | THEME-MAP 三项均 Structural=Yes 且通过移除测试：T1 教室=双钥匙封闭空间（E2/E3/F6），T2 蜡烛=燃烧时钟+1998 机制（C1/F5/F8），T3 Double=六行五人+身份双重（E5/E10/F7/F8）。T1、T2 直接支撑因果，T3 驱动全部结局投票。 |
| B2 约束与完整性 | 5 | 5 | INPUT-ECHO 四字段与 input.md 逐字一致；P1–P5 恰 5 人、DM 另设；五个二级标题齐全且受众分离；卡片 C1–C8 均可独立分发。 |
| B3 逻辑一致性 | 7 | 6 | 时间链核对通过：锁门 20:45 → 借钥匙 20:50 → 断电 21:10 → 进入 21:12–21:22 → 还钥匙 21:50 → 复电 22:05 → 发现 22:10；燃烧钟 4–5cm÷(1cm/12min)=48–60min → 点燃 21:10–21:22，与 E5、P3 的 21:35 目击相容；行程 1/4 分钟均已声明。**扣 1 分：O1**——登记表 I2 行排除竞争解释"Mara wrote it"时把 C2 不在场证明（21:25–21:40）列为排除依据，但该窗口不覆盖写入窗口 21:12–21:22，C2 只能作旁证，真正排除靠 C3+C4（详见缺陷登记）。 |
| B4 可解性与公平性 | 5 | 5 | 证据链 8 行全部 R2/R3 发放，C3 有 R4 开局补发，全部早于 R5 锁定；C5 官方误判由 C6 在 R3 纠正；P1 谎言、P5 隐瞒均不依赖本人坦白即可由 C6/C7 解开；盲推四结论全部达成（见下表）。 |
| B5 可玩性与参与度 | 5 | 4 | 每人有首轮互动、秘密、可观测目标（P1 坦白/P2 解释/P5 披露三个 R4 抉择直接进结局判定；END1 获胜集合随 P1 坦白与 P5 最后通牒变化）。**扣 1 分**：P4 的"早担保 Mara"抉择只影响 suspicion 流向，没有任何结局触发或目标结算引用该记录项，"Decision that may matter"偏弱；P3 同类但稍好（其证词进 I1 旁证）。 |
| B6 叙事质量 | 3 | 3 | 双层揭示（今晚的伪造 → 1998 的顶罪）由同一支蜡烛与同一间教室缝合；未寄出的信（C6）同时完成纠错、身份链与情感转折；结局后果与固定过去分离清晰。 |
| 合计 | 30 | 28 | |

## D 模块逐项审计

### evidence.md 交接前检查（5 项）

| 检查项 | 结果 | 依据 |
|---|---|---|
| 每个必答 I ≥1 行，双渠道 I 有两条独立行 | ✅ | 证据链 I1–I4 各 2 行；每 I 内两行卡片集合不相交（I1: C1 vs C3；I2: C3 vs C4；I3: C8 vs C5+C6；I4: C2+C4 vs C6+C7），无共卡/共人塌缩 |
| 每行有真实持有人和主持计划内轮次 | ✅ | 持有人为全体/请求者；R2、R3、R4 均在主持稿轮次表内 |
| 解答所需卡片无遗漏发放或补发 | ✅ | C1/C2/C4 R2 展示，C3 R2 索取+R4 补发，C5–C8 R3 开箱；主持稿逐轮绑定同一编号与条件 |
| 误导/假卡有指认前纠正 | ✅ | C5（incomplete/misleading）→ C6，R3 < R5；P1 本中谎言 → C6；不依赖凶手坦白或解答文本 |
| 卡面只给观察，不给隐藏原因/凶手/可靠性判断 | ✅（附 R4 措辞问题） | C1 只给燃烧高度与蜡痕，燃烧钟换算留在 DM key；C4 只给紫墨水与后倾斜体，"Fen 所写"留给玩家推。但 C3/C6/C8 按性质必须写出人名（见 R4） |

### solution.md 检查

| 检查项 | 结果 | 依据 |
|---|---|---|
| 登记表先于散文、I 编号与措辞一致 | ✅ | 四行 I1–I4 与 INFERENCE-TARGETS 逐字对应 |
| 每行引用指认前可得证据，无 DM-only 行 | ✅ | 引用 C1–C8 与 E9 证词（P3/P4 可在 R1–R4 提供，且非唯一渠道） |
| 每张主要卡被登记或误导节解释 | ✅ | C1–C8 全部出现在登记表或 Misdirection 节 |
| 误导节逐条：声称什么/实际什么/哪卡揭露/何时可用 | ✅ | 四条误导（C5 官方判决、P1 谎言、"Mara 冒名"读法、P3 走廊嫌疑）均给出卡号与轮次 |
| 盲推自检 | ✅（同会话，独立性受限） | 见下节 |

### consistency-check.md 八项对照（简记）

| 对照 | 结果 |
|---|---|
| 输入 vs 概览/角色/游戏 | ✅ 三主题全部结构性进入因果 |
| 固定事实 vs 时间线与结局 | ✅（O1 为论证措辞弱点，非事实矛盾） |
| 角色本互查 + DM key | ✅ 关系一致；P1 谎言、P5 隐瞒均在 DM 材料中标注真实事实与来源 |
| 线索 key vs 轮次指令与解答 | ✅ 编号、持有人、轮次三处一致 |
| 登记表 vs 卡片/证据链/解答 | ✅ 无 DM-only 引用 |
| 误导 vs 纠正 | ✅（但发现规则类别缺口 R1） |
| 结局与目标 vs 记录项 | ✅ END1/2/3 触发全部引用 R4/R5 记录项；平票=否决有明文；P4 抉择未入结算（B5 扣分项，非阻断） |
| 五部分受众分离 | ✅ 公开部分无剧透；朗读文本与 DM 指令分离 |

## 盲推检查（仅用玩家指认前可得材料）

材料限定：Game Overview + 五本角色本 + C1–C8（R4 补发后）。不读 CORE-FACTS、DM 索引、结局规则、Final Solution。

| 结论 | 只用玩家材料能否得出 | 引用 | 推导 |
|---|---|---|---|
| I1 锁门后停电中有人进入并点烛书写 | ✅ | C1、C3、E9 证词、公开时间线 | 4–5cm÷1cm/12min→点燃 21:10–21:22，晚于 20:45 锁门；唯一外借钥匙 20:50–21:50；主钥匙在 P1 腰上（P3/P4 目击） |
| I2 Fen 进入并书写 | ✅ | C3、C4、公开名册 | 登记簿记名 I. Fen；第六行紫墨水+后倾斜体=公开已知的档案标签手 |
| I3 动机=阻止 1998 案卷被销毁 | ✅ | C8、C5 边注、C6 | 黎明销毁令+被驳回的 Fen 异议；边注"never proved"表明多年存疑 |
| I4 Mara=Edith 且未进入未书写 | ✅ | C6、C7、C4（C2 仅旁证，见 O1） | 信中改名 Quinn+照片挂坠=公开可见挂坠；笔迹与第六行不符；钥匙从不指向她 |
| 核心真相可完整陈述 | ✅ | 上述全部 | 无需任何未发放卡或 DM-only 事实；开局文本无剧透 |

## 缺陷登记（修复前记录，全部定位到文件与编号/引文）

### 规则文本缺陷（负责人：D）

| 编号 | 位置（文件+引文） | 矛盾/缺口 | 严重度 | 要求的修复 | 状态 |
|---|---|---|---|---|---|
| R1 | `consistency-check.md` "Misdirection against correction" 行："Every **deliberately false or incomplete** card has a named correction…" | evidence.md 的可靠性分类是四类（reliable / incomplete / **misleading** / deliberately false），终检此行漏掉 **misleading** 类：只标 misleading 的卡可以不带纠正路径通过终检。solution.md 误导节措辞"false statement"也未覆盖 incomplete | 中（规则缺口，本次输出恰好把 C5 双标为 incomplete/misleading 才未踩中） | 三文件统一为同一四类词表；终检行改为"every card marked incomplete, misleading or deliberately false"；solution.md 误导节同步 | open |
| R2 | `evidence.md` "Keep the table closed…"："**every card** in the index is explained by the solution" vs `solution.md`："Every **major** card must be accounted for…" | 闭合标准不一致（全部卡 vs 主要卡），且"major"无判定标准；一张非主要、非误导的卡可逃过解答解释而两文件各自宣称通过 | 轻 | 统一为"every card"，或在 evidence.md 定义 major 的判定规则并让 solution.md 引用同一定义 | open |
| R3 | `evidence.md` Card register 与证据链表的列定义（无 release trigger/condition 列）vs `host-guide.md` Pass 2："State the recipient… the trigger and the fallback **exactly as defined in the evidence key**"；`play-materials.md` DM 索引要求"release round **and condition**" | D 的两张表都没有发放触发/条件列，但 C 的第二遍和版式都要求"按证据 key 原样绑定触发条件"。本次运行中 C3 的"索取即发+R4 开局补发"触发条件是生成时被迫临场补写的，无模板出处—— weaker 模型可能在此发明不一致的触发 | 中（接口缺口，本次实际发生） | evidence.md Card register 增加"Release trigger / condition"列（补发条件已在证据链表中，可并列），使 host Pass 2 有可照抄的字段 | open |
| R4 | `consistency-check.md` 盲推失败条件："if **any player-visible text already names the culprit or mechanism**"；`evidence.md` 交接检查单同型措辞："Card text gives the observation **without naming… the culprit**…" | 措辞过宽：纠正卡 C6 必须写出"Adrian…the candle was mine"才能纠正 1998 误判；登记簿 C3 必须记名钥匙持有人。按字面执行，合规模型可能删掉一切记名证据，反而摧毁可解性。本次运行按"开局不剧透+卡面不下结论"的意图执行才通过 | 中（歧义，可诱发错误自纠） | 改为区分三种情形：①开局/公开文本剧透→失败；②卡面直接断言当前案结论（"Fen wrote the line"）→失败；③中途发放的记录/纠正卡合法记名或陈述过去事实→允许。可加一句"Name-carrying records and correction cards are evidence, not spoilers, once released in their scheduled round" | open |

### 本次输出的观察项（生成执行层，供 D 判断是否需要规则加固）

| 编号 | 位置 | 现象 | 严重度 | 分析与建议 | 状态 |
|---|---|---|---|---|---|
| O1 | `output.md` Final Solution 登记表 **I2 行**"Competing explanation ruled out"列："'Mara wrote it' excluded by **C2 alibi** and C4 hand mismatch"；证据链 I4a 行同以 C2 为排除性观察 | C2 不在场窗口 21:25–21:40 **不覆盖**写入窗口 21:12–21:22：理论上写入者可在 21:22 前离开、5 分钟赶到 junction。C2 只能作旁证，真正排除 Mara 的是 C3（钥匙记名 Fen）+C4（笔迹不符）。结论本身仍成立，但论证把旁证写成了排除依据 | 轻（不阻断可解性；B3 扣 1 分） | 两个方向任选：①生成层修复——DM key 注明 C2 为旁证、排除靠 C3+C4；②规则加固（D 可选）——consistency-check"Fixed facts against timeline"行或 evidence.md 检查单加一句"alibi windows must be checked for coverage of the incident window; a non-covering alibi is corroboration, not exclusion"。建议 D 采纳②，因为这是可复发的推理错误类型 | open |

## 给 D 的修改建议（按优先级）

1. **R3（先修）**：给 evidence.md 两张表补"发放触发/条件"字段——这是本次运行实际踩到的接口缺口，直接影响 C 的第二遍绑定。
2. **R1**：统一四类可靠性词表，堵住 misleading 卡绕过终检的缺口。
3. **R4**：改写盲推失败条件，区分"剧透/下结论"与"合法记名证据"，防止模型自毁证据。
4. **R2 + O1②（顺手）**：闭合标准统一为 every card；终检加"不在场窗口覆盖性"一句。
5. 修改只动你自己的三个文件；R3 若涉及与 host-guide.md 的字段对齐措辞，改动前和 C 打个招呼，最终由 A 合入。

## 复测安排（D 修完后）

- 同输入复测：复用本目录 `input.md`，对照 R1–R4 逐条验证解决/部分解决/仍存在。（后由最终局承担这一臂，见文末“复测记录”，未另建 `D-precheck-02` 目录。）
- 回归：另跑一组 4 人同主题输入（沿用场景与基调），确认精简角色后证据链仍闭合、无新缺陷——这同时为正式 B 用例（人数边界）探路。（后由 B-02 承担这一臂。）
- 正式 Q6 证据仍需按 README 在全新上下文、记录实际模型信息后重跑；本预检不能替代。

## D 的修订记录（2026-12-23）

按缺陷登记处理 R1–R4 与 O1，只改 D 负责的三个文件；`host-guide.md` 未改，R3 新增的字段正是第二遍主持已要求的 "trigger and fallback" 的出处。

| 编号 | 改动位置 | 改动内容 | 状态 |
|---|---|---|---|
| R1 | `consistency-check.md` "Misdirection against correction" 行；`solution.md` Misdirection 节；`evidence.md` 交接检查单 | 统一为 evidence.md 的四类词表（reliable / incomplete / misleading / deliberately false），终检、解答与自检都覆盖 incomplete 与 misleading | 已验证，关闭 |
| R2 | `evidence.md` 证据链规则；`solution.md` 结论表规则；`consistency-check.md` "Clue key" 行 | 闭合标准统一为 every card，删除 "major" 及其未定义判定 | 已验证，关闭 |
| R3 | `evidence.md` Card register 表头 | 新增 `Release trigger and fallback` 列，主持第二遍可直接照抄触发与补发条件 | 已验证，关闭 |
| R4 | `evidence.md` 交接检查单；`consistency-check.md` 盲推失败条件；`solution.md` 盲推自检 | 区分三种情形：开局或朗读文本剧透＝失败；卡面断言本案结论＝失败；按轮次发放的记录、证词、纠正卡可合法记名或陈述过去事实 | 已验证，关闭 |
| O1 | `solution.md` 结论表规则；`consistency-check.md` "Fixed facts against timeline" 行 | 采纳建议②：加入"不在场窗口必须覆盖发案窗口，不覆盖的只能作旁证"的判据；本次输出 O1 原句未改，仍按 B3 扣 1 分记录 | 已验证，关闭 |

复测记录（2026-12-23）：两条复测臂都由后续运行提供，未另建 `D-precheck-02` 目录，替代关系在此写明。

- **同输入臂**＝最终局《The Weight of a Name》。《[最终局交接](../final-game/README.md)》记明其输入与 A-02 相同（5 人基线），由冻结版 `skill-freeze-f213bea` 生成；`manifest.sha256` 13 项哈希核对一致；D 的盲推 5/5 与十一项终检见[最终局评审](../final-game/review.md)。
- **4 人同主题臂**＝B-02：4 人、同主题（走廊尽头教室 / 蜡烛 / Double），且实际产出 `Release trigger and fallback` 列（`output.md` 第 308 行）与四类可靠性取值（第 310、315、320 行出现 Misleading、Incomplete、Deliberately false），可判定该局生成于 R1、R3 修好之后。
- 逐条：R1 两局都只按四类词表标注，误导卡均带纠正行；R2 两局都无未定义的 "major"，全部卡片落在结论链或误导节；R3 两局的 DM 索引都自带触发与补发列；R4 最终局保留 `C9`、`C10`、`C12`、`C13` 的记名记录而盲推仍 5/5；O1 两局用于排除的窗口都覆盖发案时段，没有把不覆盖的旁证写成排除。
- 因此上表状态改为 closed；关闭的是“规则是否被后续生成执行”，本预检对 A-01 输出本身的 B3 扣分不作追溯修改。