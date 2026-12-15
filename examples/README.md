# 示例说明（合成输入，非正式案例）

本目录仅用于说明接口与完整流程，**不是**平台固定案例，也**不是**正式评分结果。真实使用时按 `/input/case.json`、`task.md` 与实际材料重建。

## 文件

- `sample_spec.json`：`figure.py` 的最小输入（两节点 + 一条 `flow` 边，含 `source`），与 `WORKFLOW.md` 中"最小示意 spec"一致。
- `sample_table.csv`：`data_legend.py` 条件过滤与分档/缺失记号的最小示例表（`A room 5 mV`、`B room NA mV`）。

## 调用方式

```sh
# ① 一键自检（在临时目录构造合成正反例，不碰任何正式输入）
python /skills/weekly-skill/example.py

# ② 最小节点图（输出：figure.svg / figure.pdf / figure.png / evidence.json）
python /skills/weekly-skill/figure.py /skills/weekly-skill/examples/sample_spec.json /app/work/sample-out
```

`figure.py` 输出里：
- `figure.svg` 保留 `<text>` 文字与带 `id` 的组/图元（`<g id="sample">`、`<g id="measurement">` 等）；
- `evidence.json` 是 `id → source` 台账，例如 `{"sample": "示例段1", "readout": "示例段2", "measurement": "示例段2"}`。

## 示意输出（示意，不是正式结果）

`example.py` 正常结束时应打印三行并退出码 0：

```
Branch, join, sourced feedback rendered; unmarked cycle rejected
Feedback lane clears nodes; generated labels can be audited directly.
Root-space transformed curve endpoints measured; reversed CSS arrow rejected.
```

其余工具的输入形态见 `../templates/`（流程 `flow_template.json`、层级 `hierarchy_template.json`、数据系列 `series_template.json`、局部编辑计划 `edit_plan_template.json`）；异常报错与处置见 `../references/exception_playbook.md`。
