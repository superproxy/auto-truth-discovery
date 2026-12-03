# 求真辨伪工作流总结：《太平经》的成书年代与作者争议

**辩题**：《太平经》的成书年代与作者争议如何？
**日期**：2026-12-04 | **全流程**：14步 | **辩论轮次**：2轮
**引擎**：RULES.md + debate-workflow.yaml 内嵌语义（上游 init-role-agents SKILL.md 缺失，历史各轮同此）

## 最终结论（详见 debates/conclusions/taiping-jing-dating-authorship.md）

题面把【成书年代】⊥【作者归属】两正交谓词捆成一问＝命题未成形，须逐问分裁禁统一值。断代只给分层宽窗不给单一年（材料层东汉生态相容／古本写定层撤下限后无下限仅生态相容·精确年永久待证／今本《道藏》辑本六朝—唐宋层累相容待核）；作者收口否定式"无具名著者＝谓词不适用＋证据不可得"，非"某群体已确认编纂"。核心操作序＝三柱全抽（叙事锚166奏议降B级叙事存在／目录著录不可锚／卷数断层三解平手），零份额柱禁与相容柱相加报"不晚于X年"、零份额既不给肯定也≠给出否定；献书/天授＝制度自证零份额≠证伪；约1400年黑箱＝方法性不可得不默认散佚；今辑本≠古定本先钉对象；双端品牌同拆＋价值另账＋动机不定罪。整体框架置信度 0.87。

## 拓扑执行记录

| 层 | 步骤 | 状态 |
|---|---|---|
| L1 | 1 collector_search + 2 challenger_round_1（并行） | ✅ 话题36/40入选；核轴＝成书年代⊥作者归属双问正交＋断代三柱全抽，同族七案只引用不重开 |
| L2 | 3 reasoner_round_1 | ✅ 逐答质疑，年代/作者分裁，立四道闸，M1–M5 修正 |
| L3 | 4 challenger_round | ✅ 质疑零份额柱相加撑肯定、柔化跳跃、两个于吉裂缝、卷数断层、传承黑箱 |
| L4 | 5 reasoner_round | ✅ 抽掉测试逐柱，M1–M9 九项修正（8项动承重），可结案 |
| L5 | 6 challenger_loop | ✅ 无新问题，可结案；M1–M9 全真拆 |
| L6 | 7 judge_summary | ✅ 九段式最终报告，两问正交分裁＋三柱全抽 |
| L7 | 8–13 六路 optimizer 并行 | ✅ 一致判定第24次真残差 R1/R2·并入既有 reference §七判据簇·案例24/25 |
| L8 | 14 optimizer_finalize | ✅ 汇总落盘（reference §七＋SKILL＋5角色薄同步＋topics/README/inquiry-log） |
| L9 | debate_git_publish | 见 metadata.json git 段 |

## 方法论增量（第二十四次非零残差）

- 并入 `references/dating-pincer-and-citation-polarity.md` §七（判据簇扩展·非新轴·不新建case·与盖伦案配对·措辞不标教科书级）
- 核心构件：三柱全抽无下限收口＋零份额对称语义（禁相加）／卷数三解平手＋1400年黑箱不默认散佚／层累说原料同源＝制度自证升级版只加严／作者否定式柔化禁令／多轴正交抽掉测试顺序＋并入vs新建边界三维比对
- SKILL 薄红旗1＋参考行1＋反模式1；5角色薄同步（collector无需更新、challenger+2红旗、reasoner第二十四次薄增补5点、judge+3标签+1专项规则、optimizer增量类型+审查维度+元事件）
- 推理者修正 M1–M9，动承重者：撤166最强锚降B级叙事存在／零份额柱禁相加／撤集体编纂改否定式／撤古170卷事实锚／卷数三解平手承认黑箱／撤层累说奖励／撤0.8小数；质疑者终局"无新问题，可结案"

## 闭环

- 结论：`debates/conclusions/taiping-jing-dating-authorship.md`
- topics ✅（87→88）；conclusions README（95→96）；inquiry-log +1 条
- 同族案例（避免重复搜证，只引用不重开）：`guiguzi-dating-authorship`、`erya-authorship`、`zhanguo-ce-authorship`、`lvshi-chunqiu-collective-authorship`、`huangdi-neijing-authorship`、`daodejing-identity-original-meaning`、`zhuangzi-nanhua-hermeneutics-distortion`
