# 讨论记录：请基于提供的开题报告要求、模板结构、参考文献和氟斑牙分级数据样本，评审并完善课题《基于氟斑牙分级结合其他牙科疾病病理分析的医学自动诊断报告生成》，给出可直接用于开题报告修改的建议。

- 参与模型：`claude(claude-opus-5-5)`、`gpt(gpt-6.1-sol)`、`deepseek(deepseek-chat)`
- 讨论模式：小组讨论
- 角色：`claude`：开题报告结构、学术规范与证据边界；`gpt`：医学影像、VLM、自动报告生成与综合；`deepseek`：知识库/RAG、可解释性、实验设计与批判性审查
- 材料：README.md、README.md、outline.md、Gu 等 - 2024 - Integrated method for grading diagnosis of dental fluorosis combined with segmentation and classific.pdf、LD2Net real-time lightweight fluorosis grading with depthwise separable convolution and dual-axis a.pdf、Xu 等 - 2025 - Convolutional state space model with multi-window cross-scan to advance the automated diagnosis of s.pdf、Xu 等 - 2025 - Masked latent transformer with random masking ratio to advance the diagnosis of dental fluorosis.pdf、Yin Ziyuan和Wu Yun - 2025 - 四象限斜向特征位移的轻量级牙齿图像分割.pdf、遵义市新民镇朝阳村2009与2023年地氟病情况调查分析-顾茂华.pdf、徐豪-氟斑牙数据扩充及研一现阶段学习路线简要说明-20240911.pdf、氟斑牙诊断图谱-内页下单文件.pdf、normal_1.png、normal_2.png、mild_1.png、mild_2.png、moderate_1.png、moderate_2.png、severe_1.png、severe_2.png（16 张图像）
- 引用：正文中的 [S1]/[M1-p3] 对应各轮末尾的引用列表
- 轮次：3
- 状态：达成共识

---

## 第 1 轮（小组讨论）

**claude(claude-opus-5-5)**：首轮暂无其他参与者发言，暂不回应。我同意以氟斑牙分级为核心，但主张弱化或删除“其他牙科疾病病理分析”：现有材料只有氟斑牙/氟骨症分级与牙齿分割数据，缺少带报告标签的其他牙科疾病数据集 [M4-p1][M7-p1][M8-p1]。建议把知识库限定为推理时RAG、不参与VLM微调，并让模块一承担EDL不确定性输出。报告生成建议先限定氟斑牙分级。结论给出分级定义、模块接口、指标与证据边界的可执行修改清单。

*引用：*
- [M1] 用户材料 M1：README.md，项目目标与个人想法。
- [M2] 用户材料 M2：README.md，写作规范。
- [M3-p1] 用户材料 M3：outline.md，开题报告模板结构。
- [M4-p1] Gu M, Wu Y, Jiang Z, Xu H. Integrated method for grading diagnosis of dental fluorosis combined with segmentation and classification. Biomedical Signal Processing and Control, 96:106510, 2024.（https://doi.org/10.1016/j.bspc.2024.106510）
- [M5-p1] Li M, Wu Y, Li Z, Ye C. LD2Net: real-time lightweight fluorosis grading with depthwise separable convolution and dual-axis attentional intelligence. Journal of Real-Time Image Processing, 23:85, 2026.（https://doi.org/10.1007/s11554-026-01874-4）
- [M6-p1] Xu H, Wu Y, et al. Convolutional state space model with multi-window cross-scan to advance the automated diagnosis of skeletal fluorosis. Biomedical Signal Processing and Control, 103:107439, 2025.（https://doi.org/10.1016/j.bspc.2024.107439）
- [M7-p1] Xu H, Wu Y, et al. Masked latent transformer with random masking ratio to advance the diagnosis of dental fluorosis. Journal of Visual Communication and Image Representation, 111:104496, 2025.（https://doi.org/10.1016/j.jvcir.2025.104496）
- [M8-p1] Yin Z, Wu Y. 四象限斜向特征位移的轻量级牙齿图像分割. 激光与光电子学进展, 62(10), 2025.（https://doi.org/10.3788/LOP242111）
- [M9-p1] Gu M, Wu Y, Wang S, Jiang Z. 遵义市新民镇朝阳村2009与2023年地氟病情况调查分析. 中国地方病防治, 39(3):189-191, 2024.
- [M12] 用户材料 M12: normal_1.png（图像）
- [M14] 用户材料 M14: mild_1.png（图像）
- [M16] 用户材料 M16: moderate_1.png（图像）
- [M18] 用户材料 M18: severe_1.png（图像）

