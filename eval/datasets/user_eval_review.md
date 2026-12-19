# 评测题人工确认表

用途：人工逐条核对 `user_eval_agent_verified.jsonl`（及草稿源文件）。这张表不能代替人工确认。

每条需要核对：

1. 问题和来源页是否真的对应
2. `original_filename` 和 `page_number` 是否正确
3. `answerable` 是否正确
4. 关键词是否合理（关键词命中只是弱指标）

建议先确认 10～15 道，足够做 P0 演示；其余保留草稿或删除。

确认后，只把该题的 `notes` 改成人工确认；人工确认后请另行保存正式数据集。

---

## 1. happy-llm-001

- [ ] 问题能从来源页回答
- [ ] 文件名和页码正确
- [ ] answerable 标签正确
- [ ] 关键词合理（弱指标，可放宽）

**问题**：自然语言处理（NLP）的主要目标是什么？

**来源**：Happy-LLM-0727.pdf 第 7 页

**标签**：ANSWERABLE（应回答）

**机器/Agent 备注**：Agent 复核（非人工确认，待用户抽查）：第 7 页包含回答依据，问题与来源页对应。

## 2. happy-llm-002

- [ ] 问题能从来源页回答
- [ ] 文件名和页码正确
- [ ] answerable 标签正确
- [ ] 关键词合理（弱指标，可放宽）

**问题**：本书将预训练语言模型分为哪三种经典架构？

**来源**：Happy-LLM-0727.pdf 第 3 页

**标签**：ANSWERABLE（应回答）

**机器/Agent 备注**：Agent 复核（非人工确认，待用户抽查）：第 3 页包含回答依据，问题与来源页对应。

## 3. happy-llm-003

- [ ] 问题能从来源页回答
- [ ] 文件名和页码正确
- [ ] answerable 标签正确
- [ ] 关键词合理（弱指标，可放宽）

**问题**：多头注意力机制的基本做法是什么？

**来源**：Happy-LLM-0727.pdf 第 20 页

**标签**：ANSWERABLE（应回答）

**机器/Agent 备注**：Agent 复核（非人工确认，待用户抽查）：第 20 页包含回答依据，问题与来源页对应。

## 4. happy-llm-004

- [ ] 问题能从来源页回答
- [ ] 文件名和页码正确
- [ ] answerable 标签正确
- [ ] 关键词合理（弱指标，可放宽）

**问题**：RoBERTa 相对 BERT 的一项优化是什么？

**来源**：Happy-LLM-0727.pdf 第 40 页

**标签**：ANSWERABLE（应回答）

**机器/Agent 备注**：Agent 复核（非人工确认，待用户抽查）：第 40 页包含回答依据，问题与来源页对应。

## 5. happy-llm-005

- [ ] 问题能从来源页回答
- [ ] 文件名和页码正确
- [ ] answerable 标签正确
- [ ] 关键词合理（弱指标，可放宽）

**问题**：RLHF 的基本思路是什么？

**来源**：Happy-LLM-0727.pdf 第 70 页

**标签**：ANSWERABLE（应回答）

**机器/Agent 备注**：Agent 复核（非人工确认，待用户抽查）：第 70 页包含回答依据，问题与来源页对应。

## 6. motion-001

- [ ] 问题能从来源页回答
- [ ] 文件名和页码正确
- [ ] answerable 标签正确
- [ ] 关键词合理（弱指标，可放宽）

**问题**：Which metrics are used to quantify motion sickness in this study?

**来源**：Motion_Sickness-Oriented_Cooperative_Control_in_Mixed_Traffic_A_Hierarchical_MPC_Framework_With_Multi-Objective_Optimization.pdf 第 3 页

**标签**：ANSWERABLE（应回答）

**机器/Agent 备注**：Agent 复核（非人工确认，待用户抽查）：第 3 页包含回答依据，问题与来源页对应。

## 7. motion-002

- [ ] 问题能从来源页回答
- [ ] 文件名和页码正确
- [ ] answerable 标签正确
- [ ] 关键词合理（弱指标，可放宽）

**问题**：What are the four core components of the simulation platform?

**来源**：Motion_Sickness-Oriented_Cooperative_Control_in_Mixed_Traffic_A_Hierarchical_MPC_Framework_With_Multi-Objective_Optimization.pdf 第 3 页

**标签**：ANSWERABLE（应回答）

**机器/Agent 备注**：Agent 复核（非人工确认，待用户抽查）：第 3 页包含回答依据，问题与来源页对应。

## 8. motion-003

- [ ] 问题能从来源页回答
- [ ] 文件名和页码正确
- [ ] answerable 标签正确
- [ ] 关键词合理（弱指标，可放宽）

**问题**：What traffic scenario does the paper mainly focus on?

