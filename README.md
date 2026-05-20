# 生信分析流程输出文件说明文档

本文档面向初次接触这些生信工具的用户，详细解释本次活动中人类全基因组测序（WGS）数据分析流程所产生的目录和文件。该流程用于检测多种类型的基因组变异，包括单核苷酸变异（SNV）、插入缺失（Indel）、短串联重复序列（STR）、结构变异（SV）和拷贝数变异（CNV）。示例中的样本名为 `$sample`。


## 目录结构概览

```
.
├── advntr/                  # STR分析工具（Advntr）输出
├── bamStat.txt              # BAM文件统计摘要
├── cnvpytor/                # 拷贝数变异（CNV）分析工具输出
├── expansionhunter/         # STR扩张检测工具输出
├── gangstr/                 # STR基因分型工具（GangSTR）输出
├── hipstr/                  # STR基因分型工具（HIPSTR）输出
├── logs/                    # 流程运行日志
├── manta/                   # 结构变异（SV）检测工具输出（详细结构见后）
├── $sample.align.bam           # 比对后的BAM文件（核心）
├── $sample.align.bam.bai       # BAM文件的索引
├── $sample.genotyper.vcf.gz    # 标准变异检测（SNV/Indel）结果
├── $sample.genotyper.vcf.gz.tbi # VCF索引
├── $sample.pipeline.done       # 流程完成标记文件
├── $sample.qcdir/              # 原始数据质控报告目录
├── $sample.recal.table         # BQSR（碱基质量校正）参数表
├── $sample.variantCaller.g.vcf.gz    # gVCF格式的变异检测中间结果
├── $sample.variantCaller.g.vcf.gz.tbi
└── vcfStat.txt              # VCF文件统计摘要
```

---

## 一、核心比对与变异检测文件

### 1. `$sample.align.bam` 和 `$sample.align.bam.bai`
- **工具**：通常由BWA-MEM比对工具生成。
- **作用**：这是整个分析流程的“骨架”。BAM 文件包含了测序 reads 比对到参考基因组GRCh38（`./GRCh38_no_alt_analysis_set.fa`）后的位置、比对质量、碱基信息等。后续所有变异检测都基于此文件。
- **索引**（`.bai`）：用于快速随机访问 BAM 文件中的特定区域，是很多工具运行的前提。
- **注意**：文件很大且为二进制格式，不建议直接打开。可使用 `samtools view` 或 IGV 等工具查看。

### 2. `$sample.genotyper.vcf.gz` 和 `.tbi`
- **工具**：GATK HaplotypeCaller。
- **作用**：标准 VCF（Variant Call Format）文件，包含检测到的单核苷酸变异（SNV）和小的插入缺失（Indel）。每一行代表一个变异位点，包含位置、等位基因、基因型质量、深度等信息。
- **索引**（`.tbi`）：用于 tabix 快速检索。

### 3. `$sample.variantCaller.g.vcf.gz` 和 `.tbi`
- **工具**：GATK HaplotypeCaller 在 `-ERC GVCF` 模式下生成。
- **作用**：gVCF（genomic VCF）是一种特殊的 VCF，不仅记录变异位点，还记录所有一致性位点（即与参考基因组相同的位点）的深度和基因型信息。这便于后续多样本联合分析（joint genotyping）。
- **注意**：文件也很大。

### 4. `$sample.recal.table`
- **工具**：GATK BaseRecalibrator。
- **作用**：碱基质量校正（BQSR）的参数表。它记录了测序中系统误差（如碱基质量与测序 cycle 的关系），后续 ApplyBQSR 会使用此表修正 BAM 文件中的碱基质量值，提高变异检测准确性。

---

## 二、短串联重复序列（STR）分析工具

STR 是基因组中 1-6 bp 短序列的串联重复，如 `CAGCAGCAG`。异常扩张与多种神经疾病（如亨廷顿舞蹈症）相关。以下四个工具均用于检测 STR，各有侧重，可互相验证。