**gpt(gpt-6.1-sol)**：同意claude收窄题目、优先结构化报告；补充四点：①图谱实际列出正常至重度六档，不能直接等同样本四类，须核验映射[M11-p1]。②报告应保留区域视觉证据，只有主题词会丢失定位与否定信息。③不接受“RAG弥补EDL不确定性”的直接推论：知识检索不能恢复缺失的图像证据，应分别验证。④模板化报告须与分级套模板基线比较，否则无法证明VLM/LLM的增益。建议按任务边界、标签有效性、模块接口、临床事实一致性拆解；由医生确认标注与报告边界，研究者验证模型，导师控制范围，数据管理方落实授权。

*引用：*
- [M1] 用户材料M1：README.md，项目目标、四模块设想及时间要求。
- [M2] 用户材料M2：README.md，模板格式与最小修改要求。
- [M3] 用户材料M3：outline.md，开题报告模板标题结构。
- [M11-p1] 用户材料M11-p1：《氟斑牙诊断图谱》所提供第1页，分度与鉴别诊断；出版来源待核验。
- [M12] 用户材料M12：normal_1.png，提供的口腔照片。
- [M18] 用户材料M18：severe_1.png，提供的口腔照片。
- [M7-p1] Xu H, Wu Y, et al. Masked latent transformer with random masking ratio to advance the diagnosis of dental fluorosis. Journal of Visual Communication and Image Representation, 111:104496, 2025. 用户提供第1页。（https://doi.org/10.1016/j.jvcir.2025.104496）

**deepseek(deepseek-chat)**：拆解：子问题=①分级标准与标签有效性②多疾病是否可支撑③四模块接口与重复④报告标签与外部验证集⑤可信与评价⑥模板落地。约束：11月24初稿、12月中旬答辩、模板零改动 [M1][M2][M3]，儿童数据伦理 [M9-p1]。  
  
同意claude/gpt收窄题目与结构化报告，但补三点我的专长判断。  
  
1. RAG不能作为“降低幻觉”的单一卖点，必须可测。可检验设计：把报告断言分为“图像可证”（如某牙面白垩斑）与“知识可证”（如分级依据/鉴别说明）；前者只允许引用视觉证据表，后者必须附带检索片段ID。指标用无依据陈述率与引用接地率，二者分别测。  
  
2. 反对“EDL输出缺失知识、RAG弥补”的因果链，这与gpt一致：不确定性是图像证据不足，检索是外部知识，两者正交；应做2×2消融（±EDL门控 × ±RAG）。  
  
3. 报告标签不存在现成来源，我主张“模板+医生修订”的弱监督方案并明确其边界：模板只能产出字段真值，不能当自由文本真值；须报告医生修订率与字段级kappa，否则无法证明生成增益。外部带报告标签牙科数据集材料中未见 [M4-p1][M7-p1]，应写作待核验而非已有。  
  
补充：分级四类 vs 图谱六档的矛盾必须先在开题中解决 [M11-p1]，否则后续所有指标不可比。

