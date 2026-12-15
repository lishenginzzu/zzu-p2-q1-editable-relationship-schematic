# 适用范围、方法边界与可复核证据

## 1. 适用与不适用（任务边界）

**适用**：从文字/表格/PDF 材料提取实体与关系，生成或修改科研流程、结构关系、概念示意图；原稿编辑（改语义、改图例、改数值映射）；导出前合规检查；交付可编辑源文件 + 导出件 + 来源与修改记录。

**不适用**（属于其他题目范围，遇到应直接说明不处理，不要硬套）：

- 统计图表的数值计算、统计方法选择、显著性检验；
- 海报封面、版式装饰、艺术插画、图像美化；
- 论文正文写作、文献综述；
- 只有位图截图、没有文本/表格/矢量源且无法 OCR 对照的输入（此时只能用"不能核验"的口径说明限制，不得编造实体或数值）。

## 2. 相对现有绘图工具的定位

| 现有方案 | 强项 | 不覆盖的地方（本技能补的位） |
|---|---|---|
| BioRender / 素材库类 | 现成图标库、拖拽美观 | 图标素材丰富但不绑定原文来源；不产出可核对的来源台账/数值复算/导出差异记录 |
| draw.io / Visio / PPT 形状 | 通用排版、协作编辑 | 不区分激活/抑制/包含/并列的图形语法校验；无 old-value 守卫（改错一句也不知道改了） |
| 裸 matplotlib / 手写 SVG | 完全自由、能画 | 无数据表驱动的图例联动；无受保护组校验；无 CSS marker 的真实端点测量；无来源定位台账 |
| Inkscape / Illustrator | 精细手工修改 | 编辑过程不留可审计的来源/旧值/新值/理由链 |
| 本技能 | 来源绑定 + 关系语义校验 + 数据驱动图例 + 可编辑源 + 真实导出检查 | **不代替**上述工具的美术能力；**不负责**统计推断、插画、写作；依赖外部渲染器（PDF/PNG 需要 poppler / Chromium / Inkscape 之一） |

适用条件：输入包含可引用的源文本、表格或矢量 SVG，并且需要"改一处能追溯、改数据图能跟着变、交出去还能继续改"的记录。若材料只有无法核对的截图或口述，收益显著下降，应按第 1 节边界处理。

## 3. 可复核的本地自检事实（合成输入，非平台案例）

以下均为运行本包自带 `example.py` 与本地合成样例时**实际观察到**的输出（不涉及任何官方案例或分数声明）。复核命令：

```sh
python /skills/weekly-skill/example.py
```

观察到（退出码 0，三行标准输出）：

- `Branch, join, sourced feedback rendered; unmarked cycle rejected` —— 分支/汇合/带 feedback 的回边能分层渲染；未标 `feedback` 的环被 `graphlib.CycleError` 拒绝；
- `Feedback lane clears nodes; generated labels can be audited directly.` —— feedback 回路带走节点上方，`relations.py` 可直接审计生成的标签；
- `Root-space transformed curve endpoints measured; reversed CSS arrow rejected.` —— `ports_audit.py` 在根 viewBox 坐标测得曲线端点距离 < 0.1，且把 `marker-end` 改成 `marker-start` 后被拒。

在本地合成样例上的其他实测（非平台案例）：

- `svg_proof.py --dpi 300` 对 600×340 的 SVG 导出 Chromium 路径 PNG，像素 1875×1063，`protected_changes=[]`，`modified` 只列出计划内 ID；
- `source_edit.py` + `data_legend.py`：值 5 在阈值 5 下归入高档（等于分界进下一档）；零计数档保留 `n=0`；缺失记号 `NA` 记为 `?`；`categories` 分支与 `bands` 分支均通过；改动未列入清单的 `protected` 组时被 `protected group changed` 拦截；
- `evidence.py`：`(12−3)/3 → 300%` 独立复算并命中成品文字；伪造引用被标进 `review_ids`；PDF 按页码 + 引文定位成功（`Fig. 2` 不误配 `Fig. 20`）；
- `verify.py`：通过 `--draft` 原子写入校验后的 `result.json`；缺字段、产物越界、完成态无产物、`case_id` 不符均报错。

## 4. 本包不做/做不到的事

- 不产出 EPS/TIFF（脚本只导出 SVG/PDF/PNG；案例若强制要求需另转并注明）；
- 不做统计检验、拟合与显著性标注；
- 不内置平台固定案例的答案或白板；对照由平台组织；
- 无渲染引擎时无法生成 PDF/PNG 预览，只能保留 SVG 源并在 `exceptions` 说明。
