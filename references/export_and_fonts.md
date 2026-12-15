# 依赖、安装、字体与导出参数

## 运行环境与安装

脚本只用 Python 标准库 + 下列第三方包；外部命令仅用于 PDF/PNG 导出与 PDF 文本定位。

| 依赖 | 用途（哪个脚本用） | 已验证组合 | 安装 |
|---|---|---|---|
| Python 3.10+ | 全部 | 3.13 上实测通过（3.10 语法兼容） | — |
| `lxml` | `source_edit.py`、`data_legend.py`、`hierarchy.py` | 最新稳定版 | `pip install lxml` |
| `Pillow` | `verify.py`、`data_legend.py`、`hierarchy.py`、`svg_proof.py` | 最新稳定版 | `pip install pillow` |
| `matplotlib` 3.6+ | `figure.py`、`layers.py`、`example.py`；`hierarchy.py` 只借用其字体查找 | 3.11.2 实测（需支持 `layout="constrained"` 与 `svg.fonttype`） | `pip install matplotlib` |
| `playwright` + Chromium | `data_legend.py`、`ports_audit.py`、`svg_proof.py`（Chromium 渲染路径）、`example.py` 的端口测试 | Chromium（playwright 自带） | `pip install playwright && playwright install chromium` |
| `PyMuPDF`（`fitz`） | `case_brief.py` 的 PDF 定位；`svg_proof.py` 无 Inkscape/CairoSVG 时的 PDF 输出 | 最新稳定版 | `pip install pymupdf` |
| `poppler`：`pdftoppm` / `pdftotext` / `pdfinfo` | `svg_proof.py` 栅格化 PNG；`evidence.py` 读 PDF 页文字；`verify.py` 无 fitz 时数 PDF 页 | poppler-utils / MiKTeX 自带 | Linux: `apt-get install poppler-utils`；macOS: `brew install poppler`；Windows: 安装 poppler 或 MiKTeX |
| Inkscape（可选，优先） | `svg_proof.py` 若有 `inkscape` 命令会优先用它导 PDF | 未强依赖 | `apt-get install inkscape`（体积大，可不装，走 Chromium 路径） |
| `cairosvg`（可选） | `svg_proof.py` 无 markers/patterns 时的第二备选 | 需要系统 `libcairo` 动态库；**缺库时会让 `svg_proof.py` 以 `OSError` 失败（不是 ImportError）** | `pip install cairosvg`；Windows 建议不装，装了就确保 `libcairo` 可用 |
| `python-pptx`（可选） | 仅当案例要求 `.pptx` 时 `verify.py` 才会用到 | — | `pip install python-pptx` |

快速安装（Linux 容器）：

```sh
pip install lxml pillow matplotlib playwright pymupdf
python -m playwright install --with-deps chromium
apt-get update && apt-get install -y poppler-utils
```

自查命令（在容器里先跑，别等到出图时才失败）：

```sh
python -c "import lxml, PIL, matplotlib, playwright, fitz; print('py deps ok')"
command -v pdftoppm pdftotext pdfinfo inkscape chromium || true
```

## 字体

- `figure.py`：`spec["font"]` 写入 `font.family`（默认 `DejaVu Sans`）；`svg.fonttype = "none"` 让 SVG 保留 `<text>`，`pdf.fonttype = 42` 让 PDF 嵌入 TrueType 但文字可选。
- `hierarchy.py`：`spec["font"]` 经 matplotlib `findfont` + `PIL.ImageFont.truetype` 实测文字宽度。**字体不存在时 matplotlib 会静默回退到默认字体**，宽度测量可能与实际渲染不符 → 必须用真实存在的族名，并在导出后目视核对。
- 中文字体：`DejaVu Sans` **不含 CJK**，中文标签会出豆腐块。选本机实际安装的 CJK 字体（如 `Noto Sans CJK SC`、`Source Han Sans SC`、`WenQuanYi Zen Hei`、`Microsoft YaHei`）填入 `font`；用 `fc-list :lang=zh family | head` 先查可用族名。
- 替换字体后必须重导并重新目视核对字宽与溢出（`svg_proof.py` 只查像素非空，不替你判读字形）。

## 导出参数与物理尺寸

- `svg_proof.py --dpi N`：PNG 像素 = PDF 页面点 × N/72；对 SVG 的 `width="600" height="340"`（px 单位，96 px/in），300 dpi 输出为 1875×1063（本包实测值）。
- 页面尺寸取自 SVG 的 `width`/`height` 显式单位（`px`/`pt`/`mm`/`cm`/`in`）或 `viewBox`；无单位时按 px。Chromium 路径用 `@page size: <w>px <h>px` 严格对齐 SVG 画布。
- 推荐档位（见 `presets/journal_presets.json`）：屏幕 150 dpi；投稿默认 300 dpi；纯线稿 600 dpi；细密组合图 1200 dpi。字号下限 6 pt（成图后）、线宽下承 0.5 pt。
- 含 `marker`/`pattern`/`mask`/`filter` 的 SVG **必须**走 Inkscape 或 Chromium（基础转换器会丢箭头/涂黑网纹）；`svg_proof.py` 会自动选路。
- `svg_proof.py` 输出 `export-check.json`：`renderer`、`pixels`、`ink_bounds`、`dpi`、以及给了 `--before` 时的 `added`/`removed`/`modified`/`protected_changes`/`changed_pixel_bounds`。这几个字段就是导出检查的书面证据。
- 导出件永远是"最终源文件"的产物：先改源 SVG → 重新导出 → 核对 → 再写 `result.json`；不要把旧预览复制成新导出件。

## 常见产物链

```sh
S=/skills/weekly-skill
# ① 解析案例与定位原文
python "$S/case_brief.py" /input /app/work/brief.json --find "Fig. 2"
# ② 新建流程 / 层级 / 数据系列
python "$S/layers.py"   /app/work/flow.json   /app/work/flow-out
python "$S/hierarchy.py" /app/work/struct.json /app/work/hier-out
python "$S/figure.py"   /app/work/series.json /app/work/series-out
# ③ 原稿局部编辑 + 图例绑定
python "$S/source_edit.py" original.svg plan.json revised.svg
# ④ 校验收口
python "$S/ports_audit.py" revised.svg expect.json ports.json
python "$S/evidence.py" /input claims.json revised.svg checked.json
python "$S/verify.py" /input/case.json /app/output --draft /app/work/result-draft.json
```