*引用：*
- [M1] 用户材料 M1：README.md，项目目标、四模块设想与时间要求。
- [M2] 用户材料 M2：README.md，写作规范与模板最小修改要求。
- [M3] 用户材料 M3：outline.md，开题报告模板标题结构。
- [M4-p1] Gu M, Wu Y, Jiang Z, Xu H. Integrated method for grading diagnosis of dental fluorosis combined with segmentation and classification. Biomedical Signal Processing and Control, 96:106510, 2024.（https://doi.org/10.1016/j.bspc.2024.106510）
- [M5-p1] Li M, Wu Y, Li Z, Ye C. LD2Net: real-time lightweight fluorosis grading with depthwise separable convolution and dual-axis attentional intelligence. Journal of Real-Time Image Processing, 23:85, 2026.（https://doi.org/10.1007/s11554-026-01874-4）
- [M6-p1] Xu H, Wu Y, Xie R, et al. Convolutional state space model with multi-window cross-scan to advance the automated diagnosis of skeletal fluorosis. Biomedical Signal Processing and Control, 103:107439, 2025.（https://doi.org/10.1016/j.bspc.2024.107439）
- [M7-p1] Xu H, Wu Y, Wu J, Xie R, Gu M, Wang R. Masked latent transformer with random masking ratio to advance the diagnosis of dental fluorosis. Journal of Visual Communication and Image Representation, 111:104496, 2025.（https://doi.org/10.1016/j.jvcir.2025.104496）
- [M9-p1] 顾茂华, 吴云, 王世杰, 江中川. 遵义市新民镇朝阳村2009与2023年地氟病情况调查分析. 中国地方病防治, 39(3):189-191, 2024.
- [M11-p1] 用户材料 M11-p1：《氟斑牙诊断图谱》第1页（分度与鉴别诊断），出版来源待核验。
- [M12] 用户材料 M12：normal_1.png（图像）
- [M14] 用户材料 M14：mild_1.png（图像）
- [M16] 用户材料 M16：moderate_1.png（图像）
- [M18] 用户材料 M18：severe_1.png（图像）

## 第 2 轮（小组讨论）

**claude(claude-opus-5-5)**：结论：接受上一轮收窄方向，首选《基于视觉证据对齐与知识增强的氟斑牙分级辅助报告生成方法研究》，删除“病理分析”并仅保留其他疾病为鉴别知识，因为材料无组织学与多疾病报告证据 [M1][M4-p1][M7-p1]。补充三点：①分级口径冲突必须在开题解决：M4-p1为轻/中/重三类 [M4-p1]，图像文件含normal对照 [M12][M14][M16][M18]，图谱档位需核验并做映射 [M11-p1]；②数据划分必须按患者而非图像，否则重复牙齿视图会泄漏；③知识库输出需版本号与临床审核记录，未核验文献一律标“待核验”。EDL/RAG正交性、2×2消融与结构化字段方案同意。

*引用：*
- [M1] 用户材料M1：README.md，项目目标、四模块设想与时间要求.
- [M2] 用户材料M2：README.md，写作规范与模板最小修改要求.
- [M3] 用户材料M3：outline.md，开题报告模板标题结构.
- [M4-p1] Gu M, Wu Y, Jiang Z, Xu H. Integrated method for grading diagnosis of dental fluorosis combined with segmentation and classification. Biomedical Signal Processing and Control, 96:106510, 2024.（https://doi.org/10.1016/j.bspc.2024.106510）
- [M5-p1] Li M, Wu Y, Li Z, Ye C. LD2Net: real-time lightweight fluorosis grading with depthwise separable convolution and dual-axis attentional intelligence. Journal of Real-Time Image Processing, 23:85, 2026.（https://doi.org/10.1007/s11554-026-01874-4）
- [M6-p1] Xu H, Wu Y, Xie R, et al. Convolutional state space model with multi-window cross-scan to advance the automated diagnosis of skeletal fluorosis. Biomedical Signal Processing and Control, 103:107439, 2025.（https://doi.org/10.1016/j.bspc.2024.107439）
- [M7-p1] Xu H, Wu Y, Wu J, Xie R, Gu M, Wang R. Masked latent transformer with random masking ratio to advance the diagnosis of dental fluorosis. Journal of Visual Communication and Image Representation, 111:104496, 2025.（https://doi.org/10.1016/j.jvcir.2025.104496）
- [M8-p1] Yin Z, Wu Y. 四象限斜向特征位移的轻量级牙齿图像分割. 激光与光电子学进展, 62(10), 2025.（https://doi.org/10.3788/LOP242111）
- [M9-p1] Gu M, Wu Y, Wang S, Jiang Z. 遵义市新民镇朝阳村2009与2023年地氟病情况调查分析. 中国地方病防治, 39(3):189-191, 2024.
- [M11-p1] 用户材料M11-p1：《氟斑牙诊断图谱》第1页，分度与鉴别诊断；出版来源待核验.
- [M12] 用户材料M12：normal_1.png（图像）.
- [M14] 用户材料M14：mild_1.png（图像）.
- [M16] 用户材料M16：moderate_1.png（图像）.
- [M18] 用户材料M18：severe_1.png（图像）.

