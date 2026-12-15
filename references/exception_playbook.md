# 异常识别与处置（对应各脚本的实际报错）

处置原则：**能定位到源就修源；定位不到就如实停在那一步**，把限制写进 `exceptions`，不得用猜测数据、占位图或编造的成功状态替代。下列报错文字来自现有脚本源码，可直接对照。

| 情形 | 识别信号（脚本原话/现象） | 处置动作 | `exceptions` 写法 |
|---|---|---|---|
| 材料缺失：输入文件不存在、页码越界 | `FileNotFoundError`；`specify physical PDF page >=1`；证据报告 `source unreadable: ...` | 核对 `/input` 实际文件与 `task.md`；换正确的页码/文件重试；确实没有就在结果里声明 | `{"item":"...","type":"missing_material","detail":"..."}` |
| 扫描页无文本层 | `case_brief.py` 的 `pages_without_text` 非空；`evidence.py` 取证为空 | 渲染该页或 OCR 后核对原文再引用；OCR 文本在 `source` 注明"OCR 自第 N 页" | 记录 OCR 工具与页码；未核对前不得引用 |
| 描述冲突：同一实体两处方向/名称不一致 | 人工核对原文即可发现；`relations.py` 报 `check source or grouped label` 说明标签与主张不一致 | 回查原文优先级（正文图注 > 补充材料）；未能判定时在图上使用不表方向的关联线并在结果中标注不确定 | `{"item":"edge-x","type":"conflict","detail":"p.3 与 p.7 方向相反","status":"uncertain"}` |
| 图例与数据不符（分档/类别/零计数/单位） | `unit mismatch`；`unmapped source category`；`every selected entity needs explicit targets and a source record`；`ambiguous entity within condition`；`computed colour differs from legend for <id>`；`mapped labels overlap`；`rendered text differs` | 以数据表和工单定义为准重写 plan：核对 `where` 条件、`unit_column`、阈值与 `below`、缺失记号；不要改颜色迁就旧图 | 记录改前/改后值与依据页段 |
| 数值上出现"缺失"却是数字（或反之） | `numeric measurement cannot be a missing token` | 检查 `missing.tokens` 是否误收数值；检查源表该格真实内容 | 记录源表原始单元格 |
| 底稿被改动、旧值不匹配 | `original SVG changed; inspect bindings`；`stale ...`；`stale text or mixed content; select individual tspan` | 重新固定 `original_sha256`；对当前实际文本/属性重填 `old`；文本编辑必须指向无子节点的 `tspan` | 说明为何底稿变化（上一轮误改/换版本） |
| 目标元素缺失、ID 重复或指向错误 | `ambiguous or missing id <id>`；`duplicate SVG id: <id>`；`ambiguous SVG ID <id>` | 用 XML 解析列出现有 ID 重建映射；重名 ID 先消除歧义 | 记录处理方式与最终 ID |
| 箭头标记无效或方向不成立 | `marker does not resolve`；`marker differs from verified source legend`；`expected exactly one arrow marker`；`connector does not land on the declared ports in the declared direction` | 只允许引用原 SVG 中实际存在的 `<marker>`（或先由计划创建并核对定义）；按图例确认 marker 语义后再改；`ports_audit` 报错说明端点或方向不对，回改源文件而非放宽容差 | 记录对照的图例页段与实测距离 |
| 受保护组被动到 | `protected group changed: [...]`；`protected elements changed` | 撤销对未列入修改范围的对象操作；把保护清单与实际修改范围对齐 | 记录保护清单与实际变更 ID |
| 分层出现未标注的环 | `graphlib.CycleError`（`layers.py`） | 回查原文确认是否真有反馈环；有依据才加 `"feedback": true` | 记录环的原文依据页段 |
| 布局越界/不可读 | `out of bounds <id>`（figure.py：节点超出 [0,1] 画布）；文字 `empty or off-page` / `invisible` / `mapped labels overlap` | 缩小 `wh`/增大画布（`size`），或拆分子图；重跑直到 Chromium 检查通过 | 记录改前的图面问题与处置 |
| 字体缺失或字形不覆盖 | 渲染后出现方框/豆腐块；spec 的 `font` 族名不存在（matplotlib `findfont` 会静默回退，字宽测量可能失准，不报错） | 用本机已装覆盖任务文字的字体（`fc-list :lang=zh family` 查族名），在 spec 的 `font` 指定；导出后再目视核对一次 | 记录字体族与后备用字体；无法解决时降低为说明性文字 |
| 无渲染引擎或导出失败 | `svg_proof.py` 抛 `RuntimeError: SVG contains markers/patterns/masks; use Inkscape or install Playwright with Chromium`；`FileNotFoundError` 找不到 `pdftoppm`/`inkscape`；`browser did not decode final SVG` | 按本节"导出与字体"安装；若容器无浏览器也无 Inkscape，写明未验证并保留 SVG 源文件与已完成的部分 | `{"item":"export","type":"no_renderer","detail":"Chromium/Inkscape 均不可用","status":"partial"}` |
| 浏览器无法打开 | `ports_audit.py` / `data_legend.py` 抛 Playwright 错误 | 先试 `channel="chrome"` 或本机 chromium；仍不行则如实记"未验证"，不伪造测量结果 | 写明未验证项与原因 |
| 空白渲染或页面数不一致 | `blank rendering`；`deck and PDF page counts disagree; regenerate the preview` | 检查 viewBox/width/height 与导出页尺寸；PDF 预览必须由最终源重导，不复用旧预览 | 记录重新导出的参数 |
| 结果契约字段缺失 | `case_id mismatch or missing fields: {...}`；`wrong field type: <field>` | 回到 `case.json` 的 `output_contract` 原字段名逐个补；`case_id` 必须与输入一致 | 不改原契约、不自造替换字段 |
| 观察项待人工确认 | `evidence.py` 的 `review_ids` 非空 | 逐条看 `issues`：`source quote missing at declared locator` / `display differs from independently recomputed claim`；核对成功前不得声称"已核验" | 在 `exceptions` 列出 review_ids 与原因 |

补充：`svg_proof.py` 的退出码含义——`protected elements changed` 表示保护校验失败；`export-check.json` 仍会写出用于排查。所有脚本非零退出即失败，不要忽略退出码继续往下写 `result.json`。
