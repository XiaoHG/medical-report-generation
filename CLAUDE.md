# CLAUDE.md

本项目是贵州大学计算机科学与技术专业二年级研究生的**硕士学位论文开题报告**工作区，方向为**地氟病（氟斑牙）智能诊断与医学报告生成**。仓库同时包含开题报告文档、支撑系统代码（5 个 git submodule）、数据集说明、参考资料与历代版本计划。

- 选题（当前拟定）：**面向氟斑牙筛查的可解释、知识增强医学报告生成**
- 开题报告初稿截止：**11 月 24 日**；正式答辩预计 **12 月中旬**
- 正文语言：中文；术语、缩写按原文保留；格式规范与团队小论文一致

---

## 一、权威文件与优先级

发生冲突时按以下顺序执行：

1. **根目录 `README.md`**：导师要求，最高优先级，只读。不得修改。
2. **`Master_Plan/plan_v[版本号].md`**：项目总体计划，以最新版本为准；`Master_Plan/README.md` 规定版本迭代方式。
3. **`versions/v[版本号].md`**：论文撰写与版本迭代安排（如 `versions/v1.md`）。
4. **`notes.md`**：研究思路、架构设想、知识抽取 Prompt、实验想法。属于草稿性材料，可参考不可当作既定事实。
5. **`Resources/`**：往届同门开题报告（docx）与答辩 PPT（pptx），只借鉴**结构与规范**，不照抄内容。
6. **各 submodule 的 `README.md`、`AGENTS.md`、`versions/vN.md`**：模块实现现状与迭代记录，是描述系统能力的事实来源。

> ⚠️ 已知不一致：`Master_Plan/plan_v1.md` 当前内容是**乳腺癌组织病理（BreakHis/BACH）**研究计划，与本仓库的氟斑牙选题不符。引用计划内容前必须先向用户确认；不要把它当作本项目的既定方案直接写入开题报告。

---

## 二、目录结构

```text
medical-report-generation/            # 仓库根目录（git 仓库）
├── CLAUDE.md                         # 本文件：Claude Code 项目上下文
├── README.md                         # 导师要求（只读，最高优先级）
├── AGENTS.md                         # 历史遗留的 Codex 配置提问，非项目说明（被 .gitignore 忽略）
├── notes.md                          # 研究思路与灵感记录（被 .gitignore 忽略）
├── .gitmodules                       # 5 个子模块声明
├── Master_Plan/                      # 总体计划，plan_v[版本号].md
├── versions/                         # 论文版本安排，v[版本号].md
├── draft/                            # 论文/开题报告写作目录
│   ├── model-framework.drawio(.png/.svg)   # 系统总体架构图
│   └── paper/<YYYYMMDD_HHMMSS>/      # 每次迭代一个时间戳目录
│       └── manuscript.md             # 当前论文初稿（含占位实验与示例表格）
├── Resources/                        # 往届开题报告 docx + 答辩 pptx（只读）
├── references/                       # 分主题参考资料与链接（被 .gitignore 忽略）
│   ├── cnn-tranformer/  rag/  vlm/  llm-agent/
├── dataset/                          # 本地数据（被 .gitignore 忽略）
│   └── dental_fluorosis/             # 氟斑牙图像 4 等级 + 诊断图谱 PDF
├── MRG-01-CNN-Transformer/           # 子模块：视觉分级（CNN/Transformer + Ordinal + EDL）
├── MRG-02-RAG/                       # 子模块：LanceDB 医学知识库与三元组抽取
├── MRG-03-VLM/                       # 子模块：图文对齐 / 生成式报告
├── MRG-04-LLM-Agent/                 # 子模块：LLM/Agent 报告生成
└── MRG-05-Tooth-Seg/                 # 子模块：单牙检测（YOLO/RT-DETR 等）
```

说明：

- `MRG-01`～`MRG-05` 是**独立 git 仓库（submodule）**，各自有 README、AGENTS.md、`versions/`、`tests/`、`pyproject.toml`。修改代码时进入对应子模块处理，不要假定根仓库能统一提交。
- `references/`、`dataset/`、`output/`、`notes.md`、`AGENTS.md`、`.codex/` 被根 `.gitignore` 忽略，属于本地资料。
- macOS 生成的 `._*` 是 AppleDouble 元数据，不是项目内容，忽略即可。

---

## 三、系统模块地图

整体流程（对应 `draft/model-framework.drawio`）：

```text
口腔/牙齿图像
   ↓ MRG-05 单牙检测（YOLO / RT-DETR / Faster R-CNN / RetinaNet / RF-DETR）
单颗牙齿裁剪图
   ↓ MRG-01 视觉分级（ResNet50 + Ordinal + EDL）
等级概率 + 证据强度 + 不确定性（total / aleatoric / epistemic）
   ↓ MRG-03 视觉语言对齐 / 生成
关键词、结构化描述或报告文本
   ↓ MRG-02 知识库（LanceDB，三元组 + 原文证据）
可追溯的医学知识证据
   ↓ MRG-04 LLM / Agent（DeepSeek 等）
结构化辅助诊断报告（区分模型预测与临床诊断）
```