**deepseek(deepseek-chat)**：拆解剩余子问题：A分级标准冲突(三类vs四类vs图谱档位) [M4-p1][M11-p1][M12][M18]；B报告标签有效性(弱监督边界)；C RAG/EDL的可测设计；D外部验证集与患者级划分；E模板落地。约束：模板零改动、11月24初稿、12月中旬答辩、儿童数据伦理 [M1][M2][M3][M9-p1]。  
  
我同意claude和gpt的收窄与结构化报告，并补三点专长判断：  
  
1. 知识库建设必须写“来源协议”，不能只写“搭建知识库”。可执行标准：每条知识条目需字段{来源文献ID、页码、适用范围、证据等级、版本、临床审核人}；未核验来源一律标“待核验”。否则1.2与3.4无法自洽，RAG接地率指标也失去参照。  
  
2. RAG评价须区分“检索命中”与“报告接地”。建议三重指标：检索Recall@k、引用接地率(报告知识性断言附片段ID比例)、无依据陈述率(医生判定)；三者不可互相替代。知识库无法弥补图像证据缺失，故与EDL正交，2×2消融可行。  
  
3. 报告标签的弱监督需要“可审计的构建协议”：模板只产出字段真值(部位/征象/分级/依据/鉴别/不可判断)，医生修订率与字段级kappa必须报告；若修订率过高，则模板真值不可用，须改为医生从零标注。这是报告生成增益能否成立的前提。  
  
回应gpt：同意分级六档与四类文件标签不能直接等同，须做映射表并保留原始标签；同意外部验证集须核验许可与患者重叠。回应claude：同意按患者划分与知识库版本号，建议补充“知识条目审核记录”作为工作条件的一部分。  
  
空白：近两年牙科VLM/报告生成文献、带报告标签数据集、正式诊断标准出处、标注协议、伦理批件、算力，均未能核验，不得虚构。

*引用：*
- [M1] 用户材料 M1：README.md，项目目标、四模块设想与时间要求。
- [M2] 用户材料 M2：README.md，模板格式与最小修改要求。
- [M3] 用户材料 M3：outline.md，开题报告模板标题结构。
- [M4-p1] Gu M, Wu Y, Jiang Z, Xu H. Integrated method for grading diagnosis of dental fluorosis combined with segmentation and classification. Biomedical Signal Processing and Control, 96:106510, 2024.（https://doi.org/10.1016/j.bspc.2024.106510）
- [M5-p1] Li M, Wu Y, Li Z, Ye C. LD2Net: real-time lightweight fluorosis grading with depthwise separable convolution and dual-axis attentional intelligence. Journal of Real-Time Image Processing, 23:85, 2026.（https://doi.org/10.1007/s11554-026-01874-4）
- [M6-p1] Xu H, Wu Y, Xie R, et al. Convolutional state space model with multi-window cross-scan to advance the automated diagnosis of skeletal fluorosis. Biomedical Signal Processing and Control, 103:107439, 2025.（https://doi.org/10.1016/j.bspc.2024.107439）
- [M7-p1] Xu H, Wu Y, Wu J, Xie R, Gu M, Wang R. Masked latent transformer with random masking ratio to advance the diagnosis of dental fluorosis. Journal of Visual Communication and Image Representation, 111:104496, 2025.（https://doi.org/10.1016/j.jvcir.2025.104496）
- [M9-p1] 顾茂华, 吴云, 王世杰, 江中川. 遵义市新民镇朝阳村2009与2023年地氟病情况调查分析. 中国地方病防治, 39(3):189-191, 2024.
- [M11-p1] 用户材料 M11-p1：《氟斑牙诊断图谱》第1页（分度与鉴别诊断），出版来源待核验。
- [M12] 用户材料 M12：normal_1.png（图像）。
- [M14] 用户材料 M14：mild_1.png（图像）。
- [M16] 用户材料 M16：moderate_1.png（图像）。
- [M18] 用户材料 M18：severe_1.png（图像）。

