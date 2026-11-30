# Task059：目标选择器与推理期指针诊断

日期：2026-11-30
状态：selector 已验证；oracle 指针诊断完成（负结果）；未启动 330 评测。

## 1. Selector（Counterfactual Target Selection）

- 数据：149 条有效（150 个 055 状态，1 条目标不在 agentview 被跳过）；同场景/同初态配对（tomato_cheese / tomato_butter 的 50 对 state_sha256 相同）。
- 模型：crop CNN + 物体名 embedding + 指令"名字集合"上下文 → 每候选打分；CE（配对伙伴为隐式硬负例）。
- 结果：**单条 100%、配对 100%（49 对）**；训练在 epoch 40 从 0.69 跃迁到 1.0；交叉任务：番茄系→汤罐系 100%，仅汤罐训练→番茄对配对 0%（说明必须见过 cheese/butter 两个目标才能学会区分）。
- 注意：首版 crop 用了错误的相机投影（E 被当 W2C），重建后仍 100%，确认不是错位泄漏。

## 2. 推理期指针（oracle，GT 目标）

H0@1000 冻结；在 agentview 上给 GT 剩余目标画标记后送入策略；同 seed 对比（s000–s029）：

| 变体 | 奶酪 | 黄油 | 总 | 同 seed H0 |
|---|---:|---:|---:|---:|
| H0 基线 | 60% (18/30) | 16.7% (5/30) | 38.3% (23/60) | — |
| 细框（3px 空心） | 70% (21/30) | 6.7% (2/30) | 38.3% (23/60) | 净 0 |
| 强填充（45% 填充+十字） | 66.7% (20/30) | 3.3% (1/30) | 35.0% (21/60) | 净 −3.3pp |

- 标记 100% 生效（drawn 2596 / 2746 / 2846）。
- **策略确实对指针有反应（奶酪 +7~10pp），但黄油持续变差（−10~−13pp）**；净效应 ≤ 0。
- 强填充可能部分遮挡小目标（黄油），但细框不遮挡也同样伤黄油，说明不是单纯遮挡问题。

## 3. 结论

1. **"目标选择信号"不是推理期的瓶颈**：即使给 oracle 的正确目标位置，H0 的总 SR 也不会提升；黄油反而被干扰。
2. CTS（selector → 指针）即使 selector 完美，上限也只是 H0（净零）；**不应启动 330 评测**。
3. 与 058 一致：数据训练能移动 cheese/butter 取舍（T 臂 cheese 88%），但代价是 9 任务 10；推理期注入不改变取舍。
4. 若要继续方法线，只剩：训练 adapter/soft prompt（更贵、不确定），或正面解决黄油接地（数据/视觉技能）。否则以 benchmark + 机制 finding 收束。

## 4. 复现索引

- selector 数据/权重：`composition059-selector-002/`（selector.pt，149 条）
- 指针评测：`composition059-oracle-marker-60b`（细框）、`composition059-oracle-marker-60c`（强填充）
- 代码：`egrs/composition059/{selector,build_selector_data,marker,evaluation}.py`（部署在 `code/task058-eval-v1`）