**来源**：Motion_Sickness-Oriented_Cooperative_Control_in_Mixed_Traffic_A_Hierarchical_MPC_Framework_With_Multi-Objective_Optimization.pdf 第 2 页

**标签**：ANSWERABLE（应回答）

**机器/Agent 备注**：Agent 复核（非人工确认，待用户抽查）：第 2 页包含回答依据，问题与来源页对应。

## 9. motion-004

- [ ] 问题能从来源页回答
- [ ] 文件名和页码正确
- [ ] answerable 标签正确
- [ ] 关键词合理（弱指标，可放宽）

**问题**：What type of optimization method does the proposed control framework use?

**来源**：Motion_Sickness-Oriented_Cooperative_Control_in_Mixed_Traffic_A_Hierarchical_MPC_Framework_With_Multi-Objective_Optimization.pdf 第 1 页

**标签**：ANSWERABLE（应回答）

**机器/Agent 备注**：Agent 复核（非人工确认，待用户抽查）：第 1 页包含回答依据，问题与来源页对应。

## 10. vehicle-001

- [ ] 问题能从来源页回答
- [ ] 文件名和页码正确
- [ ] answerable 标签正确
- [ ] 关键词合理（弱指标，可放宽）

**问题**：What type of intersections does the vehicle-group control approach target?

**来源**：A_Vehicle-Group-Based_Traffic_Control_Approach_at_Isolated_Signalized_Intersections_in_Mixed_Traffic_Environments.pdf 第 1 页

**标签**：ANSWERABLE（应回答）

**机器/Agent 备注**：Agent 复核（非人工确认，待用户抽查）：第 1 页包含回答依据，问题与来源页对应。

## 11. vehicle-002

- [ ] 问题能从来源页回答
- [ ] 文件名和页码正确
- [ ] answerable 标签正确
- [ ] 关键词合理（弱指标，可放宽）

**问题**：What problems does cooperative cruise control face in mixed traffic?

**来源**：A_Vehicle-Group-Based_Traffic_Control_Approach_at_Isolated_Signalized_Intersections_in_Mixed_Traffic_Environments.pdf 第 2 页

**标签**：ANSWERABLE（应回答）

**机器/Agent 备注**：Agent 复核（非人工确认，待用户抽查）：第 2 页包含回答依据，问题与来源页对应。

## 12. vehicle-003

- [ ] 问题能从来源页回答
- [ ] 文件名和页码正确
- [ ] answerable 标签正确
- [ ] 关键词合理（弱指标，可放宽）

**问题**：Why does centralized optimization of signal timing and trajectories become computationally difficult?

**来源**：A_Vehicle-Group-Based_Traffic_Control_Approach_at_Isolated_Signalized_Intersections_in_Mixed_Traffic_Environments.pdf 第 3 页

**标签**：ANSWERABLE（应回答）

**机器/Agent 备注**：Agent 复核（非人工确认，待用户抽查）：第 3 页包含回答依据，问题与来源页对应。

## 13. springboot-001

- [ ] 问题能从来源页回答
- [ ] 文件名和页码正确
- [ ] answerable 标签正确
- [ ] 关键词合理（弱指标，可放宽）

**问题**：该剪纸文化传播系统采用什么开发平台？

**来源**：22106091032-胡敏捷-基于SpringBoot的剪纸文化传播系统的设计与实现.pdf 第 6 页

**标签**：ANSWERABLE（应回答）

**机器/Agent 备注**：Agent 复核（非人工确认，待用户抽查）：第 6 页包含回答依据，问题与来源页对应。

## 14. springboot-002

- [ ] 问题能从来源页回答
- [ ] 文件名和页码正确
- [ ] answerable 标签正确
- [ ] 关键词合理（弱指标，可放宽）

**问题**：该系统使用什么数据库？

**来源**：22106091032-胡敏捷-基于SpringBoot的剪纸文化传播系统的设计与实现.pdf 第 11 页

**标签**：ANSWERABLE（应回答）

**机器/Agent 备注**：Agent 复核（非人工确认，待用户抽查）：第 11 页包含回答依据，问题与来源页对应。

## 15. springboot-003

- [ ] 问题能从来源页回答
- [ ] 文件名和页码正确
- [ ] answerable 标签正确
- [ ] 关键词合理（弱指标，可放宽）

**问题**：管理员登录功能的实现逻辑是什么？

**来源**：22106091032-胡敏捷-基于SpringBoot的剪纸文化传播系统的设计与实现.pdf 第 25 页

**标签**：ANSWERABLE（应回答）

**机器/Agent 备注**：Agent 复核（非人工确认，待用户抽查）：第 25 页包含回答依据，问题与来源页对应。

## 16. springboot-004

- [ ] 问题能从来源页回答
- [ ] 文件名和页码正确
- [ ] answerable 标签正确
- [ ] 关键词合理（弱指标，可放宽）