**gpt(gpt-6.1-sol)**：吸收claude的范围控制、模板约束和deepseek的知识来源审计、消融设计，形成条件性草案。重点修正四处：①SFXRay是氟骨症X线集，不能验证氟斑牙照片任务[M6-p1]；②模板只能生成候选标签，医生核验后才能作为参考标准；③EDL不确定性不能直接解释为缺少医学知识；④引用片段不等于片段支持断言。保留待定项：正式分级标准、外部报告集、EDL是否保留，均以核验和实验决定，不宣称已经解决。

*引用：*
- [M1] 用户材料M1：README.md，项目目标、技术设想与时间要求。
- [M2] 用户材料M2：README.md，模板与最小修改要求。
- [M3] 用户材料M3：outline.md，开题报告标题结构及正式docx使用要求。
- [M6-p1] Xu H, Wu Y, et al. Convolutional state space model with multi-window cross-scan to advance the automated diagnosis of skeletal fluorosis. Biomedical Signal Processing and Control, 103:107439, 2025. 用户提供第1页。（https://doi.org/10.1016/j.bspc.2024.107439）
- [M7-p1] Xu H, Wu Y, et al. Masked latent transformer with random masking ratio to advance the diagnosis of dental fluorosis. Journal of Visual Communication and Image Representation, 111:104496, 2025. 用户提供第1页。（https://doi.org/10.1016/j.jvcir.2025.104496）
- [M11-p1] 用户材料M11-p1：《氟斑牙诊断图谱》第1页，分度及鉴别诊断；出版来源未能核验。
- [M12] 用户材料M12：normal_1.png，文件标签及提供图像。
- [M14] 用户材料M14：mild_1.png，文件标签及提供图像。
- [M16] 用户材料M16：moderate_1.png，文件标签及提供图像。
- [M18] 用户材料M18：severe_1.png，文件标签及提供图像。

> 系统：综合者 `gpt(gpt-6.1-sol)` 形成了草案。

*综合说明*：吸收claude的范围控制、模板约束和deepseek的知识来源审计、消融设计，形成条件性草案。重点修正四处：①SFXRay是氟骨症X线集，不能验证氟斑牙照片任务[M6-p1]；②模板只能生成候选标签，医生核验后才能作为参考标准；③EDL不确定性不能直接解释为缺少医学知识；④引用片段不等于片段支持断言。保留待定项：正式分级标准、外部报告集、EDL是否保留，均以核验和实验决定，不宣称已经解决。

> 草案摘要：建议共同审议以下修改草案。 1.范围与题目：首选《基于视觉证据对齐与知识增强的氟斑牙分级辅助报告生成方法研究》；备选《面向氟斑牙分级的可解释辅助诊断方法研究》。删除“病理分析”；其他疾病先作鉴别知识，有独立病例标签后再扩展多标签任务，允许共…

## 第 3 轮（草案表决）

**claude(claude-opus-5-5)**：接受当前共识草案。作为学术规范与证据边界复核，我确认三点：一是分级定标必须先于任何实验完成，图谱六档与样本四级命名属标签映射问题，不能直接判定为标准冲突 [M11-p1][M12][M18]；二是 SFXRay 属氟骨症 X 线任务，不能作为氟斑牙照片任务的外部验证集 [M6-p1]；三是模板零改动、未核验来源一律标“待核验” [M2][M3]。其余模块接口、数据责任、消融与指标设计可执行。