| 模块 | 职责 | 关键技术 / 入口 | 当前状态 |
|---|---|---|---|
| **MRG-05-Tooth-Seg** | 单类别 `tooth` 检测，输出检测框、可视化、JSON、单牙裁剪图；**不是**像素级分割，不输出 FDI 牙位或氟斑牙分级 | Ultralytics YOLO 系 + torchvision 检测器 + RT-DETRv2/RF-DETR 独立后端；`cli/main.py` | 主数据集 `dataset/OMNI_COCO`（before/after，train 2481 / val 857 / test 828）；已有 v1–v15 迭代记录，v15 为 OralDINO 预训练配置 |
| **MRG-01-CNN-Transformer** | 氟斑牙四级分级（normal/mild/moderate/severe），输出证据、Dirichlet alpha、三类不确定性 | ResNet50 + Ordinal + EDL；`cli/train.py`、`cli/predict.py` | 最小可运行闭环，输出 `predictions.json` |
| **MRG-03-VLM** | 图像—文本对齐与报告输出 | v1：轻量图像/文本编码器 + 对比学习 + 等级分类 + 检索式输出；v2：轻量端到端生成 baseline；v3：计划接入 MedMO/开源医学 VLM + LoRA | v1/v2 已跑通；v2 明确不是 MedMO 复现；v3 为规划 |
| **MRG-02-RAG** | 医学知识库构建：网页/PDF/Markdown/PubMed 摘要 → 分块 → LLM 三元组抽取 → LanceDB | BGE-M3 embedding，`knowledge_triples` 表；**不使用 Neo4j**；`cli/trafilatura.py`、`extract_triples.py`、`build_knowledge_base.py`、`query_knowledge_base.py` | v1/v2 已有实现与测试 |
| **MRG-04-LLM-Agent** | 将模块一预测结果 + 模块二检索结果组织为 Markdown 医学报告 | DeepSeek API（`deepseek-chat`）；v1 `cli/generate_report.py` 单报告；v2 `cli/generate_reports_v2.py` 批量 JSON | v1/v2 已实现；当前不含图像重新推理，不做临床决策 |

**合规边界**：所有报告均属“医学辅助分析”，必须区分模型预测与临床诊断，不得自动确诊、开药、制定治疗方案或作预后判断；最终须由执业医师审核。报告末尾固定包含免责声明。

---

## 四、数据集与标注约定

### 氟斑牙图文数据

- 原始目录：`dataset/dental_fluorosis/image/`（根目录），以及 `MRG-03-VLM/dataset/dental_fluorosis/` 内的同一套整理数据。
- 四个等级与样本量：`01-normal` 266、`02-mild` 163、`03-moderate` 89、`04-severe` 211（合计 729）。
- `MRG-03-VLM` 中 `train/`、`val/`、`test/` 为固定策略切分；**`test/` 只在模型定型后做最终验收**，不得参与训练、验证或调参。
- 每张图对应同名 JSON，至少包含 `filename`、`grade`、`description`，另有 `appearance`、`diagnostic_basis`、`clinical_comment` 等字段；训练时多个文本字段合并为完整报告文本。
- 分级与描述边界以 `氟斑牙诊断图谱.pdf` 为准；补充资料见 `references/sources.md`、`sources.json`。

### 牙齿检测数据（MRG-05）

- `dataset/OMNI_COCO/before` 与 `after` 两版，各含 train/val/test 与 labels，图像与标签按文件 stem 一一对应。
- 标签为 YOLO 格式：`class x_center y_center width height`，归一化到 `[0,1]`，类别仅 `tooth`（id 0）。
- `test` 为有标签独立评估集，调参阶段不得反复使用其指标。
- Ultralytics 需要标准 `images/` + `labels/` 视图；Kaggle 启动器会复制生成，**不要用符号链接**。

### 通用原则

- 不虚构样本量、指标、实验结论或参考文献；缺失内容明确标注“待补”。
- 不混合患者/牙齿级与图像级划分来报指标；避免数据泄漏。
- 根目录 `dataset/`、`references/` 为本地资料，不复制进 `draft/`。

---

## 五、写作与工作约定