**问题**：活动信息管理页面允许管理员进行哪些操作？

**来源**：22106091032-胡敏捷-基于SpringBoot的剪纸文化传播系统的设计与实现.pdf 第 30 页

**标签**：ANSWERABLE（应回答）

**机器/Agent 备注**：Agent 复核（非人工确认，待用户抽查）：第 30 页包含回答依据，问题与来源页对应。

## 17. traffic-001

- [ ] 问题能从来源页回答
- [ ] 文件名和页码正确
- [ ] answerable 标签正确
- [ ] 关键词合理（弱指标，可放宽）

**问题**：What scenario does the proposed dual-mode platoon control method target?

**来源**：能源异构混合交通流中信号灯交叉口联网和自动驾驶车辆的双模排控.pdf 第 1 页

**标签**：ANSWERABLE（应回答）

**机器/Agent 备注**：Agent 复核（非人工确认，待用户抽查）：第 1 页包含回答依据，问题与来源页对应。

## 18. traffic-002

- [ ] 问题能从来源页回答
- [ ] 文件名和页码正确
- [ ] answerable 标签正确
- [ ] 关键词合理（弱指标，可放宽）

**问题**：What basic constraints apply to vehicle speed, acceleration, and position?

**来源**：能源异构混合交通流中信号灯交叉口联网和自动驾驶车辆的双模排控.pdf 第 7 页

**标签**：ANSWERABLE（应回答）

**机器/Agent 备注**：Agent 复核（非人工确认，待用户抽查）：第 7 页包含回答依据，问题与来源页对应。

## 19. traffic-003

- [ ] 问题能从来源页回答
- [ ] 文件名和页码正确
- [ ] answerable 标签正确
- [ ] 关键词合理（弱指标，可放宽）

**问题**：How does the H-CAV adjust control when it detects queued vehicles ahead?

**来源**：能源异构混合交通流中信号灯交叉口联网和自动驾驶车辆的双模排控.pdf 第 10 页

**标签**：ANSWERABLE（应回答）

**机器/Agent 备注**：Agent 复核（非人工确认，待用户抽查）：第 10 页明确说明检测到排队车辆后切换 adaptive platooning control。

## 20. traffic-004

- [ ] 问题能从来源页回答
- [ ] 文件名和页码正确
- [ ] answerable 标签正确
- [ ] 关键词合理（弱指标，可放宽）

**问题**：How does the study convert fuel consumption into equivalent electrical energy?

**来源**：能源异构混合交通流中信号灯交叉口联网和自动驾驶车辆的双模排控.pdf 第 6 页

**标签**：ANSWERABLE（应回答）

**机器/Agent 备注**：Agent 复核（非人工确认，待用户抽查）：第 6 页包含回答依据，问题与来源页对应。

## 21. unanswerable-motion

- [ ] 文档确实没有答案
- [ ] 确实应拒答
- [ ] answerable 标签正确
- [ ] 关键词合理（弱指标，可放宽）

**问题**：Did this motion-sickness study report the sample size of a real-driver road test?

**来源**：无（应拒答）

**标签**：UNANSWERABLE（应拒答）

**机器/Agent 备注**：Agent 复核（非人工确认，待用户抽查）：当前全文检索未发现该信息，按应拒答处理。

## 22. unanswerable-vehicle

- [ ] 文档确实没有答案
- [ ] 确实应拒答
- [ ] answerable 标签正确
- [ ] 关键词合理（弱指标，可放宽）

**问题**：Did this vehicle-group paper report a one-year field test at a real urban intersection?

**来源**：无（应拒答）

**标签**：UNANSWERABLE（应拒答）

**机器/Agent 备注**：Agent 复核（非人工确认，待用户抽查）：当前全文检索未发现该信息，按应拒答处理。

## 23. unanswerable-springboot

- [ ] 文档确实没有答案
- [ ] 确实应拒答
- [ ] answerable 标签正确
- [ ] 关键词合理（弱指标，可放宽）

**问题**：该剪纸文化传播系统是否部署在阿里云并提供了公网访问地址？

**来源**：无（应拒答）

**标签**：UNANSWERABLE（应拒答）

**机器/Agent 备注**：Agent 复核（非人工确认，待用户抽查）：当前全文检索未发现该信息，按应拒答处理。

## 24. unanswerable-traffic

- [ ] 文档确实没有答案
- [ ] 确实应拒答
- [ ] answerable 标签正确
- [ ] 关键词合理（弱指标，可放宽）

**问题**：Did this dual-mode platoon paper validate zero emissions using real vehicle tests?

**来源**：无（应拒答）

**标签**：UNANSWERABLE（应拒答）

**机器/Agent 备注**：Agent 复核（非人工确认，待用户抽查）：当前全文检索未发现该信息，按应拒答处理。