*引用：*
- [M1] 用户材料 M1：README.md，项目目标、四模块设想与时间要求。
- [M2] 用户材料 M2：README.md，模板格式与最小修改要求。
- [M3] 用户材料 M3：outline.md，开题报告模板标题结构。
- [M6-p1] Xu H, Wu Y, et al. Convolutional state space model with multi-window cross-scan to advance the automated diagnosis of skeletal fluorosis. Biomedical Signal Processing and Control, 103:107439, 2025. 用户提供第1页。（https://doi.org/10.1016/j.bspc.2024.107439）
- [M7-p1] Xu H, Wu Y, et al. Masked latent transformer with random masking ratio to advance the diagnosis of dental fluorosis. Journal of Visual Communication and Image Representation, 111:104496, 2025. 用户提供第1页。（https://doi.org/10.1016/j.jvcir.2025.104496）
- [M11-p1] 用户材料 M11-p1：《氟斑牙诊断图谱》第1页，分度及鉴别诊断；出版来源未能核验。
- [M12] 用户材料 M12：normal_1.png，文件标签及提供图像。
- [M14] 用户材料 M14：mild_1.png，文件标签及提供图像。
- [M16] 用户材料 M16：moderate_1.png，文件标签及提供图像。
- [M18] 用户材料 M18：severe_1.png，文件标签及提供图像。

*（接受当前草案）*

**gpt(gpt-6.1-sol)**：接受草案的研究范围、四模块接口及评价方案。定稿时收紧一处证据表述：本阶段未能直接核验图谱页面，六档说法仅见讨论记录，应改为“图谱分档待原页复核”，不作为已确认事实。模板生成内容须经医生核验；引用覆盖率与引用支持率须分别计算。上述修订不改变草案路线，能够避免标签依据和可信指标被过度解释。

*引用：*
- [M1] 用户材料M1：README.md，项目目标、四模块设想与时间要求。
- [M2] 用户材料M2：README.md，写作规范与模板最小修改要求。
- [M3] 用户材料M3：outline.md，模板标题结构及正式docx使用要求。
- [M6-p1] Xu H, Wu Y, et al. Convolutional state space model with multi-window cross-scan to advance the automated diagnosis of skeletal fluorosis. Biomedical Signal Processing and Control, 103:107439, 2025. 用户提供第1页。（https://doi.org/10.1016/j.bspc.2024.107439）
- [M7-p1] Xu H, Wu Y, et al. Masked latent transformer with random masking ratio to advance the diagnosis of dental fluorosis. Journal of Visual Communication and Image Representation, 111:104496, 2025. 用户提供第1页。（https://doi.org/10.1016/j.jvcir.2025.104496）
- [M12] 用户材料M12：normal_1.png，文件命名。
- [M14] 用户材料M14：mild_1.png，文件命名。
- [M16] 用户材料M16：moderate_1.png，文件命名。
- [M18] 用户材料M18：severe_1.png，文件命名。

*（接受当前草案）*

**deepseek(deepseek-chat)**：接受草案，但提出两处需在定稿文本中固化、否则会被审稿人追问的可审计性要求。其一，草案第6条"引用支持率"与"引用覆盖率"必须分开定义并可复核：覆盖率=知识性断言中附片段ID的比例，支持率=抽检片段确实支持该断言的比例，后者需医生或双人抽检并报告抽检规模；否则RAG增益无法证伪。其二，草案第2条已正确将图谱六档降为"待原页复核"，但定稿正文应把该句写在2.3关键科学问题或3.5可行性中，而不是仅留在讨论记录里，避免引用未核验来源[M11-p1]。第4条"模板仅作草稿"与第8条"报告标签不足则退回可解释分级"构成有效退出条件，建议在3.5写成可判定的止损阈值（如字段级kappa低于某值即退回），但阈值需在试标后确定，不预先编造。其余接口、外测排除SFXRay[M6-p1]、模板零改动[M2][M3]与时间节点[M1]均同意。

*引用：*
- [M1] 用户材料 M1：README.md，项目目标、四模块设想与时间要求。
- [M2] 用户材料 M2：README.md，模板格式与最小修改要求。
- [M3] 用户材料 M3：outline.md，开题报告标题结构及正式docx使用要求。
- [M6-p1] Xu H, Wu Y, et al. Convolutional state space model with multi-window cross-scan to advance the automated diagnosis of skeletal fluorosis. Biomedical Signal Processing and Control, 103:107439, 2025. 用户提供第1页。（https://doi.org/10.1016/j.bspc.2024.107439）
- [M7-p1] Xu H, Wu Y, et al. Masked latent transformer with random masking ratio to advance the diagnosis of dental fluorosis. Journal of Visual Communication and Image Representation, 111:104496, 2025. 用户提供第1页。（https://doi.org/10.1016/j.jvcir.2025.104496）
- [M11-p1] 用户材料 M11-p1：《氟斑牙诊断图谱》第1页，分度及鉴别诊断；出版来源与具体分档未能核验。
- [M12] 用户材料 M12：normal_1.png，文件命名。
- [M14] 用户材料 M14：mild_1.png，文件命名。
- [M16] 用户材料 M16：moderate_1.png，文件命名。
- [M18] 用户材料 M18：severe_1.png，文件命名。