1. **任务依据**：以根 `README.md` 的导师要求为准安排内容与时间；计划以最新 `Master_Plan/plan_v*.md` 和 `versions/v*.md` 为准。
2. **写入位置**：论文/开题报告正文写入 `draft/paper/<YYYYMMDD_HHMMSS>/manuscript.md`；每次迭代新建时间戳目录，不覆盖旧版本，中间产物放同一目录。架构图放 `draft/`。
3. **不改动既有文件**：除非用户明确要求，不修改 `README.md`、`Resources/` 下的 docx/pptx、各子模块的既有文档与代码；`CLAUDE.md` 仅在用户要求时更新。
4. **参考资料使用**：可分析 `Resources/` 中往届开题报告的结构（研究背景、国内外研究现状、研究内容、技术路线、进度安排、参考文献等），借鉴规范但不照抄。
5. **学术规范**：中文正文；参考文献必须真实可查，不编造；不伪造实验数值、图表或专家评价；初稿中未完成部分用明确的占位与说明，不用编造内容填空。
6. **选题约束**：必须与地氟病相关，可选方向包括诊断报告生成、可解释性验证、与其他疾病（氟骨症、石骨症、骨质疏松、强直性脊柱炎；氟斑牙与牙齿变色、龋齿）的对比分析、辅助诊断、智能诊断关键技术等。
7. **时间节点**：开题报告初稿 11 月 24 日前完成；正式答辩预计 12 月中旬。
8. **子模块操作**：MRG-01～05 是独立仓库；只改用户指定范围，不擅自提交或推送；跨模块改动需说明影响。
9. **版本记录**：计划/方案变更写入 `versions/` 或对应模块的 `versions/vN.md`，不要静默改动历史版本。

---

## 六、常用命令

各模块均以 `pyproject.toml` 管理，建议在项目虚拟环境/conda 环境中执行 `pip install -e .`。

```bash
# MRG-01 视觉分级
cd MRG-01-CNN-Transformer
pip install -e .
python cli/train.py   --data-root dataset/dental_fluorosis/image --output-dir output/train
python cli/predict.py --checkpoint output/train/<date>/best_model.pt \
                      --input dataset/dental_fluorosis/image --output-dir output/predict

# MRG-02 知识库
cd MRG-02-RAG
pip install -e ".[test,pdf,web,knowledge-base,embedding]"
python cli/trafilatura.py --query "dental fluorosis pathogenesis" --max-results 20
python cli/extract_triples.py --input-dir ./references --output-dir ./output
python cli/build_knowledge_base.py
python cli/query_knowledge_base.py

# MRG-03 图文对齐 / 生成
cd MRG-03-VLM
pip install -e .
medmo-v1-train ; medmo-v1-predict
# 或 python cli/train_v1.py / cli/predict_v1.py；v2 对应 train_v2.py / predict_v2.py

# MRG-04 报告生成（需 DeepSeek API Key）
cd MRG-04-LLM-Agent
pip install -e .
export DEEPSEEK_API_KEY="..."          # 只从环境变量读取，禁止写入代码或仓库
python cli/generate_report.py --data-dir dataset/module-1/predict --output output/v1_report.md
python cli/generate_reports_v2.py --data-module_1-dir dataset/module-1/predict \
                                  --data-module_2-dir dataset/module-2

# MRG-05 牙齿检测
cd MRG-05-Tooth-Seg
pip install -e ".[train,dev]"
python cli/main.py validate --data <dataset-view>
# 训练入口见 README：--model / --weights，支持 yolo11n/s、yolov8m、rtdetr-l 等
```

**环境注意**

- 本机为 macOS；部分子模块文档中的路径与命令来自 Windows（如 BGE-M3 默认 `D:\papers\models\bge-m3`），需用 `--embedding-model` 指定本地实际路径。
- MRG-05 的重训练在 `lab_train/`（Linux + GPU）、Kaggle 或 Colab 中执行，本地通常只做数据校验与推理。
- 未配置 `DEEPSEEK_API_KEY` 时 MRG-04 会明确报错退出，不要用硬编码密钥规避。

---

## 七、版本迭代与产出检查

- `Master_Plan/plan_vN.md`：总体计划，最新版为准。
- `versions/vN.md`：论文写作安排，记录每版目标、边界、交付物。
- `draft/paper/<时间戳>/manuscript.md`：论文/开题报告正文，`v1.md` 要求先出详细大纲，再写完整初稿；缺失实验处必须预留并说明，不得因缺数据而不完整。
- 各子模块 `versions/vN.md`：模块级迭代记录（MRG-05 已到 v15）。
- 产出前自查：结论是否有实验支撑、是否区分模型预测与临床诊断、参考文献是否可查、格式是否与团队小论文一致。

## 八、当前状态与待办（2026-11-12）

- 系统侧：五个模块均有可运行原型与版本记录；视觉分级、图文对齐、知识库构建、报告生成链路已打通。
- 文档侧：`draft/paper/20260913_112421/manuscript.md` 已有约 550 行初稿（含占位实验、示例图表、附录）；开题报告正文尚需按 `Resources/` 结构与导师要求整理成稿。
- 待补：真实训练/评测数值、专家评价、外部验证、完整参考文献、开题答辩 PPT。
- 时间紧：距 11 月 24 日初稿截止约 12 天，优先保证开题报告成稿完整、图表清晰、文献齐全。