### 1. `advntr/`
- **工具**：[AdVNTR](https://github.com/mehulsanghavi/advntr)
- **文件**：
  - `$sample_advntr.txt`：每个 STR 位点的基因型结果（重复数、置信区间等），以两行为一个单位，第一行是TR ID，见`vntr_full_info.tsv`，第二行是样本的两个单倍体分别携带的TR拷贝数。
  - `$sample_advntr_workdir/`：中间文件目录（通常无需手动查看）。
- **作用**：基于局部组装的方法，准确估计 STR 等位基因长度，尤其适合长重复序列。

### 2. `expansionhunter/`
- **工具**：[ExpansionHunter](https://github.com/Illumina/ExpansionHunter)
- **文件**：
  - `$sample_eh.json`：JSON 格式的详细结果，包含每个位点的重复数、基因型、支持 reads 数等。
  - `$sample_eh_realigned.bam`：针对 STR 区域重新比对的 BAM 文件（可用于可视化验证）。
  - `$sample_eh.vcf`：VCF 格式的输出，可直接用常见工具查看。
- **作用**：专门检测已知致病性 STR 扩张，灵敏度高。

### 3. `gangstr/`
- **工具**：[GangSTR](https://github.com/gymreklab/GangSTR)
- **文件**：
  - `$sample_gangstr.insdata.tab`：每个位点的插入序列信息表格。
  - `$sample_gangstr.samplestats.tab`：样本级别的统计（如总 reads 数、覆盖深度等）。
  - `$sample_gangstr.sorted.vcf.gz` 和 `.tbi`：压缩并排序的 VCF 结果。
  - `$sample_gangstr.vcf`：未压缩的 VCF（较大）。
- **作用**：对全基因组 STR 进行基因分型，支持更长重复单元和混合重复模式。

### 4. `hipstr/`
- **工具**：[HIPSTR](https://github.com/tfwillems/HipSTR)
- **文件**：
  - `$sample_hipstr.vcf.gz`：压缩的 VCF 结果。
- **作用**：高精度 STR 基因分型，能推断重复序列的完整序列，提供 strand-bias 等信息。

---

## 三、拷贝数变异（CNV）与结构变异（SV）工具

### 1. `cnvpytor/`
- **工具**：[CNVpytor](https://github.com/abyzovlab/CNVpytor)
- **文件**：
  - `$sample.pytor`：二进制数据文件，包含 read depth 等信息，可被 CNVpytor 重新加载。
  - `$sample_calls.tsv`：检测到的 CNV 列表（TSV 格式），包含位置、拷贝数、显著性等。
- **作用**：基于 read depth 方法检测全基因组拷贝数变异（缺失、重复）。
- **结果解读**
`$sample_calls.tsv`各列的具体含义解释：

1. **`CNV_type`**：CNV 的类型。
   * `deletion`（缺失）或 `duplication`（重复/扩增）。
2. **`coordinates`**：CNV 在参考基因组上的位置坐标。
   * 格式为 `染色体:起点-终点`（如 `chr1:1-10000`）。
3. **`CNV_size`**：CNV 的长度大小（以 bp 为单位）。
   * 终点减去起点的值加上 1（或者根据 bin 大小计算得出的绝对长度）。
4. **`normalized_RD`**：归一化后的相对测序深度（Read Depth）。
   * 正常二倍体区域的值通常在 `1.0` 左右。
   * `< 1` 表示缺失（如 `0.5` 左右为杂合缺失，`0.0` 为纯合缺失）。
   * `> 1` 表示重复（如 `1.5`、`2.0` 等）。
5. **`e-val1`**：P-value 1。
   * 使用 t-test 统计检验该区域的平均测序深度与全基因组平均水平差异的显著性。数值越小表示变异越可靠。
6. **`e-val2`**：P-value 2。
   * 基于区域内 RD 值位于正态分布尾部的概率计算得出的 P 值。
7. **`e-val3`**：P-value 3。
   * 计算方法同 `e-val1`，但**去除了第一个和最后一个 bin**（因为边缘 bin 的深度通常波动较大，去除后能更准确地反映主体区域的显著性）。
8. **`e-val4`**：P-value 4。
   * 计算方法同 `e-val2`，同样**去除了第一个和最后一个 bin**。
9. **`q0`**：比对质量为 0（Mapping Quality = 0）的 Reads 所占的比例。
   * 这个指标常用来过滤假阳性。如果 `q0` 值很高（如接近 1），说明该区域的 Reads 很多是多重比对（重复序列区域），CNV 的可信度低。*（注：第一行显示为 `-1.0000`，通常表示因为深度为 0 或其他原因无法计算该比例）。*
10. **`pN`**：该区域内 `N` 碱基（即参考基因组中未测出或 gaps 的区域）所占的比例。
    * 如果 `pN` 值很大（如你的第一行 `pN = 1.0000`），说明这个区域全是 gaps，属于极度不可靠的假阳性。
11. **`dG`**：距离最近的参考基因组 Gap 的距离（以 bp 为单位）。
    * CNV 断点如果紧挨着 Gap（`dG = 0`），很有可能是由于基因组组装质量问题导致的假变异，需谨慎对待。

**💡 数据质控建议：**
在后续分析时，建议重点过滤掉以下数据以降低假阳性：
* `q0` 过高（例如 > 0.5）的区域（高重复区域）。
* `pN` > 0 的区域（包含未知序列）。
* `e-val1` 较大的结果（不够显著）。

### 2. `manta/` —— 结构变异检测工具（详细说明）

[Manta](https://github.com/Illumina/manta) 是一个专门检测结构变异（SV）的工具，包括缺失、重复、倒位、易位等。它利用 paired-end reads 和 split-reads 信息，通过图论算法识别断点。Manta 的输出目录结构如下：

```
manta/
├── results/                     # 主要结果目录
│   ├── evidence/                # 支持SV的证据文件（如split reads、discordant pairs）
│   ├── stats/                   # 统计信息
│   │   ├── alignmentStatsSummary.txt      # 比对统计摘要（总reads数、比对率等）
│   │   ├── svCandidateGenerationStats.tsv # SV候选生成过程的统计（表格）
│   │   ├── svCandidateGenerationStats.xml # 同上，XML格式
│   │   └── svLocusGraphStats.tsv          # SV位点图统计（节点、边数等）
│   └── variants/                # 变异VCF文件（最常用）
│       ├── candidateSmallIndels.vcf.gz      # 候选小Indel（<50bp）的VCF
│       ├── candidateSmallIndels.vcf.gz.tbi
│       ├── candidateSV.vcf.gz               # 候选结构变异（包括所有类型）
│       ├── candidateSV.vcf.gz.tbi
│       ├── diploidSV.vcf.gz                 # **最终的二倍体SV基因型结果**
│       └── diploidSV.vcf.gz.tbi
├── runWorkflow.py               # Manta工作流执行脚本
├── runWorkflow.py.config.pickle # 运行配置的序列化文件
├── workflow.error.log.txt       # 错误日志（空表示无错误）
├── workflow.exitcode.txt        # 退出码（0表示成功）
├── workflow.warning.log.txt     # 警告日志（空表示无警告）
└── workspace/                   # 工作目录（中间文件，一般无需手动查看）
    ├── alignmentStats.xml       # 比对统计（XML）
    ├── chromDepth.txt           # 每条染色体的平均深度
    ├── edgeRuntimeLog.txt       # 各步骤运行时日志
    ├── pyflow.data/             # 工作流内部状态（logs/ 和 state/）
    ├── svHyGen/                 # SV假设生成中间结果
    │   ├── candidateSV.0000.vcf
    │   ├── diploidSV.0000.vcf
    │   ├── edgeRuntimeLog.0000.txt
    │   └── ...
    └── svLocusGraph.bin         # SV位点图的二进制数据
```

#### 如何使用 Manta 的结果？
- **最终结果**：`results/variants/diploidSV.vcf.gz` 是最重要的输出文件，包含经过基因型估计的结构变异（纯合/杂合）。可用 `bcftools view` 或 `zless` 查看。
- **候选文件**：`candidateSV.vcf.gz` 包含所有检测到的潜在断点（未过滤），可用于自定义过滤。
- **统计信息**：`stats/` 目录下的文件可帮助评估运行质量（如候选SV的数量、比对异常比例）。
- **警告/错误**：检查 `workflow.error.log.txt` 和 `workflow.exitcode.txt` 确认运行是否成功。

---

## 四、质量控制（QC）与统计文件

### 1. `$sample.qcdir/` —— 原始测序数据质控
- **工具**：通常由 FastQC 或流程内嵌脚本生成。
- **文件解释**：
  - `Basic_Statistics_of_Sequencing_Quality.txt`：总 reads 数、读长、GC 含量等。
  - `Base_quality_value_distribution_by_read_position_1.txt` 和 `_2.txt`：双端测序中，每个碱基位置的平均质量值。
  - `Base_distributions_by_read_position_1.txt`：每个位置 A/T/C/G 的比例。
  - `Distribution_of_Q20_Q30_bases_by_read_position_1.txt`：每个位置达到 Q20（准确率 99%）或 Q30（99.9%）的碱基比例。
  - `Statistics_of_Filtered_Reads.txt`：被过滤掉的 reads 数量及原因。
- **作用**：评估原始下机数据的质量，判断是否需要过滤或重新测序。

### 2. 根目录下的简单统计文件
- `bamStat.txt`：BAM 文件的摘要统计（如总 reads 数、比对率、平均深度）。
- `vcfStat.txt`：VCF 文件的摘要（如变异总数、转换颠换比、缺失率等）。
- `$sample.pipeline.done`：空文件，仅用于标记整个流程已成功运行完成。


---

## 五、如何使用这些结果？

### 快速评估整体质量
1. 查看 `bamStat.txt` 和 `vcfStat.txt`，确认比对水平、变异数量等是否在预期范围。
2. 检查 `$sample.qcdir/` 中的质控表，确认原始数据质量（如 Q30 比例 > 80%）。

### 查看 SNV/Indel
- 使用 `less -S $sample.genotyper.vcf.gz`（需先解压或使用 `zless`）或导入 IGV、Ensembl VEP 等工具。
- 统计信息见 `vcfStat.txt`。

### 查看 STR 结果
- 不同工具给出的结果可能略有差异，建议综合判断。

### 查看 CNV 和 SV
- CNV：`cnvpytor/$sample_calls.tsv` 。
- SV：**推荐使用** `manta/results/variants/diploidSV.vcf.gz`。若需更全面的候选集，可查看 `candidateSV.vcf.gz`。


---

## 常见问题（FAQ）
**Q：为什么有多个 STR 工具的结果？**  
A：不同算法各有优劣，同时运行多个工具可以提高检出率并减少假阳性。

**Q：Manta 的 `diploidSV.vcf.gz` 和 `candidateSV.vcf.gz` 有何区别？**  
`candidateSV.vcf.gz` 包含所有检测到的潜在断点（可能包含假阳性），而 `diploidSV.vcf.gz` 经过基因型估计和初步过滤，更适合作为最终结果。一般使用 `diploidSV.vcf.gz` 即可

**Q：家系内的变异应该如何解读？**  
A：小变异可以使用GATK开展joint calling后基于孟德尔不一致性查看新发突变，STR/SV/CNV只能手动排查  

---


# fluPrfoiler-web