*（接受当前草案）*

> 系统：第 3 轮达成共识。

---

**讨论结束**：达成共识（3 轮）

**最终结论**：

建议共同审议以下修改草案。  
1.范围与题目：首选《基于视觉证据对齐与知识增强的氟斑牙分级辅助报告生成方法研究》；备选《面向氟斑牙分级的可解释辅助诊断方法研究》。删除“病理分析”；其他疾病先作鉴别知识，有独立病例标签后再扩展多标签任务，允许共病。  
2.先定标：图谱列正常、可疑、极轻、轻度、中度、重度六档[M11-p1]，样本文件采用正常及轻中重命名[M12][M14][M16][M18]。这首先是标签映射问题，不能直接认定标准冲突。补正式标准、图谱出处、患者/牙齿级判定规则；保留原始标签，不强行补齐缺失档位。  
3.四模块接口：一以共享CNN/Transformer完成分割、编码、分级，输出区域特征、概率及候选不确定度；三复用特征，训练时对齐医生征象文本，推理输出部位、征象、否定、不可判断和证据ID；二依据证据表检索，返回片段、来源、版本、审核记录；四以证据表和片段生成JSON及短叙述，校验后转医生审核。采用“一→三→二→四”，避免重复编码、检索；知识库不写成模型微调步骤，Agent暂列可选。  
4.数据与责任：研究者盘点患者数、图像数、类别、来源及重复；医生确定标准、双人标注与仲裁；数据方落实许可、伦理、脱敏和未成年人适用的同意程序；导师审核范围。报告标签含质量、可见区域、定位征象、分级依据、共病状态及不可判断项。模板只作草稿，未经医生逐项核验不得称真值；独立测试集避免模板预填偏倚。按患者划分，以试标、学习曲线和置信区间确定规模，不虚设样本数。  
5.外部验证：DFID仅提供数据与代码线索，报告标签、许可及患者独立性仍须核验[M7-p1]。SFXRay属于氟骨症X线任务[M6-p1]，排除作为本任务直接外测。优先获取独立机构同模态病例，由当地医生补标并明确称“外部补标集”；失败则如实报告仅有内部验证。  
6.可信实验：将视觉断言与知识解释分别溯源。检索不能恢复缺失图像证据，EDL也不预设能识别所有知识不足。比较分级套模板、直接VLM、证据约束，并做±RAG×±不确定性门控消融；EDL另与常规概率校准比较。分级测macro-F1、QWK、逐类召回；报告测字段F1、遗漏和无依据陈述率、结构有效率、医生盲评可读性及修改时间；检索测Recall@k与引用支持率；校准测ECE、Brier和风险—覆盖率。区域遮挡与定位核验解释，不以热图或流畅表述代替可信证据。  
7.模板落地：原docx格式、标题、段落及缺少3.3的编号均保留[M2][M3]。封面及一据实填来源；二的1.1写筛查背景，1.2写分级、对齐、生成及可信研究；2.1—2.3写内容、目标、证据保真问题；3.1/3.2/3.4/3.5分别填方法、路线实验、关键技术、可行性风险；4将创新写成待验证假设；5填计划与预期成果。三区分已有基础、缺少条件及解决途径；四至六由对应审核方填写[M3]。  
8.补证与计划：正式标准、近两年牙科VLM/报告生成文献、外部报告集、算力及临床合作均待落实。检索“dental fluorosis grading standard”“dental image structured report dataset”“vision-language report factuality”；先核验开题年份，再限定近两年。按要求11月24日前初稿、12月中旬答辩[M1]；后续年度依次完成标注、基线消融、外测、论文，不承诺发表。报告标签不足则退回可解释分级，生成无增益则保留模板方案。
