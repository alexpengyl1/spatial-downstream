# 代码和文献图对照

[English version](figure_gallery.md) · 回到 [README](../README.zh-CN.md)

这份文档把本 skill 的每一类分析和已发表文章里的图对应起来。每一节回答四个问题：

1. 这类图是哪个脚本、哪几行代码画出来的；
2. 脚本的输出长什么样（用仓库自带的模拟数据实际跑出来的图）；
3. 这张图回答什么生物学问题、怎么读；
4. 高分文章里同类的图是什么样、作者用它得出了什么结论、他们的做法和本脚本差在哪里。

## 怎么用这份文档

- **选分析**：先想清楚自己要回答的问题，在下面的总表里找到对应的图，再去运行那一行的脚本。
- **读结果**：跑完脚本后，把自己的图和文献图并排看，「这张图回答什么问题」一段告诉你该看哪里。
- **写文章**：每张文献图都注明了作者用的方法和它与本脚本的差别，写 Methods 和图注时可以参照。

## 关于图片来源

- **示例输出**来自 `tests/make_test_data.py` 生成的模拟数据（5 类细胞：肿瘤在中心，外面一圈成纤维细胞，最外围巨噬细胞，T 细胞和内皮细胞随机散布；每张切片只有几百到两千个点）。它们只用来说明图的样式，不代表真实数据的复杂程度。COMMOT、CNV 和空间趋势三步没有示例图，原因写在各节里。
- **文献图**全部截取自以 CC BY 4.0 许可发表的文章，每张图下面给出了完整出处、图号和修改说明，汇总见 [`gallery/SOURCES.tsv`](gallery/SOURCES.tsv)。这些图的版权归原作者所有，按 CC BY 4.0 使用，**不在本仓库的 MIT 许可范围内**；转载时请保留出处。
- 「图里画了什么」「作者的结论」是对原文的转述，引用前请以原文为准。
- 有些很合适的文章（比如心肌梗死空间图谱 Kuppe et al., *Nature* 2022；CAF 空间亚型 Liu et al., *Cancer Cell* 2025；cell2location、RCTD、CellCharter 的方法学文章）不是 CC BY 许可，不能把图放进仓库，所以没有收录。

## 总表

| 编号 | 分析 | 脚本 | 主要输出图 | 文献例子 |
|---|---|---|---|---|
| [B](#b_cluster) | 质控、聚类，聚类在切片上的分布 | `preprocess_rna.py`<br>`preprocess_protein.py` | `umap_leiden.png`, `spatial_leiden.png` | Chen et al., *Cell* 2022<br>Fawkner-Corbett et al., *Cell* 2021<br>Hunter et al., *Nature Communications* 2021 |
| [C1](#c_deconv) | 去卷积：每类细胞在切片上的分布 | `export_for_rctd.py`<br>`run_rctd.Rmd`<br>`import_rctd.py`<br>`run_cell2location.py` | `rctd_props.png` | Madissoon et al., *Nature Genetics* 2023<br>Arutyunyan et al., *Nature* 2023<br>Marečková et al., *Nature Genetics* 2024 |
| [C2](#c_celltype) | 单细胞级平台的细胞类型注释图 | `label_transfer.py`<br>`marker_annotation.py` | `spatial_cell_type.png`, `marker_scores.png` | Zhang et al., *Nature* 2023<br>Chen et al., *Cell* 2023<br>Vannan et al., *Nature Genetics* 2025 |
| [D1](#d_domain) | 空间域 | `domain_cellcharter.py`<br>`domain_banksy.Rmd` | `spatial_domain.png` | Singhal et al., *Nature Genetics* 2024<br>Cranley et al., *Nature* 2026<br>Kastriti et al., *Nature Genetics* 2026 |
| [D2](#d_niche) | 细胞 niche / 细胞邻域（CN、RCN） | `niche_composition.py` | `niche_composition_heatmap.png`, `spatial_niche.png`, `niche_by_sample.png` | Hickey et al., *Nature* 2023<br>Karimi et al., *Nature* 2023<br>Vannan et al., *Nature Genetics* 2025 |
| [E1](#e_misty) | 细胞类型共定位（MISTy） | `misty_colocalization.py` | `misty_juxta_mean.png` | Liu et al., *Nature Communications* 2026<br>Franzén et al., *Nature Genetics* 2024<br>Kanemaru et al., *Nature* 2023 |
| [E2](#e_nhood) | 邻域富集和共现 | `nhood_enrichment.py` | `nhood_enrichment_mean.png`, `co_occurrence_S1.png` | Karimi et al., *Nature* 2023<br>Sankowski et al., *Nature Medicine* 2024<br>Palla et al., *Nature Methods* 2022 |
| [E3](#e_diffnhood) | 两组之间的邻域差异 | `diff_nhood.py` | `diff_nhood.png` | Sorin et al., *Nature* 2023<br>Jiang et al., *Immunity* 2022<br>Aung et al., *Nature Genetics* 2025 |
| [F1](#f_liana) | 空间约束的配体–受体共表达（LIANA+） | `lr_spatial_liana.py` | `lr_local_top.png` | Dimitrov et al., *Nature Cell Biology* 2024<br>Gu et al., *Nature* 2024<br>Quintana et al., *Nature Communications* 2022 |
| [F2](#f_ligrec) | 目标细胞邻域内的配体–受体点图 | `ligrec_neighborhood.py` | `ligrec_Macrophage.png` | Cranley et al., *Nature* 2026<br>Marečková et al., *Nature Genetics* 2024<br>Gu et al., *Nature* 2024 |
| [F3](#f_commot) | 信号流向（COMMOT） | `commot_flow.py` | `commot_<通路>.png` | Cang et al., *Nature Methods* 2023<br>Erickson et al., *Nature Genetics* 2026<br>Kats et al., *Nature Communications* 2024 |
| [G1](#g_cnv) | 空间 CNV：区分肿瘤和正常区域、看克隆分布 | `cnv_infercnvpy.py` | `cnv_heatmap.png`, `spatial_cnv.png` | Erickson et al., *Nature* 2022<br>Hu et al., *Nature Genetics* 2024<br>Russell et al., *Nature* 2024 |
| [G2](#g_svg) | 空间可变基因（Moran's I） | `svg_moran.py` | `svg_top.png` | Ninh et al., *Nature* 2024<br>Erickson et al., *Nature Genetics* 2026<br>Palla et al., *Nature Methods* 2022 |
| [G3](#g_hotspot) | 热点分析（Getis-Ord Gi*）和热点之间的距离 | `hotspot_getis.py` | `hotspot.png`, `hotspot_distance.png` | Withnell & Secrier, *Genome Biology* 2024<br>Miyoshi et al., *Nature Genetics* 2024<br>Saarenpää et al., *Nature Biotechnology* 2024 |
| [G4](#g_nmf) | NMF 表达程序 | `nmf_programs.py` | `spatial_nmf.png`, `nmf_by_niche.png` | Franzén et al., *Nature Genetics* 2024<br>Das et al., *Nature* 2025<br>Townes & Engelhardt, *Nature Methods* 2023 |
| [G5](#g_subtype) | 按微环境给一类细胞分空间亚型 | `nmf_subtype.py` | `subtype_nhood.png`, `spatial_subtype.png` | Fu et al., *Genome Biology* 2024<br>McGregor et al., *Nature* 2026<br>Klughammer et al., *Nature Medicine* 2024 |
| [G6](#g_tendency) | 空间趋势：随离边界的距离如何变化 | `spatial_tendency_soapy.py` | `tendency_gene_clusters.png` | Wu et al., *Cell Research* 2023<br>Franzén et al., *Nature Genetics* 2024<br>McGregor et al., *Nature* 2026 |

<a id="b_cluster"></a>

## B · 质控、聚类，聚类在切片上的分布

**脚本**：[`scripts/B_preprocess/preprocess_rna.py`](../scripts/B_preprocess/preprocess_rna.py)、[`scripts/B_preprocess/preprocess_protein.py`](../scripts/B_preprocess/preprocess_protein.py)

**流程**：P1–P6 用 `preprocess_rna.py`，P7 用 `preprocess_protein.py`

**关键代码**

```python
sc.pp.normalize_total(adata, target_sum=1e4); sc.pp.log1p(adata)
sc.pp.pca(adata, n_comps=30, mask_var="highly_variable")
sc.external.pp.harmony_integrate(adata, "sample")            # 多样本时 / when there are several samples
sc.pp.neighbors(adata, use_rep="X_pca_harmony"); sc.tl.umap(adata)
sc.tl.leiden(adata, resolution=cfg["leiden_resolution"], flavor="igraph", n_iterations=2)
sc.pl.umap(adata, color=["leiden", "sample"])
sq.pl.spatial_scatter(adata, color="leiden", library_key="sample", spatial_key="spatial_um", shape=None)
```

**输出**（都在 `results/` 下）

- `qc_violin.png`：每个样本的 counts、基因数、线粒体比例
- `umap_leiden.png`：UMAP，按聚类和按样本上色
- `spatial_leiden.png`：聚类画回切片，每个样本一张
- `markers_leiden.csv`：每个聚类的 marker 基因

### 示例输出（模拟数据）

![UMAP：左按 Leiden 聚类上色，右按样本上色](gallery/example/b_cluster_P1_umap_leiden.png)

*`umap_leiden.png`（P1_lowres_scrna）：UMAP：左按 Leiden 聚类上色，右按样本上色*

![同样的聚类画回两张切片](gallery/example/b_cluster_P1_spatial_leiden.png)

*`spatial_leiden.png`（P1_lowres_scrna）：同样的聚类画回两张切片*

### 这张图回答什么问题

这是所有空转文章的第一张结果图：不用任何先验，只按表达把 spot 或细胞分成几类，再看这些类在组织上落在哪里。读图时把 UMAP 和切片对着看。UMAP 上分得开、切片上又连成片的聚类，通常对应一个解剖结构或组织区域；UMAP 上按样本上色的那张如果各样本混在一起，说明 Harmony 去批次起了作用。它的意义是先确认数据能复现已知的组织结构，后面的注释、niche、通讯分析都建立在这一步上。聚类编号本身没有生物学含义，要靠 `markers_leiden.csv` 里的 marker 基因和 H&E 来命名。

### 已发表文章里的对应图

#### B-1 · Chen et al., *Cell* 2022，Fig. 3A

![Chen et al., Cell 2022 Fig. 3A](gallery/published/b_cluster_1_Chen2022_Fig3A.jpg)

- **平台和组织**：Stereo-seq（bin 50）；小鼠全胚胎矢状切片，E9.5-E16.5
- **图里画了什么**：E9.5 到 E16.5 每个时期各取一张矢状胚胎切片，每个 bin-50 spot 按其无监督 cluster 着色，cluster 以对应的组织或器官命名（图例在上方）。下方一排是取样示意图，以及 13 张同样着色的 E16.5 连续切片。此图中没有 UMAP。
- **作者的结论**：无监督得到的 cluster 在每个时期都重现了主要组织和器官的位置，轮廓与解剖边界吻合得很好，因此这套数据可作为器官发生的空间图谱。
- **作者用的方法**：无监督的空间约束聚类（SCC）：对 bin-50 spot，在空间 k 近邻图与表达 k 近邻图的并集上做 Leiden 聚类（Scanpy）；再根据标记基因（rank_genes_groups）和解剖图谱注释各 cluster。
- **和本 skill 脚本的差别**：作者在 Leiden 之前，把空间邻接图加到表达图上（空间约束），并且聚类的是分 bin 的 Stereo-seq spot。本 skill 的脚本只用表达做 Leiden，并在空间图旁配 UMAP。
- **出处**：Chen et al. Spatiotemporal transcriptomic atlas of mouse organogenesis using DNA nanoball-patterned arrays. *Cell* **185**, 1777–1792.e21 (2022). [doi:10.1016/j.cell.2022.04.003](https://doi.org/10.1016/j.cell.2022.04.003)，Fig. 3A，CC BY 4.0。截取并缩小，内容未改动。

#### B-2 · Fawkner-Corbett et al., *Cell* 2021，Fig. 2A

![Fawkner-Corbett et al., Cell 2021 Fig. 2A](gallery/published/b_cluster_2_FawknerCorbett2021_Fig2A.jpg)

- **平台和组织**：Visium；人胎儿（12 和 19 PCW）末端回肠和结肠，以及成人结肠
- **图里画了什么**：共四行，每行一张玻片（12 PCW 末端回肠、12 PCW 结肠、19 PCW 结肠、成人结肠）。最左：Visium spot 的 UMAP，按 cluster 着色并编号；其次：同样的 cluster 画在组织上；再往右是框选区域的 H&E，以及某一种参考细胞类型的逐 spot 预测得分。
- **作者的结论**：每张玻片分出 5-13 个 spot cluster，它们在组织中占据各自分明的位置，多数呈同心层状，说明肠壁深度是 spot 间转录组差异的主要来源。
- **作者用的方法**：在 R 中用 Seurat，逐张玻片处理：SCTransform 标准化、PCA、Louvain 聚类（resolution 0.5）、UMAP；最右列的细胞类型预测得分来自 Seurat 的 FindTransferAnchors/TransferData。
- **和本 skill 脚本的差别**：思路相同，工具栈不同：每张玻片用 Seurat SCTransform + Louvain，而不是 Scanpy Leiden 加 Squidpy 作图。
- **出处**：Fawkner-Corbett et al. Spatiotemporal analysis of human intestinal development at single-cell resolution. *Cell* **184**, 810–826.e23 (2021). [doi:10.1016/j.cell.2020.12.016](https://doi.org/10.1016/j.cell.2020.12.016)，Fig. 2A，CC BY 4.0。截取并缩小，内容未改动。

#### B-3 · Hunter et al., *Nature Communications* 2021，Fig. 1b-e

![Hunter et al., Nature Communications 2021 Fig. 1b-e](gallery/published/b_cluster_3_Hunter2021_Fig1bcde.png)

- **平台和组织**：Visium；携带 BRAF-V600E 黑色素瘤的成年斑马鱼横切片（三条鱼）
- **图里画了什么**：b-c 图展示三条鱼以及放置在芯片上的 H&E 切片。d 图把每张切片的每个 Visium spot 按整合数据中的 cluster 着色；e 图是所有 spot 的 UMAP，沿用同样的 13 种 cluster 颜色，并附有推断组织身份的图例。
- **作者的结论**：把 cluster 投影回组织后，结果与组织学吻合（肿瘤、肌肉、肝、脑、皮肤及其他器官），并且在肿瘤与肌肉的交界处出现一个单独的 cluster，论文随后把它刻画为转录组上独特的界面。
- **作者用的方法**：Seurat v3.1.4：SCTransform 标准化，对三张切片做 SCTransform 整合（3,000 个特征），PCA 和 UMAP 用默认参数，FindClusters 的 resolution 为 0.8；之后结合组织学和标记基因对 cluster 做精修并命名。
- **和本 skill 脚本的差别**：思路相同，但用的是 Seurat（SCTransform 整合 + FindClusters）而不是 Scanpy Leiden，之后还手工合并并命名了 cluster。
- **出处**：Hunter et al. Spatially resolved transcriptomics reveals the architecture of the tumor-microenvironment interface. *Nature Communications* **12**, 6278 (2021). [doi:10.1038/s41467-021-26614-z](https://doi.org/10.1038/s41467-021-26614-z)，Fig. 1b-e，CC BY 4.0。截取并缩小，内容未改动。

<a id="c_deconv"></a>

## C1 · 去卷积：每类细胞在切片上的分布

**脚本**：[`scripts/C_annotate/export_for_rctd.py`](../scripts/C_annotate/export_for_rctd.py)、[`scripts/C_annotate/run_rctd.Rmd`](../scripts/C_annotate/run_rctd.Rmd)、[`scripts/C_annotate/import_rctd.py`](../scripts/C_annotate/import_rctd.py)、[`scripts/C_annotate/run_cell2location.py`](../scripts/C_annotate/run_cell2location.py)

**流程**：P1、P3（RCTD）；cell2location 是 P1 的替代方案

**关键代码**

```r
# R（run_rctd.Rmd）
rctd <- spacexr::create.RCTD(pucks[[sample_dir]], reference, max_cores = cfg$threads,
                             UMI_min = umi_min, UMI_min_sigma = umi_min_sigma)
rctd <- spacexr::run.RCTD(rctd, doublet_mode = cfg$rctd_mode)          # Visium: "full"；HD 16 µm: "doublet"
write.csv(as.matrix(spacexr::normalize_weights(results$weights)), "weights.csv")
```

```python
# Python（import_rctd.py）
adata.obsm["cell_props"] = weights.loc[adata.obs_names]                # spot x 细胞类型 / spot x cell type
sq.pl.spatial_scatter(plot_data, color=prop_columns, library_key="sample", spatial_key="spatial_um", shape=None, cmap="magma", ncols=len(prop_columns))
```

**输出**（都在 `results/` 下）

- `obsm['cell_props']`：每个 spot 里各类细胞的比例，后面的 niche、MISTy、热点都用它
- `rctd_props.png`：每类细胞一张小图，颜色是比例
- `reports/run_rctd.html`：RCTD 的运行报告
- 换用 cell2location 时得到 `c2l_abundance.png`（颜色是绝对丰度）

### 示例输出（模拟数据）

![RCTD 估计的 5 类细胞的比例（每行一个样本，每列一类细胞）](gallery/example/c_deconv_P1_rctd_props.png)

*`rctd_props.png`（P1_lowres_scrna）：RCTD 估计的 5 类细胞的比例（每行一个样本，每列一类细胞）*

### 这张图回答什么问题

Visium 的一个 spot 里有好几个细胞，不能给它贴单一的细胞类型标签。去卷积用单细胞参考把每个 spot 拆成各类细胞的比例，再把每一类单独画在切片上。读图时一类细胞看一张小图：颜色深的地方就是这类细胞集中的区域，拿它和 H&E 上的结构对照。文章里这张图一般有两个用途：先用已知位置的细胞（比如气道上皮、平滑肌）验证去卷积是否可信，再用它定位新发现或关心的细胞亚群。RCTD 给的是比例（每个 spot 加起来等于 1），cell2location 给的是绝对丰度，两者的颜色条含义不同。

### 已发表文章里的对应图

#### C1-1 · Madissoon et al., *Nature Genetics* 2023，Fig. 1c

![Madissoon et al., Nature Genetics 2023 Fig. 1c](gallery/published/c_deconv_1_Madissoon2023_Fig1c.png)

- **平台和组织**：Visium；人肺，小气道（支气管）切片
- **图里画了什么**：左侧是一张小气道的 H&E 图，勾画出上皮、实质和软骨；其后是同一切片的五张图，每个 Visium spot 按一种细胞类型的 cell2location 丰度（“density score”）着色，依次为纤毛细胞、基底细胞、AT1、AT2 和软骨细胞。每张图有各自的色条。
- **作者的结论**：已知的细胞类型落在预期位置：纤毛细胞和基底细胞沿气道内衬，AT1/AT2 细胞在实质，软骨细胞在软骨。作者以此验证映射结果，然后再去定位新的细胞类型。
- **作者用的方法**：cell2location v0.1，参考表达特征（signature）来自本研究的 scRNA-seq/snRNA-seq 图谱（负二项回归），在 11 张新鲜冰冻 Visium 切片上估计每个 spot 的细胞类型绝对丰度。
- **和本 skill 脚本的差别**：思路相同（cell2location 给出每种细胞类型的丰度，逐 spot 作图）。本 skill 的脚本默认走 RCTD 分支，给出的是比例，而不是绝对丰度。
- **出处**：Madissoon et al. A spatially resolved atlas of the human lung characterizes a gland-associated immune niche. *Nature Genetics* **55**, 66–77 (2023). [doi:10.1038/s41588-022-01243-4](https://doi.org/10.1038/s41588-022-01243-4)，Fig. 1c，CC BY 4.0。截取并缩小，内容未改动。

#### C1-2 · Arutyunyan et al., *Nature* 2023，Fig. 1d

![Arutyunyan et al., Nature 2023 Fig. 1d](gallery/published/c_deconv_2_Arutyunyan2023_Fig1d.jpg)

- **平台和组织**：Visium；人孕早期母胎界面（胎盘、蜕膜、子宫肌层；供体 P13，约 8-9 PCW）
- **图里画了什么**：针对一张 Visium 切片，给出 H&E 图，以及各个滋养层状态（VCT-CCC、EVT-1、EVT-2、eEVT、iEVT、GC）各自的 spot 图。每张图按每个 spot 中该状态的估计细胞数着色，色条各自独立。图按组织学微环境（ME2-ME5）分组，并各带一个放大插图。
- **作者的结论**：侵袭性滋养层的各状态占据不同的微环境：细胞柱细胞滋养层与早期 EVT 在滋养层壳中共定位，血管内 EVT 位于动脉，间质 EVT 位于蜕膜深处，巨细胞位于最深的区域。作者结合这些位置和经典标记基因来注释滋养层亚群。
- **作者用的方法**：cell2location v0.06-alpha，以供体匹配的 snRNA-seq 为参考；先从参考数据和 Visium 数据中去掉以环境 RNA 为主的基因。
- **和本 skill 脚本的差别**：思路相同（cell2location，每种细胞状态一张丰度图）。额外的只有对参考数据做环境 RNA 基因过滤，以及放大插图。
- **出处**：Arutyunyan et al. Spatial multiomics map of trophoblast development in early pregnancy. *Nature* **616**, 143–151 (2023). [doi:10.1038/s41586-023-05869-0](https://doi.org/10.1038/s41586-023-05869-0)，Fig. 1d，CC BY 4.0。截取并缩小，内容未改动。

#### C1-3 · Marečková et al., *Nature Genetics* 2024，Fig. 2f

![Marečková et al., Nature Genetics 2024 Fig. 2f](gallery/published/c_deconv_3_Mareckova2024_Fig2f.jpg)

- **平台和组织**：Visium；人子宫内膜，分泌早期和分泌中期活检
- **图里画了什么**：2 x 4 的 Visium 图阵：行为两个样本（分泌早期、分泌中期），列为四种上皮群体（preLuminal、Luminal、preGlandular、Glandular）。spot 颜色为 cell2location 估计的细胞密度，每张图带色条；右侧是对应的 H&E 图，并标出相关区域。
- **作者的结论**：新描述的 preLuminal 和 preGlandular 状态，在分泌早期样本中定位于管腔和功能层腺体，在分泌中期样本中基本消失，同样的结构改由 luminal 和 glandular 状态占据。
- **作者用的方法**：cell2location，以 scRNA-seq 细胞状态表达特征（signature）为参考（只用基因数超过 2,000 的细胞），除 cells_per_spot = 20 外使用默认参数，每张 Visium 切片单独运行。
- **和本 skill 脚本的差别**：思路相同（cell2location 丰度，每个切片中每种细胞类型一张图）。
- **出处**：Marečková et al. An integrated single-cell reference atlas of the human endometrium. *Nature Genetics* **56**, 1925–1937 (2024). [doi:10.1038/s41588-024-01873-w](https://doi.org/10.1038/s41588-024-01873-w)，Fig. 2f，CC BY 4.0。截取并缩小，内容未改动。

<a id="c_celltype"></a>

## C2 · 单细胞级平台的细胞类型注释图

**脚本**：[`scripts/C_annotate/label_transfer.py`](../scripts/C_annotate/label_transfer.py)、[`scripts/C_annotate/marker_annotation.py`](../scripts/C_annotate/marker_annotation.py)

**流程**：P5 用 `label_transfer.py`（有参考）；P2、P4、P6、P7 用 `marker_annotation.py`（无参考）

**关键代码**

```python
# label_transfer.py：共有基因 → 合并 → PCA → Harmony → KNN 投票 / shared genes → concat → PCA → Harmony → KNN vote
sc.external.pp.harmony_integrate(combined, "dataset")
knn = KNeighborsClassifier(n_neighbors=30, weights="distance").fit(embedding[is_ref], ref.obs["cell_type"])
adata.obs["cell_type"] = knn.predict(embedding[~is_ref])
adata.obs["cell_type_score"] = knn.predict_proba(embedding[~is_ref]).max(axis=1)

# marker_annotation.py：marker 打分，再按聚类取平均分最高的类型 / marker scores, then the best-scoring type per cluster
sc.tl.score_genes(adata, genes, score_name=f"score_{cell_type}")
sc.pl.dotplot(adata, markers, groupby="leiden")
sq.pl.spatial_scatter(adata, color="cell_type", library_key="sample", spatial_key="spatial_um", shape=None)
```

**输出**（都在 `results/` 下）

- `obs['cell_type']`、`obs['cell_type_score']`（标签转移的置信度）
- `spatial_cell_type.png`：每个细胞按类型上色
- `marker_scores.png`：各聚类的 marker 点图（无参考时）

### 示例输出（模拟数据）

![Xenium 模拟数据：标签转移后每个细胞的类型](gallery/example/c_celltype_P5_spatial_cell_type.png)

*`spatial_cell_type.png`（P5_imaging_scrna）：Xenium 模拟数据：标签转移后每个细胞的类型*

![无参考路线：各 Leiden 聚类的 marker 点图](gallery/example/c_celltype_P6_marker_scores.png)

*`marker_scores.png`（P6_imaging_noref）：无参考路线：各 Leiden 聚类的 marker 点图*

### 这张图回答什么问题

Xenium、CosMx、MERFISH、Visium HD 这类平台每个点就是一个细胞，可以直接给细胞贴类型标签。这张图把每个细胞按类型上色画在原位，是后面所有邻域分析的起点。读图时先看熟悉的结构对不对（上皮是否成层、血管周围是否有内皮和周细胞），再看关心的细胞落在哪里。靶向 panel 基因少，注释容易出错，所以有参考时要同时看 `cell_type_score`，无参考时要用点图确认每个聚类确实高表达对应的 marker。

### 已发表文章里的对应图

#### C2-1 · Zhang et al., *Nature* 2023，Fig. 1c

![Zhang et al., Nature 2023 Fig. 1c](gallery/published/c_celltype_1_Zhang2023_Fig1c.jpg)

- **平台和组织**：MERFISH（约 1,100 个基因的 panel）；成年小鼠全脑，冠状切片和矢状切片
- **图里画了什么**：左：整合后 MERFISH 与 scRNA-seq 细胞的 UMAP，按细胞 subclass 着色。右：九张冠状切片和三张矢状切片的 MERFISH 图，每个细胞是一个点，按转移得到的 subclass 着色，黑线标出主要脑区边界（作者依据 Allen CCFv3 坐标绘制）。此图没有颜色图例。
- **作者的结论**：从 scRNA-seq 高置信度转移的标签，在成像数据中恢复出了全部 338 个 subclass；配准到 Allen 通用坐标框架后，每个有标签的细胞都能放进统一的三维脑空间，用于逐脑区定量。
- **作者用的方法**：基于 CCA 将 MERFISH 与 scRNA-seq 细胞共嵌入（ALLCools Python 包的 SeuratIntegration 类），用锚点做 k 近邻标签转移，转移 subclass 和 cluster 标签，置信度阈值分别为 0.8（subclass）和 0.5（cluster）。
- **和本 skill 脚本的差别**：思路相同（与 scRNA-seq 参考整合，再做 KNN 标签转移），但用的是 CCA 锚点加置信度过滤，而不是 Harmony + KNN。
- **出处**：Zhang et al. Molecularly defined and spatially resolved cell atlas of the whole mouse brain. *Nature* **624**, 343–354 (2023). [doi:10.1038/s41586-023-06808-9](https://doi.org/10.1038/s41586-023-06808-9)，Fig. 1c，CC BY 4.0。截取并缩小，内容未改动。

#### C2-2 · Chen et al., *Cell* 2023，Fig. 2D

![Chen et al., Cell 2023 Fig. 2D](gallery/published/c_celltype_2_Chen2023_Fig2D.jpg)

- **平台和组织**：Stereo-seq，配合基于图像的单细胞分割（cellbin）；猕猴大脑皮层，沿前后轴的冠状切片（猴 #1）
- **图里画了什么**：上：一只猴子的全部冠状 Stereo-seq 切片，沿前后轴堆叠。下：五张示例切片，每个分割出的细胞是一个点，按 23 种细胞 subclass 之一着色（分层的兴奋性、抑制性和胶质类别），图例在右侧，并带比例尺。
- **作者的结论**：相邻切片之间、不同动物之间的细胞类型图是一致的，许多 subclass 在皮层上表现出明显的分层偏好，由此得到单细胞分辨率的皮层细胞类型三维图谱。
- **作者用的方法**：Spatial-ID：用本研究的 snRNA-seq 分类体系训练深度神经网络，给每个分割出的 Stereo-seq 细胞初始的细胞类型概率，再用空间邻域图加以修正（迁移学习加空间嵌入）。
- **和本 skill 脚本的差别**：作者用 Spatial-ID（神经网络加空间图）转移标签，而不是本 skill 的脚本所用的 Harmony + KNN 标签转移；图的类型相同。
- **出处**：Chen et al. Single-cell spatial transcriptome reveals cell-type organization in the macaque cortex. *Cell* **186**, 3726–3743.e24 (2023). [doi:10.1016/j.cell.2023.06.009](https://doi.org/10.1016/j.cell.2023.06.009)，Fig. 2D，CC BY 4.0。截取并缩小，内容未改动。

#### C2-3 · Vannan et al., *Nature Genetics* 2025，Fig. 2h

![Vannan et al., Nature Genetics 2025 Fig. 2h](gallery/published/c_celltype_3_Vannan2025_Fig2h.png)

- **平台和组织**：Xenium（343 个基因的 panel，基于细胞核的分割）；人肺组织芯片的一个组织芯（core），特发性肺纤维化
- **图里画了什么**：一个肺组织芯（TMA core），按空间坐标（sp_1、sp_2）作图，每个间充质谱系的细胞核画成一个点，按注释的细胞类型着色（八种成纤维细胞、平滑肌/周细胞和间皮类型；图例在右侧）。其他谱系在此图中没有画出，并用括号标出了一条气道。
- **作者的结论**：各成纤维细胞亚型所处位置不同：肺泡成纤维细胞散布各处，肌成纤维细胞环绕气道和导管，活化的纤维化成纤维细胞形成斑片状病灶，胸膜下成纤维细胞在胸膜表面紧邻间皮。
- **作者用的方法**：Scanpy（RAPIDS）：对分割出的细胞核做 log1p 标准化、PCA 和 Leiden 聚类，按谱系拆分后再次聚类；cluster 由人工根据标记基因（Seurat v5 FindMarkers），并结合空间背景、形态和组织学来标注。
- **和本 skill 脚本的差别**：作者根据标记基因加空间背景，人工注释 Leiden cluster（接近本 skill 的脚本中的标记基因打分分支），而不是从 scRNA-seq 参考做标签转移，并且一次只展示一个谱系。
- **出处**：Vannan et al. Spatial transcriptomics identifies molecular niche dysregulation associated with distal lung remodeling in pulmonary fibrosis. *Nature Genetics* **57**, 647–658 (2025). [doi:10.1038/s41588-025-02080-x](https://doi.org/10.1038/s41588-025-02080-x)，Fig. 2h，CC BY 4.0。截取并缩小，内容未改动。

<a id="d_domain"></a>

## D1 · 空间域

**脚本**：[`scripts/D_domain_niche/domain_cellcharter.py`](../scripts/D_domain_niche/domain_cellcharter.py)、[`scripts/D_domain_niche/domain_banksy.Rmd`](../scripts/D_domain_niche/domain_banksy.Rmd)

**流程**：P1–P7 都运行 `domain_cellcharter.py`；`domain_banksy.Rmd` 是 R 版替代

**关键代码**

```python
sq.gr.spatial_neighbors(adata, library_key="sample", spatial_key="spatial_um", coord_type="generic", delaunay=True)
cc.gr.remove_long_links(adata)
cc.gr.aggregate_neighbors(adata, n_layers=3, use_rep="X_pca_harmony", out_key="X_cellcharter")   # 自身 + 1~3 层邻居 / self + 1–3 neighbour layers
sc.pp.neighbors(adata, use_rep="X_cellcharter", key_added="domain_nn")
sc.tl.leiden(adata, neighbors_key="domain_nn", key_added="domain", resolution=0.5)
sq.pl.spatial_scatter(adata, color="domain", library_key="sample", spatial_key="spatial_um", shape=None)
```

**输出**（都在 `results/` 下）

- `obs['domain']`
- `spatial_domain.png`：每个 spot / 细胞按空间域上色
- `04_domain.h5ad`

### 示例输出（模拟数据）

![Visium 模拟数据的空间域：比表达聚类更连片](gallery/example/d_domain_P1_spatial_domain.png)

*`spatial_domain.png`（P1_lowres_scrna）：Visium 模拟数据的空间域：比表达聚类更连片*

![Xenium 模拟数据的空间域](gallery/example/d_domain_P5_spatial_domain.png)

*`spatial_domain.png`（P5_imaging_scrna）：Xenium 模拟数据的空间域*

### 这张图回答什么问题

普通聚类只看一个点自己的表达，结果在切片上常常是不同颜色混在一起的。空间域把邻居的表达也算进来，得到的是连成片的组织区域，比如皮层的各层、肾上腺的各带、肿瘤核心和间质。读图时看两点：区域是否连续，边界是否和 H&E 上的解剖边界重合。它的意义是把切片分成可以命名的组织分区，之后可以问每个分区里有哪些细胞、哪些基因。注意参数决定你得到的是什么：BANKSY 的 λ 小（0.2）偏向细胞类型，λ 大（0.8）才是组织域；CellCharter 聚合的邻居层数越多，域越大越平滑。

### 已发表文章里的对应图

#### D1-1 · Singhal et al., *Nature Genetics* 2024，Fig. 5a,b

![Singhal et al., Nature Genetics 2024 Fig. 5a,b](gallery/published/d_domain_1_Singhal2024_Fig5ab.png)

- **平台和组织**：10x Visium；人背外侧前额叶皮层（DLPFC，图中为样本 151673；共对 12 张切片做了基准测试）
- **图里画了什么**：a 图：同一张 Visium 皮层切片画了九次，spot 按空间域着色，依次是人工分层注释（L1-L6、白质），以及非空间聚类和包括 BANKSY 在内的七种空间方法返回的空间域，每个括号内标出其 ARI。b 图：各方法在 12 张 DLPFC 切片上 ARI 的箱线图，并附与 BANKSY 的配对显著性检验。
- **作者的结论**：邻居增强的聚类能恢复连续的皮层分层，而非空间聚类给出的是椒盐状标签；BANKSY 比 Giotto、BayesSpace、SpaGCN 和 SpiceMix 更准确，与最好的两种深度学习方法（STAGATE、GraphST）在统计上没有差别。
- **作者用的方法**：BANKSY（自身表达加上邻居的平均表达和方位角 Gabor 滤波，然后做图聚类）；对 Visium DLPFC 数据，Methods 说明除 k_geom = 18（二阶六边形邻居）、lambda 取 {0, 0.2}，以及调整聚类 resolution 使 cluster 数等于已注释的层数之外，其余用默认设置。比较对象有 Giotto HMRF、BayesSpace、SpiceMix、SpaGCN、STAGATE 和 GraphST；准确度用相对于人工分层注释的 adjusted Rand index（ARI）评分。
- **和本 skill 脚本的差别**：BANKSY 算法相同，但在 Visium spot 上运行，lambda = 0.2、k_geom = 18，并把 Leiden resolution 调到已知的层数。本 skill 的脚本用 lambda = 0.8（或 CellCharter 的高斯混合模型），并只画一张空间域图。
- **出处**：Singhal et al. BANKSY unifies cell typing and tissue domain segmentation for scalable spatial omics data analysis. *Nature Genetics* **56**, 431–441 (2024). [doi:10.1038/s41588-024-01664-3](https://doi.org/10.1038/s41588-024-01664-3)，Fig. 5a,b，CC BY 4.0。截取并缩小，内容未改动。

#### D1-2 · Cranley et al., *Nature* 2026，Fig. 2a

![Cranley et al., Nature 2026 Fig. 2a](gallery/published/d_domain_2_Cranley2026_Fig2a.jpg)

- **平台和组织**：Visium HD（经 bin2cell 分割的细胞）；人胎儿心脏（图中为受孕后 6 周和 9 周）
- **图里画了什么**：上：流程示意图（分割后的细胞 → 邻域聚合 → 聚类 → 再聚类 → 19 个细胞 niche）。下：对 9 周和 6 周心脏的五个区域，给出三列对齐的图：H&E；同一视野中细胞按 CellCharter niche 着色（连续的区块，标为 sinus horn、SAN head、SAN tail、ductus arteriosus、valve、compact、trabeculated、distal VCS）；以及同一视野按单个细胞类型着色，细胞类型图例在右侧。
- **作者的结论**：CellCharter 解析出 19 个空间上连贯、且与组织学一致的心脏 niche，包括窦房结的子区域、与其他大血管不同的动脉导管 niche、瓣膜 niche，以及分层的心室壁（致密层、小梁层、传导系统），这种分层在不同发育时期保持一致。
- **作者用的方法**：在 scVI 隐空间中，对经 bin2cell 分割的 Visium HD 细胞运行 CellCharter：在 Delaunay 图上聚合 0-3 层空间邻域，按 cluster 稳定性选 k = 8 聚类，然后对每个 cluster 再聚类一次（k = 8），得到 19 个 niche；niche 根据 odds ratio 的细胞类型富集和对应的 H&E 命名。
- **和本 skill 脚本的差别**：CellCharter 方法相同（邻域聚合加混合模型聚类），但在 scVI 嵌入上以层级方式应用（先聚类，再对每个 cluster 重新聚类），并按稳定性选择参数。
- **出处**：Cranley et al. Dynamics of human cardiogenesis and its disruption in trisomy 21. *Nature* **658**, 1260–1271 (2026). [doi:10.1038/s41586-026-11125-y](https://doi.org/10.1038/s41586-026-11125-y)，Fig. 2a，CC BY 4.0。截取并缩小，内容未改动。

#### D1-3 · Kastriti et al., *Nature Genetics* 2026，Fig. 3c,d

![Kastriti et al., Nature Genetics 2026 Fig. 3c,d](gallery/published/d_domain_3_Kastriti2026_Fig3cd.jpg)

- **平台和组织**：Stereo-seq；人成年肾上腺（三位供体）
- **图里画了什么**：c 图上排：三张肾上腺切片（整张切片加一个框出的皮质插图），每个细胞按其无监督分区着色，分区为被膜、球状带、束状带、网状带、髓质和其他，形成连续的同心带，插图中的水平线标出分区边界。下排：同样的切片按参考注释的皮质细胞状态着色，看起来相互混杂。d 图：从网状带到球状带依次各 bin 中细胞状态比例的堆叠柱状图。
- **作者的结论**：分区只由空间数据定义后，作者把类固醇生成的子 cluster 放回了组织上：VCAN、CCN3 和 CYP11B2 高表达的状态主导球状带顶部，HSD3B2 高表达的细胞占据被膜下区域，DLK1 高表达的细胞在较年轻的供体中比在较年长的供体中向基底方向延伸得更远。
- **作者用的方法**：用 BANKSY v0.99.13 做“组织模式识别”，经 SeuratWrappers 的 RunBanksy（lambda = 0.2，k_geom = 20），输入为 SCTransform 标准化后的 bin-40 数据，PCA（20 个 PC），FindNeighbors/FindClusters（resolution 0.2-0.3）；bin 水平的分区标签通过空间 k 近邻（k = 4）转移到分割后的细胞。细胞状态另由 scRNA-seq 参考单独注释。
- **和本 skill 脚本的差别**：BANKSY 方法相同，但在 40-bin 方块上用 lambda = 0.2，再把得到的分区标签复制到分割后的细胞上，而不是用 lambda = 0.8 直接对细胞聚类。
- **出处**：Kastriti et al. Human and mouse adrenal glands are characterized by species-specific steroidogenic states and tissue turnover. *Nature Genetics* **58**, 2270–2283 (2026). [doi:10.1038/s41588-026-02737-1](https://doi.org/10.1038/s41588-026-02737-1)，Fig. 3c,d，CC BY 4.0。截取并缩小，内容未改动。

<a id="d_niche"></a>

## D2 · 细胞 niche / 细胞邻域（CN、RCN）

**脚本**：[`scripts/D_domain_niche/niche_composition.py`](../scripts/D_domain_niche/niche_composition.py)

**流程**：P1–P7

**关键代码**

```python
# 单细胞级：半径内各类细胞的比例；spot 级：直接用去卷积比例 / cell level: composition within a radius; spot level: deconvolved proportions
sq.gr.spatial_neighbors(adata, library_key="sample", spatial_key="spatial_um", coord_type="generic", radius=cfg["radius_um"], set_diag=True)
composition = adata.obsp["spatial_connectivities"] @ pd.get_dummies(adata.obs["cell_type"])
adata.obs["niche"] = KMeans(n_clusters=cfg["n_niches"]).fit_predict(composition)      # 所有样本一起聚 / all samples together
sns.clustermap(niche_means, standard_scale=1, cmap="Reds")
pd.crosstab(adata.obs["sample"], adata.obs["niche"], normalize="index").plot(kind="bar", stacked=True)
sq.pl.spatial_scatter(adata, color="niche", library_key="sample", spatial_key="spatial_um", shape=None)
```

**输出**（都在 `results/` 下）

- `niche_composition_heatmap.png`：niche × 细胞类型的平均组成，用来给 niche 命名
- `spatial_niche.png`：niche 画回切片
- `niche_by_sample.png` / `.csv`：每个样本里各 niche 的占比
- `niche_composition_by_sample.csv`：以样本为单位的 niche 细胞组成
- `05_niche.h5ad`（含 `obsm['nhood_composition']`）

### 示例输出（模拟数据）

![每个 niche 的平均细胞组成（按列标准化）](gallery/example/d_niche_P5_niche_composition_heatmap.png)

*`niche_composition_heatmap.png`（P5_imaging_scrna）：每个 niche 的平均细胞组成（按列标准化）*

![niche 的空间分布，4 个样本](gallery/example/d_niche_P5_spatial_niche.png)

*`spatial_niche.png`（P5_imaging_scrna）：niche 的空间分布，4 个样本*

![各样本中 niche 的占比（S1、S2 对照，S3、S4 处理）](gallery/example/d_niche_P5_niche_by_sample.png)

*`niche_by_sample.png`（P5_imaging_scrna）：各样本中 niche 的占比（S1、S2 对照，S3、S4 处理）*

### 这张图回答什么问题

niche 回答的问题是：哪些细胞总是住在一起，组成固定的小环境。做法是统计每个细胞周围（或每个 spot 内）各类细胞的比例，再把这些比例向量聚类。三张图配合着读：热图的每一行是一个 niche，看哪几类细胞富集，据此命名（比如「肿瘤核心」「血管 niche」「免疫聚集区」）；切片图看这些 niche 在组织上的位置是否合理；堆叠柱状图比较不同样本或分组里各 niche 占多少。文章里最常见的结论形式是「某个 niche 在疾病组扩大或缩小」。因为所有样本一起聚类，niche 编号在样本之间可以直接比较；做统计时以样本为单位。

### 已发表文章里的对应图

#### D2-1 · Hickey et al., *Nature* 2023，Fig. 2a,b

![Hickey et al., Nature 2023 Fig. 2a,b](gallery/published/d_niche_1_Hickey2023_Fig2ab.png)

- **平台和组织**：CODEX；人小肠和结肠（八个部位，八位供体）
- **图里画了什么**：a 图：热图，行为 20 个多细胞邻域（分为上皮、免疫、基质三组，各带其在图中的颜色），列为 25 种细胞类型；颜色为该细胞类型在邻域中相对于其总体频率的 log2 富集倍数（蓝色为相对缺乏，红色为富集）。b 图：一张组织切片，细胞按邻域着色，显示出分层的组织结构。相邻面板的一部分在裁剪时被抹掉了。
- **作者的结论**：这些邻域对应肠壁中可识别的多细胞结构：上皮区、滤泡和其他免疫中心、血管、有神经支配的基质和平滑肌。例如，浆细胞富集的邻域中还含有 CD4 T 细胞和抗原呈递细胞，CD8 T 细胞则分属两个不同的邻域。
- **作者用的方法**：细胞邻域分析：取每个细胞周围 10 个最近邻构成窗口，统计窗口内的细胞类型计数，对计数向量聚类（先过度聚类为 30 个 cluster，再根据细胞类型富集合并为 20 个有命名的邻域）。Methods 没有写明这一步所用的聚类算法；类似的“community”步骤则明确使用 k-means。
- **和本 skill 脚本的差别**：用固定的 10 近邻窗口而不是半径；先过度聚类再手工合并；绘制的是相对全组织频率的富集，而不是聚类后的组成矩阵。
- **出处**：Hickey et al. Organization of the human intestine at single-cell resolution. *Nature* **619**, 572–584 (2023). [doi:10.1038/s41586-023-05915-x](https://doi.org/10.1038/s41586-023-05915-x)，Fig. 2a,b，CC BY 4.0。截取并缩小；相邻 f 图的边缘已涂白。

#### D2-2 · Karimi et al., *Nature* 2023，Fig. 3a-c

![Karimi et al., Nature 2023 Fig. 3a-c](gallery/published/d_niche_2_Karimi2023_Fig3abc.png)

- **平台和组织**：成像质谱流式（IMC）；人胶质母细胞瘤和脑转移瘤核心
- **图里画了什么**：a 图：流程示意图，末端是一张组织图像，重绘为按细胞邻域着色的 Voronoi 图。b 图：聚类热图，显示 20 个细胞群体（列）在 9 个 CN（行，各有命名，如 tumour boundary、vascular niche、macrophage enriched）中的 CN 富集得分。c 图：环形图，显示胶质母细胞瘤和脑转移瘤核心中各 CN 的平均占比。相邻的 d 图在裁剪时被抹掉了。
- **作者的结论**：这九个邻域重现了已知的组织特征（肿瘤边界、肿瘤区、免疫热点、富含星形胶质细胞的区域、血管 niche、富含巨噬细胞的 niche）。胶质母细胞瘤以富含星形胶质细胞的邻域为主，转移瘤以肿瘤区邻域为主，这与胶质瘤的浸润性生长一致。
- **作者用的方法**：邻域窗口定义为每个细胞的 N = 10 个最近细胞；每个窗口是一个细胞类型频率向量；用 scikit-learn 的 MiniBatchKMeans 把窗口聚成 9 个细胞邻域（CN）；每个细胞归入其窗口所属的 CN。每张图像的 CN 频率按疾病类型取平均。
- **和本 skill 脚本的差别**：本质上思路相同（邻居细胞类型计数，然后 k-means）；区别是用 10 个最近邻而不是半径，用 MiniBatchKMeans，并且按疾病组画环形图，而不是按样本画堆叠柱状图。
- **出处**：Karimi et al. Single-cell spatial immune landscapes of primary and metastatic brain tumours. *Nature* **614**, 555–563 (2023). [doi:10.1038/s41586-022-05680-3](https://doi.org/10.1038/s41586-022-05680-3)，Fig. 3a-c，CC BY 4.0。截取并缩小；相邻的 d 图已涂白。

#### D2-3 · Vannan et al., *Nature Genetics* 2025，Fig. 3a-d

![Vannan et al., Nature Genetics 2025 Fig. 3a-d](gallery/published/d_niche_3_Vannan2025_Fig3abcd.jpg)

- **平台和组织**：Xenium（343 个基因的定制 panel）；人肺，未受累和肺纤维化
- **图里画了什么**：a 图：一个未受累和一个受累更重的肺组织芯（TMA core），各画两次，左边一对按转录本 niche 着色，右边一对按细胞 niche 着色。b 图：点矩阵，显示每种已注释细胞类型（列，按谱系分组）被分配到各 niche（行）的比例。c 图：未受累、轻度受累和重度受累样本中 niche 比例的堆叠柱状图。d 图：点矩阵，显示病理医生每种注释（正常肺泡、成纤维细胞灶、肉芽肿、TLS 等）的 niche 组成。
- **作者的结论**：未受累的肺主要由健康的肺泡 niche 构成，在纤维化中这些 niche 缩小，免疫、纤维化和过渡性上皮 niche 出现或扩大；富含淋巴细胞的 niche 在重塑最明显的样本中最常见，提示其在疾病后期发挥作用。
- **作者用的方法**：两种 niche 定义，各 12 个 niche。细胞 niche（C1-C12）：Seurat v5，根据空间邻近性和细胞类型注释构建局部邻域，再做 k-means 聚类。转录本 niche（T1-T12）：用 GraphSAGE 图神经网络嵌入单个转录本，再用高斯混合模型聚类，细胞按共识归属。
- **和本 skill 脚本的差别**：细胞 niche 的一半是同样的做法（邻居细胞类型组成再做 k-means，经由 Seurat v5）；作者另外加入了不依赖分割的转录本水平 niche 定义，并用点矩阵而不是 clustermap 展示组成。
- **出处**：Vannan et al. Spatial transcriptomics identifies molecular niche dysregulation associated with distal lung remodeling in pulmonary fibrosis. *Nature Genetics* **57**, 647–658 (2025). [doi:10.1038/s41588-025-02080-x](https://doi.org/10.1038/s41588-025-02080-x)，Fig. 3a-d，CC BY 4.0。截取并缩小，内容未改动。

<a id="e_misty"></a>

## E1 · 细胞类型共定位（MISTy）

**脚本**：[`scripts/E_neighborhood/misty_colocalization.py`](../scripts/E_neighborhood/misty_colocalization.py)

**流程**：P1、P2、P7

**关键代码**

```python
for sample in adata.obs["sample"].unique():                                   # 逐样本建模 / one model per sample
    comps = li.ut.obsm_to_adata(adata[adata.obs["sample"] == sample], key)     # key = cell_props
    misty = genericMistyData(intra=comps, extra=comps, cutoff=0.05, bandwidth=200, n_neighs=6)
    misty(model=RandomForestModel, n_jobs=cfg["threads"], seed=cfg["seed"])
juxta_mean = juxta.pivot_table(index="target", columns="predictor", values="importances", aggfunc="mean")
sns.heatmap(juxta_mean, cmap="Blues", linewidths=0.5)
```

**输出**（都在 `results/` 下）

- `misty_juxta_mean.png` / `.csv`：目标细胞 × 预测细胞的重要性，各样本取平均
- `misty_interactions_by_sample.csv`：每个样本的结果，用于组间比较
- `misty_target_metrics_by_sample.csv`：每类细胞能被周围解释多少（R²）

### 示例输出（模拟数据）

![紧邻视图的重要性热图，两个样本的平均](gallery/example/e_misty_P1_misty_juxta_mean.png)

*`misty_juxta_mean.png`（P1_lowres_scrna）：紧邻视图的重要性热图，两个样本的平均*

### 这张图回答什么问题

spot 数据里一个点本来就是混合的，不能数「谁挨着谁」，所以用模型来问：相邻 spot 里 A 细胞的多少，能不能预测这个 spot 里 B 细胞的多少。热图的行是被预测的细胞（target），列是用来预测的细胞（predictor），颜色越深表示这类邻居对预测越重要，也就是两者在空间上越相关。注意它是有方向的，而且「相关」既可能是共定位也可能是互相排斥，要回到比例图上确认方向。文章里用它找出成对出现的细胞，作为下一步配受体分析的候选；逐样本的结果还能比较不同分组之间共定位是否改变。

### 已发表文章里的对应图

#### E1-1 · Liu et al., *Nature Communications* 2026，Fig. 6c

![Liu et al., Nature Communications 2026 Fig. 6c](gallery/published/e_misty_1_Liu2026_Fig6c.png)

- **平台和组织**：Stereo-seq（分 bin 的 spot；同样的分析在 10x Visium 上的结果见论文 Supplementary Fig. 13）；人高级别浆液性卵巢癌（附件肿瘤和转移灶）
- **图里画了什么**：MISTy importance 的热图，将恶性上皮 meta-program 得分（行，mEpi-MP1 到 MP7）与肿瘤微环境的细胞类型和亚群（列：B 细胞、CAF、内皮细胞、成纤维细胞、SELENOP+ 和 SPP1+ 巨噬细胞、浆细胞、周细胞、三种 CD8 T 细胞亚群）联系起来。颜色从蓝色（约 -1）经白色到红色（约 2）；虚线框标出缺氧程序 MP6 与两种巨噬细胞亚群的对应。
- **作者的结论**：SPP1+ 巨噬细胞，而不是 SELENOP+ 巨噬细胞，靠近带有缺氧相关 MP6 程序的恶性细胞。作者以此作为空间证据，支持缺氧的肿瘤细胞在转移过程中驱动巨噬细胞由 SELENOP+ 向 SPP1+ 转变。
- **作者用的方法**：先用 cell2location 做细胞类型映射，再用 MISTy（mistyR）对细胞类型丰度关系做空间邻域建模（见正文 Methods；参数在 Supplementary Methods 中，我没有打开）。
- **和本 skill 脚本的差别**：MISTy 思路相同，但用 R 包 mistyR，输入为 Stereo-seq bin 的 cell2location 丰度和特征基因集得分，并且只显示肿瘤程序的行，而不是对样本取平均的完整 predictor x target 矩阵。
- **出处**：Liu et al. Hypoxia-driven remodeling of SELENOP+ macrophages shapes T cell dynamics and promotes ovarian cancer metastasis. *Nature Communications* **17**, 1097 (2026). [doi:10.1038/s41467-025-67859-2](https://doi.org/10.1038/s41467-025-67859-2)，Fig. 6c，CC BY 4.0。截取并缩小，内容未改动。

#### E1-2 · Franzén et al., *Nature Genetics* 2024，Fig. 4e

![Franzén et al., Nature Genetics 2024 Fig. 4e](gallery/published/e_misty_2_Franzen2024_Fig4e.png)

- **平台和组织**：Visium；小鼠肺，博来霉素纤维化模型（对照、第 7 天、第 21 天）
- **图里画了什么**：三张聚类的细胞类型 x 细胞类型热图（对照、博来霉素第 7 天、第 21 天），显示 cell2location 密度之间的 Pearson 相关（绿色为负，紫色为正，约 -0.6 到 0.6），树状图被切成区室 A-H，并放大了区室 G。下方的桑基图追踪各细胞类型在不同条件下如何在区室之间转移，突出显示 Krt8+ ADI 细胞和肌成纤维细胞。
- **作者的结论**：博来霉素损伤后，细胞类型的共定位区室被重新组织；到第 21 天出现一个独特的区室，包含肺泡上皮、巨噬细胞和 Krt8+ ADI 过渡细胞，作者将其解释为再生的肺泡组织，紧邻重塑的纤维化组织。
- **作者用的方法**：每个 Visium spot 的 cell2location 细胞类型密度；在每组的所有 spot 上计算细胞类型之间的成对 Pearson 相关；用树高截断值 1.5 做层次聚类来定义共定位区室；用桑基图展示区室归属。
- **和本 skill 脚本的差别**：用的是按条件在所有 spot 上汇总的去卷积丰度的普通 Pearson 相关（对称的共定位矩阵），而不是 MISTy 的有方向、多视图的 predictor importance。
- **出处**：Franzén et al. Mapping spatially resolved transcriptomes in human and mouse pulmonary fibrosis. *Nature Genetics* **56**, 1725–1736 (2024). [doi:10.1038/s41588-024-01819-2](https://doi.org/10.1038/s41588-024-01819-2)，Fig. 4e，CC BY 4.0。截取并缩小，内容未改动。

#### E1-3 · Kanemaru et al., *Nature* 2023，Fig. 2c,d

![Kanemaru et al., Nature 2023 Fig. 2c,d](gallery/published/e_misty_3_Kanemaru2023_Fig2cd.png)

- **平台和组织**：Visium；成人心脏，窦房结区域
- **图里画了什么**：c 图在一张窦房结 Visium 切片上显示两个 NMF 因子（中央结和外周结）的 spot 载荷。d 图是点图，显示每种细胞状态（列）在两个因子（行）中的标准化丰度；点的大小和颜色都表示丰度，只显示高于 0.4 的细胞状态。
- **作者的结论**：窦房结是分区的：起搏细胞与活化的成纤维细胞和 NGF+ 胶质细胞共同位于中央 niche，其周围是由 LYVE1+ 巨噬细胞和其他成纤维细胞构成的外周 niche。
- **作者用的方法**：用 cell2location 把 sc/snRNA-seq 细胞状态映射到 Visium spot，然后对 spot x 细胞状态丰度矩阵做非负矩阵分解（cell2location NMF），找出共同出现的细胞状态因子。
- **和本 skill 脚本的差别**：NMF 把共同出现的细胞状态归入因子（细胞状态 x 因子的点图），而不是像 MISTy 那样对每个 predictor-target 细胞类型对打分；图注说明：只有 a 图的示意图（未裁入）是经许可转载自别处的。
- **出处**：Kanemaru et al. Spatially resolved multiomics of human cardiac niches. *Nature* **619**, 801–810 (2023). [doi:10.1038/s41586-023-06311-1](https://doi.org/10.1038/s41586-023-06311-1)，Fig. 2c,d，CC BY 4.0。截取并缩小，内容未改动。

<a id="e_nhood"></a>

## E2 · 邻域富集和共现

**脚本**：[`scripts/E_neighborhood/nhood_enrichment.py`](../scripts/E_neighborhood/nhood_enrichment.py)

**流程**：P3–P7（单细胞级平台）

**关键代码**

```python
for sample in adata.obs["sample"].unique():                                   # 逐样本做置换检验 / permutation test per sample
    sq.gr.spatial_neighbors(sub, spatial_key="spatial_um", coord_type="generic", delaunay=True)
    sq.gr.nhood_enrichment(sub, cluster_key="cell_type", n_perms=1000, show_progress_bar=False)
mean_z = np.nanmean(stacked, axis=0)                                           # 各样本 z 分数取平均 / mean z over samples
sns.heatmap(plot_z, cmap="bwr", center=0, annot=n_positive.astype(str) + f"/{len(zscores)}", fmt="")
sq.gr.co_occurrence(sub, cluster_key="cell_type", spatial_key="spatial_um", interval=np.linspace(5, 300, 30))
sq.pl.co_occurrence(sub, cluster_key="cell_type", clusters=[...])
```

**输出**（都在 `results/` 下）

- `nhood_enrichment_mean.png` / `.csv`：细胞类型两两之间的平均 z 分数，格子里写「z > 0 的样本数 / 样本总数」
- `nhood_enrichment_<样本>.csv`
- `co_occurrence_<样本>.png`：共现概率比随距离的变化

### 示例输出（模拟数据）

![4 个样本的平均邻域富集 z 分数](gallery/example/e_nhood_P5_nhood_enrichment_mean.png)

*`nhood_enrichment_mean.png`（P5_imaging_scrna）：4 个样本的平均邻域富集 z 分数*

![样本 S1 的共现曲线](gallery/example/e_nhood_P5_co_occurrence_S1.png)

*`co_occurrence_S1.png`（P5_imaging_scrna）：样本 S1 的共现曲线*

### 这张图回答什么问题

有了单细胞级的细胞类型图，就可以直接问：A 细胞和 B 细胞相邻的次数，比随机打乱标签时多还是少。热图里红色（z > 0）表示两类细胞倾向于挨在一起，蓝色（z < 0）表示互相回避；对角线是同类细胞自己聚集，通常很强，所以脚本把它留空。格子里的数字告诉你这个方向在几个样本里成立，只在一个样本里出现的红色不要当结论。共现曲线补充了距离信息：曲线在近距离处高于 1、随距离下降，说明两类细胞在几十微米范围内聚集。这张图的意义是把「看起来挨着」变成有零分布的统计量。

### 已发表文章里的对应图

#### E2-1 · Karimi et al., *Nature* 2023，Fig. 2c

![Karimi et al., Nature 2023 Fig. 2c](gallery/published/e_nhood_1_Karimi2023_Fig2c.png)

- **平台和组织**：成像质谱流式（IMC）；人胶质母细胞瘤和脑转移瘤（核心和边缘）
- **图里画了什么**：细胞类型 x 细胞类型热图（从行读到列），显示成对相互作用-回避得分，蓝色为回避（-1），红色为相互作用（+1）。每个格子分成三条，分别对应胶质母细胞瘤（192 张图像）、脑转移瘤核心（59 张）和脑转移瘤边缘（40 张）。
- **作者的结论**：脑转移瘤中的癌细胞比胶质母细胞瘤中的癌细胞更回避大多数非癌谱系，与紧凑型和浸润型生长相符，而异型相互作用在转移瘤中总体更高；内皮细胞与星形胶质细胞、癌细胞和单核细胞来源的巨噬细胞有较强的相互作用。
- **作者用的方法**：对单张图像做置换检验（每张 1,000 次置换），检测成对细胞间的相互作用或回避，沿用 Jackson et al. 2020 的方法；汇总为 -1 到 +1 的相互作用-回避得分。
- **和本 skill 脚本的差别**：逐图像做置换检验，汇总为有界的相互作用-回避得分（-1 到 +1），而不是对样本取平均的 squidpy nhood_enrichment z-score；每个格子里用条带显示三个肿瘤组。
- **出处**：Karimi et al. Single-cell spatial immune landscapes of primary and metastatic brain tumours. *Nature* **614**, 555–563 (2023). [doi:10.1038/s41586-022-05680-3](https://doi.org/10.1038/s41586-022-05680-3)，Fig. 2c，CC BY 4.0。截取并缩小，内容未改动。

#### E2-2 · Sankowski et al., *Nature Medicine* 2024，Fig. 3e,f

![Sankowski et al., Nature Medicine 2024 Fig. 3e,f](gallery/published/e_nhood_2_Sankowski2024_Fig3ef.png)

- **平台和组织**：原位测序（ISS），单细胞分辨率；人额叶皮层及软脑膜（对照）
- **图里画了什么**：e 图是聚类的细胞类型 x 细胞类型热图，显示九种已注释细胞类型的 squidpy 邻域富集得分（viridis 配色，0 到约 200）。f 图分别显示软脑膜、以及实质/血管周围区室的 squidpy interaction matrix。
- **作者的结论**：软脑膜中与中枢神经系统相关的巨噬细胞，倾向于与成纤维细胞和内皮细胞共同出现并相互作用。
- **作者用的方法**：Squidpy v1.3.0：用 nhood_enrichment 计算邻域富集得分，用 interaction_matrix 计算细胞类型相互作用得分；用 Scanpy 作图。
- **和本 skill 脚本的差别**：思路相同（squidpy nhood_enrichment），但这里只有一张 ISS 切片，没有对样本间的 z-score 取平均，也没有标注一致性计数。
- **出处**：Sankowski et al. Multiomic spatial landscape of innate immune cells at human central nervous system borders. *Nature Medicine* **30**, 186–198 (2024). [doi:10.1038/s41591-023-02673-1](https://doi.org/10.1038/s41591-023-02673-1)，Fig. 3e,f，CC BY 4.0。截取并缩小，内容未改动。

#### E2-3 · Palla et al., *Nature Methods* 2022，Fig. 2b,c

![Palla et al., Nature Methods 2022 Fig. 2b,c](gallery/published/e_nhood_3_Palla2022_Fig2bc.png)

- **平台和组织**：seqFISH；小鼠胚胎（已发表的原肠胚形成/器官发生 seqFISH 数据集）
- **图里画了什么**：b 图是聚类的细胞类型 x 细胞类型热图，显示邻域富集 z-score（蓝色为相对缺乏，红色为富集，色条 -50 到 50）。c 图把富集的 cluster 画在组织坐标中，显示它们在物理位置上的邻近。
- **作者的结论**：该检验重现了已知的邻居关系，例如侧板中胚层与尿囊和中间中胚层，内皮与造血内皮祖细胞，与原数据集作者的结果一致。这是该方法自己的论文。
- **作者用的方法**：Squidpy 基于置换的邻域富集检验，在 Delaunay 三角剖分的空间图上进行（打乱 cluster 标签，计算观测邻居数相对置换邻居数的 z-score）。
- **和本 skill 脚本的差别**：思路相同（它就是 sq.gr.nhood_enrichment 的来源），只展示一个样本，而不是带一致性计数的样本均值。
- **出处**：Palla et al. Squidpy: a scalable framework for spatial omics analysis. *Nature Methods* **19**, 171–178 (2022). [doi:10.1038/s41592-021-01358-2](https://doi.org/10.1038/s41592-021-01358-2)，Fig. 2b,c，CC BY 4.0。截取并缩小，内容未改动。

<a id="e_diffnhood"></a>

## E3 · 两组之间的邻域差异

**脚本**：[`scripts/E_neighborhood/diff_nhood.py`](../scripts/E_neighborhood/diff_nhood.py)

**流程**：P3–P7，需要两组、每组至少 2 个样本

**关键代码**

```python
zscores = np.stack([nhood z-score matrix of each sample])                      # 样本 x 细胞类型 x 细胞类型
diff = zscores[in_group2].mean(axis=0) - zscores[in_group1].mean(axis=0)
pvalues = ttest_ind(zscores[in_group2], zscores[in_group1], axis=0, equal_var=False).pvalue   # Welch t 检验，样本为重复 / samples as replicates
sns.heatmap(diff, cmap="bwr", center=0, annot=np.where(pvalues < 0.05, "*", ""), fmt="", linewidths=0.5)
```

**输出**（都在 `results/` 下）

- `diff_nhood.png`：平均 z 分数之差（第二组 − 第一组），`*` 表示 p < 0.05
- `diff_nhood_zscore.csv`、`diff_nhood_pvalue.csv`

### 示例输出（模拟数据）

![Treated − Control 的邻域富集差异（每组 2 个样本）](gallery/example/e_diffnhood_P5_diff_nhood.png)

*`diff_nhood.png`（P5_imaging_scrna）：Treated − Control 的邻域富集差异（每组 2 个样本）*

### 这张图回答什么问题

上一张图说的是「谁和谁挨着」，这张图说的是「这种相邻关系在两组之间变没变」。红色表示这对细胞在第二组里比第一组更倾向相邻，蓝色相反，星号是以样本为重复做 Welch t 检验的结果。文章里它对应的结论形式是「响应者的肿瘤里 CD8 T 细胞和巨噬细胞接触更多」这一类。每组只有 2–3 个样本时检验力很低，这张图用来挑候选，结论要靠更多样本或独立队列确认。发表的文章里各家画法差别很大（并排热图、哑铃图、回归系数热图），但比较的都是同一件事。

### 已发表文章里的对应图

#### E3-1 · Sorin et al., *Nature* 2023，Fig. 2d

![Sorin et al., Nature 2023 Fig. 2d](gallery/published/e_diffnhood_1_Sorin2023_Fig2d.png)

- **平台和组织**：成像质谱流式（IMC）；人肺腺癌（416 位患者，五种组织学模式）
- **图里画了什么**：细胞类型 x 细胞类型热图，每个格子分成五条，各对应一种组织学模式（lepidic、papillary、acinar、micropapillary、solid）。颜色表示出现显著相互作用（红色）或回避（蓝色）的图像比例；带编号的虚线框标出不同模式间得分不同、并在正文中讨论的细胞对。
- **作者的结论**：成对相互作用随肿瘤分级而变化：在高级别的实性和微乳头模式中，中性粒细胞和内皮细胞与癌细胞的相互作用更多，CD163+ 巨噬细胞与 CD8 T 细胞的相互作用更多；而在低级别的贴壁型（lepidic）肿瘤中，T 细胞与癌细胞接触更多。作者由此认为，空间关系所含的信息超出了细胞频率。
- **作者用的方法**：对每张图像做基于置换检验的成对细胞相互作用/回避分析（1,000 次置换；六个像素以内的细胞算作相互作用；P < 0.01），沿用 Jackson et al. 2020 的方法；按每个组织学亚组中出现显著相互作用或回避的图像比例作图。
- **和本 skill 脚本的差别**：并排比较五个患者组，用条带显示每组中出现显著相互作用的比例，并用方框突出有差异的细胞对，而不是画两组 z-score 之差并用 Welch t 检验星号标注。
- **出处**：Sorin et al. Single-cell spatial landscapes of the lung tumour immune microenvironment. *Nature* **614**, 548–554 (2023). [doi:10.1038/s41586-022-05672-3](https://doi.org/10.1038/s41586-022-05672-3)，Fig. 2d，CC BY 4.0。截取并缩小，内容未改动。

#### E3-2 · Jiang et al., *Immunity* 2022，Fig. 5E

![Jiang et al., Immunity 2022 Fig. 5E](gallery/published/e_diffnhood_2_Jiang2022_Fig5E.jpg)

- **平台和组织**：MIBI-TOF 多重离子束成像（PANINI 蛋白加核酸 panel）；恒河猴淋巴结，SIV 感染对比未感染
- **图里画了什么**：哑铃形点图，每一行是一个有方向的细胞类型对（A 到 B，由右侧的色条标明），x 轴是观测与置换邻居距离之比的 log2 倍数变化，零点左侧的点表示比预期更近。红色三角为 SIV 感染动物，青绿色方块为未感染动物，二者以线相连；箭头标出作者讨论的细胞对。
- **作者的结论**：感染重新组织了淋巴结中的细胞位置：感染组织中 B 细胞与巨噬细胞的相互作用增加，NK 与 CD4 T 细胞、NK 与 NK 的相互作用也增加，因此作者接着研究 B 细胞和巨噬细胞驱动的免疫抑制。
- **作者用的方法**：对每个视野中的细胞质心做 Delaunay 三角剖分（R 包 deldir）；对每个有方向的细胞类型对，把平均邻居距离与 1,000 次标签置换比较（Wilcoxon 检验）；分别对感染和未感染动物计算观测距离相对期望距离的 log2 富集倍数。
- **和本 skill 脚本的差别**：按置换归一化的 Delaunay 边距离给每个细胞对打分，并以成对的点加选定细胞对上的箭头展示两种条件，而不是画组间富集 z-score 差异的热图并用 t 检验星号标注。
- **出处**：Jiang et al. Combined protein and nucleic acid imaging reveals virus-dependent B cell and macrophage immunosuppression of tissue microenvironments. *Immunity* **55**, 1118–1134.e8 (2022). [doi:10.1016/j.immuni.2022.03.020](https://doi.org/10.1016/j.immuni.2022.03.020)，Fig. 5E，CC BY 4.0。截取并缩小，内容未改动。

#### E3-3 · Aung et al., *Nature Genetics* 2025，Fig. 4e,f

![Aung et al., Nature Genetics 2025 Fig. 4e,f](gallery/published/e_diffnhood_3_Aung2025_Fig4ef.png)

- **平台和组织**：CODEX（PhenoCycler-Fusion）；人非小细胞肺癌组织芯片，免疫治疗前（进展者对比未进展者）
- **图里画了什么**：e 图是聚类热图，显示细胞类型（行）在各细胞邻域（列）中的 OLS 系数，每个格子标有数值，P < 0.05 处标星号。f 图并排显示两张细胞类型 x 细胞类型的相互作用得分热图，一张是未进展者，一张是进展者，各自使用独立的发散色标。
- **作者的结论**：未进展者的 M2 巨噬细胞与 CD4 T 细胞、M2 巨噬细胞与 CD8 T 细胞的相互作用更强，作者将其解读为支持免疫的微环境；而增殖的肿瘤细胞主要与粒细胞和血管相互作用。
- **作者用的方法**：Nolan 实验室的 NeighborhoodCoordination 流程（十个最近邻，十个细胞邻域）；按二元的无进展生存结局检验差异富集，用普通最小二乘线性模型（F 检验）；f 图中的成对相互作用得分如何计算，在我读过的 Methods 文本中没有说明。
- **和本 skill 脚本的差别**：差异以每种细胞类型和每个邻域上对进展状态的回归系数（带星号）给出，另有分组的成对热图，而不是对每个样本的成对 nhood-enrichment z-score 做 Welch t 检验。
- **出处**：Aung et al. Spatial signatures for predicting immunotherapy outcomes using multi-omics in non-small cell lung cancer. *Nature Genetics* **57**, 2482–2493 (2025). [doi:10.1038/s41588-025-02351-7](https://doi.org/10.1038/s41588-025-02351-7)，Fig. 4e,f，CC BY 4.0。截取并缩小，内容未改动。

<a id="f_liana"></a>

## F1 · 空间约束的配体–受体共表达（LIANA+）

**脚本**：[`scripts/F_communication/lr_spatial_liana.py`](../scripts/F_communication/lr_spatial_liana.py)

**流程**：P1–P6

**关键代码**

```python
li.ut.spatial_neighbors(sub, bandwidth=bandwidth_um, cutoff=0.1, kernel="gaussian", set_diag=True)   # spot: 200 µm；cell: 50 µm
lrdata = li.mt.bivariate(sub, resource_name="consensus", local_name="cosine", global_name="morans", n_perms=100, nz_prop=0.2, use_raw=False)
lrdata.var.sort_values("morans", ascending=False).to_csv(f"lr_global_{sample}.csv")
sq.pl.spatial_scatter(lrdata, color=top_pairs, shape=None, cmap="coolwarm")
```

**输出**（都在 `results/` 下）

- `lr_global_<样本>.csv`：每对配受体的全局空间得分（Moran's R）排名
- `lr_local_<样本>.h5ad`：spot × 配受体对的局部得分
- `lr_local_top.png`：排名最高的 4 对配受体的局部得分图

### 示例输出（模拟数据）

![排名前 4 的配受体对的局部得分（样本 S1）](gallery/example/f_liana_P1_lr_local_top.png)

*`lr_local_top.png`（P1_lowres_scrna）：排名前 4 的配受体对的局部得分（样本 S1）*

### 这张图回答什么问题

单细胞数据做的配受体分析只知道「A 细胞表达配体、B 细胞表达受体」，不知道它们是不是真的挨着。这一步要求配体和受体在空间上邻近的位置同时表达：全局得分给每对配受体排名，局部得分图告诉你这对配受体在组织的哪一块共表达。读图时红色区域就是这条信号轴可能起作用的位置，把它和 niche 图、细胞类型图叠着看，就能说「某条信号集中在肿瘤–间质交界」。它给的是候选，不是证明；靶向 panel 要先看还剩多少对配受体。

### 已发表文章里的对应图

#### F1-1 · Dimitrov et al., *Nature Cell Biology* 2024，Fig. 5f,g

![Dimitrov et al., Nature Cell Biology 2024 Fig. 5f,g](gallery/published/f_liana_1_Dimitrov2024_Fig5fg.png)

- **平台和组织**：Visium（10x Genomics）；心肌梗死后的人类心脏（缺血样本 ACH0014；Kuppe 等人 Nature 2022 的公开 Visium 数据集，经重新分析）
- **图里画了什么**：同一张缺血心脏切片的两幅 Visium 图。每个 spot 按某个配体–受体对的局部、空间加权余弦相似度着色：f 图为 FN1→ITGA5_ITGB1，g 图为 SPP1→ITGA5_ITGB1。色条范围为 0 到约 0.9（viridis）；黄色区域表示相邻 spot 中配体与受体复合物共表达。
- **作者的结论**：促纤维化配体 FN1 和 SPP1 在缺血区域内与含 ITGB1 的整合素受体局部共现。这与纤维化相关的细胞间程序（NMF 因子 1）一致，也与已发表的关于梗死后肌成纤维细胞/巨噬细胞驱动重塑的工作一致。
- **作者用的方法**：使用 LIANA+ 的局部双变量指标：计算配体与受体（复合物）表达之间经空间加权的余弦相似度，在 28 张切片上逐 spot 计算；随后对各切片的局部得分做 NMF 分解。
- **和本 skill 脚本的差别**：局部指标相同（LIANA+ 空间加权余弦相似度）。图中展示的配受体对是作者从 28 张切片局部得分的 NMF 分解中选出的，而不是在每张切片内按全局 Moran's R 排序选出的。
- **出处**：Dimitrov et al. LIANA+ provides an all-in-one framework for cell–cell communication inference. *Nature Cell Biology* **26**, 1613–1622 (2024). [doi:10.1038/s41556-024-01469-w](https://doi.org/10.1038/s41556-024-01469-w)，Fig. 5f,g，CC BY 4.0。截取并缩小，内容未改动。

#### F1-2 · Gu et al., *Nature* 2024，Extended Data Fig. 9g

![Gu et al., Nature 2024 Extended Data Fig. 9g](gallery/published/f_liana_2_Gu2024_ExtDataFig9g.jpg)

- **平台和组织**：Visium（10x Genomics）；小鼠盲肠/近端结肠 Swiss-roll 切片，肝螺杆菌（Helicobacter hepaticus）定植的小鼠（两只代表性动物）
- **图里画了什么**：四幅 Visium 组织图（两只小鼠 × 两个配体–受体对）。每个 spot 按 stLearn LR 得分校正后逐 spot P 值的 −log10 着色，色阶为蓝到红，叠加在 H&E 图像上。图的标题为 “Ccl8-Ccr2” 和 “Ccl9-Cxcr3”（Methods 中第二个配受体对写作 Cxcl9_Cxcr3）。
- **作者的结论**：Ccl8–Ccr2 和 Cxcl9–Cxcr3 得分显著的 spot，被用作空间证据，支持由 NICHE-seq/CellPhoneDB 推断出的 niche 特异趋化因子轴：固有层中的 CCR2 轴，以及淋巴聚集体中的 CXCR3 轴，二者负责定位效应 Treg 细胞。
- **作者用的方法**：使用 stLearn 做空间配体–受体分析（st.tl.cci.run，connectomeDB2020_lit，spot 内模式，distance=None，10,000 个随机配对）；逐 spot 的 P 值用 BH 法校正（st.tl.cci.adj_pvals），并用 st.pl.lr_result_plot 作图。
- **和本 skill 脚本的差别**：stLearn 在每个 spot 内部计算配体–受体共表达得分，并按置换检验的显著性给 spot 着色。本 skill 的脚本则按 LIANA+ 的高斯核邻域加权余弦得分给 spot 着色。
- **备注**：原文图注把这张图标为 e，但图上的字母是 g，正文引用为 Extended Data Fig. 9f,g；图上的标题写作 Ccl9-Cxcr3，Methods 里这对配受体是 Cxcl9_Cxcr3。
- **出处**：Gu et al. Immune microniches shape intestinal Treg function. *Nature* **628**, 854–862 (2024). [doi:10.1038/s41586-024-07251-0](https://doi.org/10.1038/s41586-024-07251-0)，Extended Data Fig. 9g，CC BY 4.0。截取并缩小，内容未改动。

#### F1-3 · Quintana et al., *Nature Communications* 2022，Fig. 6E

![Quintana et al., Nature Communications 2022 Fig. 6E](gallery/published/f_liana_3_Quintana2022_Fig6E.png)

- **平台和组织**：Visium（10x Genomics）；小鼠脑切片，慢性布氏锥虫（Trypanosoma brucei）感染（感染后 45 天）
- **图里画了什么**：一张感染小鼠脑切片的 Visium 图。每个 spot 按 Tnfsf13b（BAFF）及其受体 Tnfrsf17（BCMA）的预测空间配体–受体信号着色（彩虹色阶，由低到高）。高值仅出现在图中标为 LV、d3V 和 M 的区域。
- **作者的结论**：BAFF–BCMA 配受体对的共表达局限于室周器官和软脑膜，也就是浆细胞聚集的同一些区域。这支持慢性感染期间存在小胶质细胞向浆细胞传递的生存信号（后续用 smFISH 和流式细胞术做了验证）。
- **作者用的方法**：使用 NICHES v0.0.2（空间背景下的配体–受体共表达，FANTOM5 配体–受体数据库，默认参数），以空间 feature plot 展示。
- **和本 skill 脚本的差别**：NICHES 是把邻近 spot 的配体表达乘以接收 spot 的受体表达，而不是计算核加权余弦相似度。图中只展示一个由假设驱动的配受体对，而不是按全局空间统计量排序的前几名配受体对。
- **出处**：Quintana et al. Single cell and spatial transcriptomic analyses reveal microglia-plasma cell crosstalk in the brain during Trypanosoma brucei infection. *Nature Communications* **13**, 5752 (2022). [doi:10.1038/s41467-022-33542-z](https://doi.org/10.1038/s41467-022-33542-z)，Fig. 6E，CC BY 4.0。截取并缩小，内容未改动。

<a id="f_ligrec"></a>

## F2 · 目标细胞邻域内的配体–受体点图

**脚本**：[`scripts/F_communication/ligrec_neighborhood.py`](../scripts/F_communication/ligrec_neighborhood.py)

**流程**：P3–P6 可选（先改 `target_cell_type`）

**关键代码**

```python
sq.gr.spatial_neighbors(adata, library_key="sample", spatial_key="spatial_um", coord_type="generic", radius=cfg["radius_um"])
neighbor_index = adata.obsp["spatial_connectivities"][is_target].nonzero()[1]
nhood = adata[np.union1d(np.where(is_target)[0], neighbor_index)].copy()        # 目标细胞 + 它的邻居 / target cells + their neighbours
li.mt.cellphonedb(nhood, groupby="cell_type", resource_name="consensus", expr_prop=0.1, use_raw=False, n_perms=1000)
li.pl.dotplot(adata=nhood, colour="lr_means", size="cellphone_pvals", inverse_size=True, source_labels=[target_cell_type], top_n=20, ...)
```

**输出**（都在 `results/` 下）

- `ligrec_<目标细胞>.png`：目标细胞作为发送方的显著配受体对
- `ligrec_<目标细胞>.csv`：全部结果

### 示例输出（模拟数据）

![巨噬细胞及其 50 µm 邻域内的显著配受体对](gallery/example/f_ligrec_P5_ligrec_Macrophage.png)

*`ligrec_Macrophage.png`（P5_imaging_scrna）：巨噬细胞及其 50 µm 邻域内的显著配受体对*

### 这张图回答什么问题

这是文章里最常见的 CellPhoneDB 式点图，区别在于只用了目标细胞和它空间上的邻居，离得远的细胞不参与。每一行是一对配体–受体，每一列是「发送细胞 → 接收细胞」，点的颜色是平均表达，点越大越显著。读图时横着看一对配受体在哪些细胞对之间出现，竖着看某一对细胞之间有哪些信号。它的意义是把「这两类细胞相邻」（邻域富集的结论）推进到「它们之间可能通过哪条信号对话」。和上一步一样，结果是假设，需要原位验证或功能实验。

### 已发表文章里的对应图

#### F2-1 · Cranley et al., *Nature* 2026，Fig. 3j

![Cranley et al., Nature 2026 Fig. 3j](gallery/published/f_ligrec_1_Cranley2026_Fig3j.png)

- **平台和组织**：Visium HD（10x Genomics）；人类胎儿心脏，窦房结区域
- **图里画了什么**：一张 CellPhoneDB 点图。行为发送细胞→接收细胞对（窦角起搏细胞、SAN 头部、SAN 尾部和右心房心肌细胞，分别向副交感神经元发出信号），列为轴突导向相关的配体–受体对。点的大小和颜色都表示相互作用对的平均表达量，红色轮廓标出置换检验 P < 0.1 的配受体对。左侧有一个小的流程示意图，说明了 Visium HD 的 niche 限定。
- **作者的结论**：在窦房结 niche 内，SAN 头部和窦角起搏细胞与副交感神经元之间的 semaphorin、ephrin 和 SLIT–ROBO 相互作用，比工作心房肌细胞更多、更强。这提示起搏细胞提供了招募神经元进入发育中窦房结的信号。
- **作者用的方法**：使用 CellPhoneDB v5（statistical_analysis_method，默认参数；仅保留在 ≥5% 细胞中表达的基因），分析 Visium HD 的细胞类型，配体–受体基因限定在用 TissueTypist 识别的、空间定义的窦房结 niche 内。
- **和本 skill 脚本的差别**：这里把细胞限定在已注释的组织 niche（TissueTypist）内，而不是限定在目标细胞类型周围的固定半径内；使用的是 CellPhoneDB v5 原生的统计方法，而不是 LIANA 重新实现的 CellPhoneDB。行与列相对于 li.pl.dotplot 是转置的。
- **出处**：Cranley et al. Dynamics of human cardiogenesis and its disruption in trisomy 21. *Nature* **658**, 1260–1271 (2026). [doi:10.1038/s41586-026-11125-y](https://doi.org/10.1038/s41586-026-11125-y)，Fig. 3j，CC BY 4.0。截取并缩小，内容未改动。

#### F2-2 · Marečková et al., *Nature Genetics* 2024，Extended Data Fig. 9c

![Marečková et al., Nature Genetics 2024 Extended Data Fig. 9c](gallery/published/f_ligrec_2_Mareckova2024_ExtDataFig9c.jpg)

- **平台和组织**：scRNA-seq/snRNA-seq 图谱；细胞类型根据已有知识、smFISH 或对 Visium spot 做 cell2location 去卷积，被分配到空间微环境；人类子宫内膜（血管 niche：内皮细胞、血管周细胞、巨噬细胞和子宫 NK 细胞）
- **图里画了什么**：一张点图。行为配体–受体对（分为招募类和促血管生成类），列为子宫内膜血管 niche 中的发送细胞→接收细胞类型对。点的大小为相互作用双方的平均表达量，颜色为缩放后的平均表达量（viridis），红圈标出有一方为差异表达基因的显著相互作用。
- **作者的结论**：内皮细胞和血管周细胞表达细胞外基质蛋白、趋化因子（CCL14、CCL23、CCL26）和 CSF1，可能招募并支持巨噬细胞和子宫 NK1 细胞；巨噬细胞则回传 VEGF 家族的促血管生成信号。这提示子宫内膜再生过程中存在免疫–血管间的相互作用。
- **作者用的方法**：使用 CellPhoneDB v4.0.0 基于差异表达基因（DEG）的方法。保留相互作用的条件是：配对双方在 ≥10% 的细胞中表达；两种细胞类型处于人工定义的、具有时空特征的同一子宫内膜微环境；且至少有一方为差异表达基因。
- **和本 skill 脚本的差别**：空间限制是把解离数据中的细胞类型分配到共定位的微环境来实现的，显著性来自差异表达，而不是像基于成像的数据那样，在实测半径内对细胞做置换检验。
- **出处**：Marečková et al. An integrated single-cell reference atlas of the human endometrium. *Nature Genetics* **56**, 1925–1937 (2024). [doi:10.1038/s41588-024-01873-w](https://doi.org/10.1038/s41588-024-01873-w)，Extended Data Fig. 9c，CC BY 4.0。截取并缩小；落入截图范围的相邻 b 图一角已涂白。

#### F2-3 · Gu et al., *Nature* 2024，Fig. 5a

![Gu et al., Nature 2024 Fig. 5a](gallery/published/f_ligrec_3_Gu2024_Fig5a.png)

- **平台和组织**：NICHE-seq（对确定组织 niche 内的细胞做双光子光激活，再做 10x scRNA-seq）；小鼠盲肠/结肠，Helicobacter hepaticus 定植：固有层（LP）和淋巴聚集体（LA）微 niche
- **图里画了什么**：两张 CellPhoneDB 点图，每个空间 niche 一张（左为 LP，右为 LA）。行为配体–受体对，列为涉及效应 Treg 细胞的发送细胞→接收细胞对。点的大小为 −log10 P 值，颜色为两个配对分子平均表达量的 log2。
- **作者的结论**：在固有层中，预测效应 Treg 细胞主要与 CD206+ 和 IL-1β+ 巨噬细胞相互作用（例如 CCR2/CCR5 与 CCL7/CCL8，CSF1R–CSF1）；在淋巴聚集体中，则与树突状细胞和 ILC3 相连（例如 CXCR3–CXCL9，ICAM1–ITGAL）。因此 niche 决定了 Treg 细胞接触的伙伴细胞和接收的信号。
- **作者用的方法**：对从各个光标记 niche（LP、LA）回收的细胞分别运行 CellPhoneDB（默认参数）；只保留每个区域细胞数 >30 的细胞类型，使用 P < 0.01 的唯一配对，排除 MHCII 相互作用。
- **和本 skill 脚本的差别**：邻近关系是通过实验确定的，即在解离前对 niche 内的细胞做光标记；而不是像在 Xenium/CosMx/HD 数据上那样，用计算方法选取目标细胞类型一定半径内的细胞。运行的是 CellPhoneDB 本身，而不是 LIANA 的实现。
- **出处**：Gu et al. Immune microniches shape intestinal Treg function. *Nature* **628**, 854–862 (2024). [doi:10.1038/s41586-024-07251-0](https://doi.org/10.1038/s41586-024-07251-0)，Fig. 5a，CC BY 4.0。截取并缩小；只截取 a 图的两张点图，其下方的示意图未包含。

<a id="f_commot"></a>

## F3 · 信号流向（COMMOT）

**脚本**：[`scripts/F_communication/commot_flow.py`](../scripts/F_communication/commot_flow.py)

**流程**：P1、P2 可选，单样本运行，需要单独的 `commot` 环境

**关键代码**

```python
lr_table = ct.pp.ligand_receptor_database(species=cfg["species"], signaling_type="Secreted Signaling", database="CellChat")
lr_table = ct.pp.filter_lr_database(lr_table, adata, min_cell_pct=0.05)
ct.tl.spatial_communication(adata, database_name="cellchat", df_ligrec=lr_table, dis_thr=200, heteromeric=True, pathway_sum=True)
ct.tl.communication_direction(adata, database_name="cellchat", pathway_name=pathway, k=5)
ct.pl.plot_cell_communication(adata, database_name="cellchat", pathway_name=pathway, plot_method="grid", background="cluster", clustering="niche", ...)
```

**输出**（都在 `results/` 下）

- `commot_<通路>.png`：每个通路一张流向图，背景按 niche 上色
- `obsm['commot-cellchat-sum-sender' / '-receiver']`：每个 spot 的发送和接收强度

### 示例输出（模拟数据）

这一步需要单独的 `commot` 环境，本 skill 还没有在本机实测过（见 README 的测试一节），所以这里没有示例输出。

### 这张图回答什么问题

前两步回答「哪里有配受体共表达」，这一步多回答一个问题：信号往哪个方向走。COMMOT 用最优传输把配体的来源和受体的去处匹配起来，同时限制信号能传的最远距离，最后在切片上画出箭头或流线。读图时箭头从发送区域指向接收区域，箭头密而一致的地方是信号流动明确的区域。文章里用它支持「某类细胞向某个区域发出信号」这样带方向的说法。方向是由表达和距离推出来的，不是实测，而且只能单样本运行。

### 已发表文章里的对应图

#### F3-1 · Cang et al., *Nature Methods* 2023，Fig. 5a,b

![Cang et al., Nature Methods 2023 Fig. 5a,b](gallery/published/f_commot_1_Cang2023_Fig5ab.png)

- **平台和组织**：Visium（10x Genomics）；人类乳腺癌（3,798 个 spot）
- **图里画了什么**：a 图在 H&E 图像上叠加了一个黑色箭头网格，每个箭头表示推断出的局部 midkine（MK）信号方向。b 图为同一切片，每个 spot 按接收到的 midkine 信号量着色（蓝色低，红色高）。
- **作者的结论**：Midkine 是这张肿瘤切片中最活跃的通路，具有清晰的空间方向性，并有不同的信号接收区域。随后，作者以接收信号图作为协变量，寻找表达依赖于 midkine 信号的基因。
- **作者用的方法**：使用 COMMOT（collective optimal transport，集体最优传输）推断细胞间通讯，再针对 midkine（MK）通路绘制其信号方向向量场；这是该方法自己的论文。
- **和本 skill 脚本的差别**：方法相同（用 COMMOT 的通讯方向，以网格向量场表示），但这里画在 H&E 图像上，而不是画在聚类上。
- **出处**：Cang et al. Screening cell–cell communication in spatial transcriptomics via collective optimal transport. *Nature Methods* **20**, 218–228 (2023). [doi:10.1038/s41592-022-01728-4](https://doi.org/10.1038/s41592-022-01728-4)，Fig. 5a,b，CC BY 4.0。截取并缩小，内容未改动。

#### F3-2 · Erickson et al., *Nature Genetics* 2026，Fig. 7c

![Erickson et al., Nature Genetics 2026 Fig. 7c](gallery/published/f_commot_2_Erickson2026_Fig7c.jpg)

- **平台和组织**：Stereo-seq（该面板的图注未写明平台；Stereo-seq 是该研究的主要空间数据集，COMMOT 在所有空间数据集上都运行过）；人类胚胎面部，受孕后第 6 周
- **图里画了什么**：两张面部组织切片，位置按所选细胞类型着色（FOX+ 间充质、神经元、软骨细胞、NPC、成骨细胞、其他），并叠加了 neuregulin（NRG，左）和 pleiotrophin（PTN，右）信号的箭头网格。箭头方向和长度分别表示 COMMOT 信号得分的方向和大小。
- **作者的结论**：预测 neuregulin 和 pleiotrophin 信号在外周神经元与多种间充质亚型之间传递。作者据此提出外周神经元有助于精细调控面部骨骼的塑形，并在 Neurog1 敲除小鼠中做了检验。
- **作者用的方法**：对 NRG 和 PTN 通路使用 COMMOT 计算信号活性和方向；细胞类型来自 CellTypist 标签迁移。
- **和本 skill 脚本的差别**：方法相同（用 COMMOT 的方向，以箭头网格叠加在细胞类型颜色上），应用于 Stereo-seq 数据。
- **出处**：Erickson et al. Atlas of cell types and regulatory elements underlying human facial diversity. *Nature Genetics* **58**, 2645–2659 (2026). [doi:10.1038/s41588-026-02748-y](https://doi.org/10.1038/s41588-026-02748-y)，Fig. 7c，CC BY 4.0。截取并缩小，内容未改动。

#### F3-3 · Kats et al., *Nature Communications* 2024，Fig. 3C

![Kats et al., Nature Communications 2024 Fig. 3C](gallery/published/f_commot_3_Kats2024_Fig3C.png)

- **平台和组织**：Visium（10x Genomics）；带种系 TP53 突变的人类 SHH 型髓母细胞瘤（Li–Fraumeni 综合征；样本 LFS8，3,983 个 spot）
- **图里画了什么**：左侧：同一张肿瘤切片的两幅图，spot 按发出（上）或接收（下）的 midkine 信号由蓝到红着色，并叠加流线，流线箭头表示信号的总体方向。右侧：同一样本中排名前十的通路的 COMMOT 平均通讯得分条形图，midkine 居首。
- **作者的结论**：Midkine 是 Li–Fraumeni 髓母细胞瘤中占主导的细胞间通讯通路，其活性约为散发性肿瘤的两倍。作者认为这是这类肿瘤中各细胞群之间的一条重要通讯途径。
- **作者用的方法**：使用 COMMOT 及其内置的人类 CellChat 配体–受体数据库；最大通讯距离设为最小 spot 中心距的五倍。
- **和本 skill 脚本的差别**：COMMOT 流程相同，但方向是以流线画在发送/接收信号强度图上，而不是以箭头网格画在聚类上。
- **出处**：Kats et al. Spatio-temporal transcriptomics of chromothriptic SHH-medulloblastoma identifies multiple genetic clones that resist treatment and drive relapse. *Nature Communications* **15**, 10370 (2024). [doi:10.1038/s41467-024-54709-w](https://doi.org/10.1038/s41467-024-54709-w)，Fig. 3C，CC BY 4.0。截取并缩小，内容未改动。

<a id="g_cnv"></a>

## G1 · 空间 CNV：区分肿瘤和正常区域、看克隆分布

**脚本**：[`scripts/G_special/cnv_infercnvpy.py`](../scripts/G_special/cnv_infercnvpy.py)

**流程**：P1–P4 可选（全转录组平台），先在 config 里填 `gtf` 和 `cnv_reference`

**关键代码**

```python
cnv.io.genomic_position_from_gtf(cfg["gtf"], adata)
cnv.tl.infercnv(adata, reference_key="cell_type", reference_cat=cfg["cnv_reference"], window_size=250)
cnv.tl.pca(adata); cnv.pp.neighbors(adata); cnv.tl.leiden(adata, resolution=0.3); cnv.tl.cnv_score(adata)
cnv.pl.chromosome_heatmap(adata, groupby="cnv_leiden")
sq.pl.spatial_scatter(adata, color=["cnv_score", "cnv_leiden"], library_key="sample", spatial_key="spatial_um", shape=None)
```

**输出**（都在 `results/` 下）

- `cnv_heatmap.png`：按 CNV 聚类分组的染色体热图
- `spatial_cnv.png`：CNV 得分和 CNV 聚类的空间分布
- `cnv_per_spot.csv`

### 示例输出（模拟数据）

模拟数据只有约 300 个基因，不够沿染色体做平滑，所以这里没有示例输出；真实的全转录组数据才能跑这一步。

### 这张图回答什么问题

肿瘤细胞有大片段的拷贝数变化，相邻基因的表达会整体升高或降低，所以可以从表达反推 CNV。热图的列是按染色体排好的基因，行是 spot，红色是扩增、蓝色是缺失；行按 CNV 模式聚成几类，每一类可以看作一个克隆。再把克隆画回切片，就能看到哪些区域是肿瘤、哪些是正常，以及不同克隆各占哪一块。它的意义有两层：一是不依赖病理标注就把恶性区域找出来，二是看肿瘤内部的克隆结构，甚至发现形态上还正常但已经带有 CNV 的区域。结果依赖正常参考的选择，参考里混进肿瘤细胞会把真实的 CNV 抹掉。

### 已发表文章里的对应图

#### G1-1 · Erickson et al., *Nature* 2022，Fig. 3a,c,d

![Erickson et al., Nature 2022 Fig. 3a,c,d](gallery/published/g_cnv_1_Erickson2022_Fig3acd.jpg)

- **平台和组织**：Visium；人前列腺（切片 H2_1，含肿瘤和良性上皮混合区域）
- **图里画了什么**：a 图是全基因组推断 CNV 热图：行是 Visium spot，列是沿 1-X 号染色体排列的基因，红色表示推断的扩增，蓝色表示推断的缺失，侧边的色条把每一段 spot 归入克隆 A-G（MYC 和 PTEN 位点用箭头标出）。c 图和 d 图把同样的 spot 放回 H&E 图像上，分别按病理学家共识的组织学类型（良性、PIN、Gleason 分级组）和按 CNV 克隆着色。
- **作者的结论**：克隆在空间上形成连续的斑块，但只有部分与组织学分区一致。克隆 C 由组织学上良性的腺体组成，却已经带有邻近癌克隆中的许多拷贝数改变（包括 8 号和 10 号染色体的事件）。因此携带 CNV 的克隆扩张先于组织学肿瘤边界出现，并且越过了这条边界。
- **作者用的方法**：SpatialInferCNV（作者自己的 R 包，封装了 inferCNV，以组织学上为良性的 spot 作参考集）；根据推断出的 CNV 谱做层次聚类，把 spot 分成克隆 A-G
- **和本 skill 脚本的差别**：作者在 R 中对每个 spot 运行 inferCNV，用人工筛选的良性 spot 作参考，并把层次聚类树切开得到克隆。本 skill 的脚本则使用 infercnvpy，以正常参考细胞类型为参照，并对 CNV 矩阵做 Leiden 聚类（cnv_leiden）。
- **出处**：Erickson et al. Spatially resolved clonal copy number alterations in benign and malignant tissue. *Nature* **608**, 360–367 (2022). [doi:10.1038/s41586-022-05023-2](https://doi.org/10.1038/s41586-022-05023-2)，Fig. 3a,c,d，CC BY 4.0。截取并缩小；b 图已涂白。

#### G1-2 · Hu et al., *Nature Genetics* 2024，Extended Data Fig. 10f-h

![Hu et al., Nature Genetics 2024 Extended Data Fig. 10f-h](gallery/published/g_cnv_2_Hu2024_ExtDataFig10fgh.jpg)

- **平台和组织**：Visium；人透明细胞肾细胞癌（肿瘤 Y7_T 和 X98_T）
- **图里画了什么**：对两个肿瘤，f 图和 h 图左侧把 Visium spot 画在组织坐标上，按 Seurat 聚类着色；旁边（g 图和 h 图右侧）是每个 spot 沿 1-22 号染色体的推断拷贝数评分热图（蓝色为缺失，红色为扩增），行按同样的聚类分组。h 图中的虚线框把一个空间区域和热图中对应的那一段行连起来。
- **作者的结论**：在 X98_T 中，9 号染色体缺失出现在去透明细胞分化（DCCD，类 IM4）表型的区域，而类 IM2 区域保持 9 号染色体二倍体，这与 snRNA-seq 的结果一致；Y7_T 的各区域之间没有亚克隆拷贝数差异。作者据此认为，DCCD 转变并不严格依赖亚克隆 SCNA 事件。
- **作者用的方法**：对 Visium spot 运行 SPATA2 的 runCnvAnalysis（基于 infercnv），以正常肾皮质样本的空间数据作参考；spot 按 Seurat 表达聚类分组
- **和本 skill 脚本的差别**：inferCNV 的原理相同，但行按表达（Seurat）聚类分组，而不是按 CNV 谱的聚类分组；参考是另一张正常组织切片，而不是同一数据中的正常细胞类型；并且是通过 SPATA2 在 R 中运行的。
- **出处**：Hu et al. Multi-omic profiling of clear cell renal cell carcinoma identifies metabolic reprogramming associated with disease progression. *Nature Genetics* **56**, 442–457 (2024). [doi:10.1038/s41588-024-01662-5](https://doi.org/10.1038/s41588-024-01662-5)，Extended Data Fig. 10f-h，CC BY 4.0。截取并缩小，内容未改动。

#### G1-3 · Russell et al., *Nature* 2024，Fig. 4c,d

![Russell et al., Nature 2024 Fig. 4c,d](gallery/published/g_cnv_3_Russell2024_Fig4cd.png)

- **平台和组织**：Slide-tags（带空间条形码的单细胞核；snRNA-seq + snATAC-seq 多组学）；人黑色素瘤淋巴结转移灶
- **图里画了什么**：c 图画出两个肿瘤表达聚类（tumour 1 和 tumour 2）的细胞核在组织切片中的位置。d 图是 inferCNV 热图（修正后的表达值，蓝色 0.85 到红色 1.15），沿 1-22 号染色体排列，行分为非肿瘤参考细胞核、tumour 2 和 tumour 1。
- **作者的结论**：这两个转录组上不同的肿瘤群体占据切片中不同的区域，并且推断出的拷贝数谱不同（例如 6 号染色体），所以它们是遗传上不同的克隆，而不只是不同的表达状态。
- **作者用的方法**：对完成空间定位的细胞核转录组运行 inferCNV v1.3.3（cutoff = 0.1，cluster_by_groups，denoise，HMM），把所有未标注为肿瘤的细胞核作为正常参考
- **和本 skill 脚本的差别**：分辨率是单细胞核而不是 spot；使用带 HMM 的 R 版 inferCNV，而不是 infercnvpy；行按表达定义的肿瘤聚类分组，而不是按 CNV 矩阵的 Leiden 聚类分组。这篇是单独的技术论文，不是 Visium 流程。
- **出处**：Russell et al. Slide-tags enables single-nucleus barcoding for multimodal spatial genomics. *Nature* **625**, 101–109 (2024). [doi:10.1038/s41586-023-06837-4](https://doi.org/10.1038/s41586-023-06837-4)，Fig. 4c,d，CC BY 4.0。截取并缩小；c、d 两图重新上下排列。

<a id="g_svg"></a>

## G2 · 空间可变基因（Moran's I）

**脚本**：[`scripts/G_special/svg_moran.py`](../scripts/G_special/svg_moran.py)

**流程**：P1–P7

**关键代码**

```python
for sample in adata.obs["sample"].unique():                                   # 逐样本计算 / per sample
    sq.gr.spatial_neighbors(sub, spatial_key="spatial_um", coord_type="generic", n_neighs=6)
    sq.gr.spatial_autocorr(sub, mode="moran", genes=genes, n_perms=100, show_progress_bar=False)
summary = pd.DataFrame({"mean_I": moran_i.mean(axis=1), "n_samples_significant": significant.sum(axis=1)})
sq.pl.spatial_scatter(adata, color=summary.index[:6].tolist(), library_key="sample", spatial_key="spatial_um", shape=None)
```

**输出**（都在 `results/` 下）

- `svg_moran.csv`：每个基因的平均 Moran's I 和在几个样本里显著
- `svg_moran_<样本>.csv`
- `svg_top.png`：排名最高的 6 个基因的表达图

### 示例输出（模拟数据）

![Moran's I 最高的 6 个基因（每行一个样本）](gallery/example/g_svg_P1_svg_top.png)

*`svg_top.png`（P1_lowres_scrna）：Moran's I 最高的 6 个基因（每行一个样本）*

### 这张图回答什么问题

Moran's I 衡量的是：一个基因在相邻位置的表达是否相似。I 接近 1 说明表达成片分布，接近 0 说明随机散布。这张图把 I 最高的基因画在切片上，每个基因一张小图。读图时看表达是不是集中在某个结构里；排在前面的基因往往就是某个解剖区域或细胞类型的 marker。它的意义是不依赖聚类和注释，直接让数据告诉你哪些基因有空间结构，可以用来发现聚类没分出来的梯度或小结构。脚本逐样本计算再汇总，避免把样本之间的批次差异误当成空间模式。

### 已发表文章里的对应图

#### G2-1 · Ninh et al., *Nature* 2024，Fig. 1e,g,i,k,m

![Ninh et al., Nature 2024 Fig. 1e,g,i,k,m](gallery/published/g_svg_1_Ninh2024_Fig1egikm.jpg)

- **平台和组织**：Visium；小鼠心脏，心肌梗死后 3 天的短轴切片（野生型）
- **图里画了什么**：e、g、i、k 图是两个梗死心脏的组织图，分别按干扰素刺激基因 Ifit1 和 Rsad2 的表达，以及 ISG 总评分着色，并放大显示边界区。m 图把每张切片的 2,000 个高变基因按 Moran's I 排序（y 轴），并标出 Ifit3、Rsad2、Ifit1 和 Irf7 的位置及数值。
- **作者的结论**：在野生型梗死心脏中，干扰素刺激基因属于空间自相关最强的基因，在梗死边界区形成离散的干扰素诱导细胞集落；在 Irf3 缺陷的心脏中，这些基因的排名下降，集落也消失（同一图的 n 图）。
- **作者用的方法**：对每张切片的前 2,000 个高变特征计算 Moran's I 检验统计量（基因按 Moran's I 排序）；Methods 中没有说明计算 Moran's I 所用的软件；论文其他部分用 Sepal 评分做了独立验证
- **和本 skill 脚本的差别**：统计量相同（先按 Moran's I 排序，再画 top 基因的空间图），但只限于 2,000 个高变基因，按单张切片展示而不是跨样本取平均，并且用来确认预先选定的基因集在排序中的位置，而不是从头发现基因。
- **出处**：Ninh et al. Spatially clustered type I interferon responses at injury borderzones. *Nature* **633**, 174–181 (2024). [doi:10.1038/s41586-024-07806-1](https://doi.org/10.1038/s41586-024-07806-1)，Fig. 1e,g,i,k,m，CC BY 4.0。截取并缩小，内容未改动。

#### G2-2 · Erickson et al., *Nature Genetics* 2026，Extended Data Fig. 5a,b

![Erickson et al., Nature Genetics 2026 Extended Data Fig. 5a,b](gallery/published/g_svg_2_Erickson2026_ExtDataFig5ab.jpg)

- **平台和组织**：Stereo-seq；人胚胎面部（受孕后第 6 周；中吻侧、尾侧和吻侧水平的额状面（冠状面）切片）
- **图里画了什么**：a 图中每张 Stereo-seq 切片对应一张散点图，每个点是一个基因，x 轴是它在表达（PCA）图上的 Moran's I，y 轴是它在空间图上的 Moran's I；空间自相关高而转录自相关低的基因用红色标出并列出名称。b 图显示六个选定空间基因（MSX1、PITX1、FOXC1、POSTN、CRABP1、FOXD1）在中吻侧切片上 bin 50 的表达，颜色越深表达越高。
- **作者的结论**：这一比较挑出 396 个基因，其表达与解剖位置相关，而不是与细胞类型相关；这些基因富集转录因子和颅面疾病基因，被解释为面部间充质的位置编码。
- **作者用的方法**：用 Squidpy（v1.2.2）对每张切片分别在空间邻近图和基因表达（PCA）邻近图上计算 Moran's I；每张切片取空间 Moran's I 与表达图 Moran's I 平方根之差最大的前 100 个基因，作为“空间基因”
- **和本 skill 脚本的差别**：同样使用 Squidpy 在空间图上计算 Moran's I，但作者还在表达图上计算 Moran's I，并按两者的差值排序，而不是按跨样本的平均空间 Moran's I 排序。
- **出处**：Erickson et al. Atlas of cell types and regulatory elements underlying human facial diversity. *Nature Genetics* **58**, 2645–2659 (2026). [doi:10.1038/s41588-026-02748-y](https://doi.org/10.1038/s41588-026-02748-y)，Extended Data Fig. 5a,b，CC BY 4.0。截取并缩小，内容未改动。

#### G2-3 · Palla et al., *Nature Methods* 2022，Fig. 4a-c

![Palla et al., Nature Methods 2022 Fig. 4a-c](gallery/published/g_svg_3_Palla2022_Fig4abc.jpg)

- **平台和组织**：Visium；小鼠脑，冠状切片
- **图里画了什么**：同一张 Visium 切片的三张组织图，每个 spot 按一个基因的表达着色（viridis 色条）：Mobp 和 Nrgn 由 Moran's I 选为空间可变基因，Krt18 是 Sepal 方法排名靠前的基因。
- **作者的结论**：这些空间可变基因的表达定位清晰，与解剖学聚类吻合（Mobp 对应纤维束和下丘脑，Nrgn 对应海马锥体细胞层，Krt18 对应侧脑室的一部分），说明空间统计能提供超出聚类标志基因的信息。这是该方法自己的论文。
- **作者用的方法**：a、b 图使用 Squidpy 的 Moran's I 空间自相关；c 图使用 Squidpy 对 Sepal 的重新实现
- **和本 skill 脚本的差别**：做法相同（本 skill 的脚本调用的就是这个 Squidpy 函数），但只展示单张切片，没有跨样本平均 Moran's I；c 图用的是 Sepal，而不是 Moran's I。
- **出处**：Palla et al. Squidpy: a scalable framework for spatial omics analysis. *Nature Methods* **19**, 171–178 (2022). [doi:10.1038/s41592-021-01358-2](https://doi.org/10.1038/s41592-021-01358-2)，Fig. 4a-c，CC BY 4.0。截取并缩小，内容未改动。

<a id="g_hotspot"></a>

## G3 · 热点分析（Getis-Ord Gi*）和热点之间的距离

**脚本**：[`scripts/G_special/hotspot_getis.py`](../scripts/G_special/hotspot_getis.py)

**流程**：P1–P7 可选（先改 `feature_a`、`feature_b`）

**关键代码**

```python
weights = KNN.from_array(adata.obsm["spatial_um"][in_sample], k=10)
gi = G_Local(adata.obs.loc[in_sample, feature].to_numpy(), weights, star=True, permutations=999)
label = np.where(gi.p_sim < 0.05, np.where(gi.Zs > 0, "hot", "cold"), "ns")
sq.pl.spatial_scatter(adata, color=[f"{feature_a}_hotspot", f"{feature_b}_hotspot"], library_key="sample", spatial_key="spatial_um", shape=None)
distance, _ = cKDTree(xy_of_B_hotspots).query(xy_of_A_hot_or_cold)             # A 的热/冷点到最近 B 热点的距离 / distance to nearest B hotspot
distances.boxplot(column=f"distance_to_{feature_b}_hot", by=feature_a)
```

**输出**（都在 `results/` 下）

- `hotspot.png`：两个特征各自的热点（hot）、冷点（cold）和不显著（ns）
- `hotspot_distance.png` / `.csv`：A 的热点和冷点到最近 B 热点的距离

### 示例输出（模拟数据）

![成纤维细胞和肿瘤细胞比例的热点 / 冷点](gallery/example/g_hotspot_P1_hotspot.png)

*`hotspot.png`（P1_lowres_scrna）：成纤维细胞和肿瘤细胞比例的热点 / 冷点*

![成纤维细胞热点、冷点到最近肿瘤热点的距离](gallery/example/g_hotspot_P1_hotspot_distance.png)

*`hotspot_distance.png`（P1_lowres_scrna）：成纤维细胞热点、冷点到最近肿瘤热点的距离*

### 这张图回答什么问题

比例图或打分图是连续的颜色，哪里算「高」全凭眼睛。Gi* 对每个点问：它和周围邻居的值加起来，是不是显著高于（热点）或低于（冷点）全片的平均水平。第一张图把显著的热点和冷点标出来；第二张图量出 A 的热点到最近 B 热点的距离，和 A 的冷点比。文章里用它来下这样的结论：「EMT 热点比上皮样热点更靠近缺氧区」。它的意义是把「两种特征在空间上是否相关」变成可以做统计检验的距离分布。特征可以是细胞比例、基因集得分、CNV 得分等任何每个点一个数值的量。

### 已发表文章里的对应图

#### G3-1 · Withnell & Secrier, *Genome Biology* 2024，Fig. 2

![Withnell & Secrier, Genome Biology 2024 Fig. 2](gallery/published/g_hotspot_1_Withnell2024_Fig2.jpg)

- **平台和组织**：10x Visium；人乳腺癌（12 张切片）
- **图里画了什么**：a 图在一张 Visium H&E 切片上叠加肿瘤 spot，以及增殖、上皮（EPI）、EMT、缺氧和血管生成评分的显著热点，并放大显示 EMT、缺氧和血管生成热点重叠的位置。b 图是箱线图，给出血管生成热点（左）和缺氧热点（右）到 EMT 热点、EPI 热点、增殖热点和肿瘤 spot 平均值的距离，合并 12 张切片；c、e、f 图汇总同类距离比较，其中包括到肿瘤周边的距离（d 图）。
- **作者的结论**：EMT 热点与缺氧和血管生成热点的距离，显著小于上皮热点、增殖热点或一般肿瘤 spot 与它们的距离；增殖热点则更靠近上皮热点。EMT 热点也比上皮热点更靠近肿瘤周边（e、f 图）。
- **作者用的方法**：SpottedPy：在肿瘤 spot 内，对每个 spot 的特征/细胞状态评分计算 Getis-Ord Gi*（PySAL 实现；10 个邻近 spot，p < 0.05），再计算一个热点中每个 spot 到另一个热点最近 spot 的最短路径距离；在各切片之间对距离分布做统计比较。
- **和本 skill 脚本的差别**：做法相同（本 skill 的脚本遵循的就是这个方法：每张切片计算 Getis-Ord Gi* 热点，再算到最近热点的距离，并画箱线图）。
- **出处**：Withnell & Secrier. SpottedPy quantifies relationships between spatial transcriptomic hotspots and uncovers environmental cues of epithelial-mesenchymal plasticity in breast cancer. *Genome Biology* **25**, 289 (2024). [doi:10.1186/s13059-024-03428-y](https://doi.org/10.1186/s13059-024-03428-y)，Fig. 2，CC BY 4.0。整张图，仅缩小。

#### G3-2 · Miyoshi et al., *Nature Genetics* 2024，Fig. 7d,e

![Miyoshi et al., Nature Genetics 2024 Fig. 7d,e](gallery/published/g_hotspot_2_Miyoshi2024_Fig7de.png)

- **平台和组织**：10x Visium（同一切片上同时做 Amylo-Glo 和 OC 淀粉样蛋白免疫荧光）；人死后前额叶皮层（对照、早期 AD、晚期 AD、唐氏综合征 AD）和 5xFAD 小鼠脑（4-12 个月）
- **图里画了什么**：Visium 切片的小图矩阵，每个 spot 按其淀粉样蛋白热点评分（Gi*）着色，OC 纤维和 Amylo-Glo 斑块分开显示；灰色 spot 不是热点。人类皮层（d 图）的行是诊断分组，5xFAD 小鼠（e 图）的行是 4、6、8 和 12 个月龄。
- **作者的结论**：在两个物种中，都能直接在转录组切片上定位淀粉样蛋白热点（人类的淀粉样蛋白负荷随斑块分期增加，5xFAD 小鼠则随年龄增加）；随后用这个热点统计量定义斑块相关和纤维相关的基因特征。
- **作者用的方法**：用 R 包 Voyager（v1.0.10）对每个 Visium 样本中每个 spot 的淀粉样蛋白面积评分（Amylo-Glo 标记的致密斑块和 OC 标记的弥散纤维）计算 Getis-Ord Gi*；再用 monocle3 的 GLM 找出与该热点统计量相关的基因。
- **和本 skill 脚本的差别**：统计量相同（Getis-Ord Gi*），但在 R 中用 Voyager 运行，输入是由影像得到的每个 spot 的淀粉样蛋白负荷，并以连续的热点评分展示，没有热点到热点的距离这一步。
- **出处**：Miyoshi et al. Spatial and single-nucleus transcriptomic analysis of genetic and sporadic forms of Alzheimer’s disease. *Nature Genetics* **56**, 2704–2717 (2024). [doi:10.1038/s41588-024-01961-x](https://doi.org/10.1038/s41588-024-01961-x)，Fig. 7d,e，CC BY 4.0。截取并缩小，内容未改动。

#### G3-3 · Saarenpää et al., *Nature Biotechnology* 2024，Fig. 3b,c

![Saarenpää et al., Nature Biotechnology 2024 Fig. 3b,c](gallery/published/g_hotspot_3_Saarenpaa2024_Fig3bc.jpg)

- **平台和组织**：空间宏转录组（SmT）多模态捕获芯片，55 um spot（16S/18S/ITS/poly-d(T) 探针；类 Visium 的条形码芯片）；户外生长的拟南芥叶片
- **图里画了什么**：b 图显示两张叶片切片上每个捕获 spot 的独特细菌或真菌分类单元数。c 图是对应的热点图：局部 G 统计量显著的网格按 G 值着色，红色为热点，蓝色为冷点，不显著的网格为灰色。
- **作者的结论**：细菌和真菌在叶片上不是均匀分布的，而是集中在统计上显著的热点中，其中一些热点在两个界之间共享；共享热点的比例与界间相互作用的比例一致。
- **作者用的方法**：用 R 包 spdep（v1.1.11）的 localG 计算 Getis-Ord G 统计量，输入是 2 x 2 网格化的计数矩阵，为最丰富的 50 个细菌（16S）或真菌（ITS）属的 reads 之和；p 值用 p.adjustSP 校正（BH-FDR）；用 tmap 作图。
- **和本 skill 脚本的差别**：统计量相同（局部 Getis-Ord G），但在 R 中用 spdep::localG 计算，输入是网格化的微生物 reads 计数，而不是细胞类型或基因集评分；后续是计算热点重叠百分比，而不是最近热点距离。
- **出处**：Saarenpää et al. Spatial metatranscriptomics resolves host–bacteria–fungi interactomes. *Nature Biotechnology* **42**, 1384–1393 (2024). [doi:10.1038/s41587-023-01979-2](https://doi.org/10.1038/s41587-023-01979-2)，Fig. 3b,c，CC BY 4.0。截取并缩小，内容未改动。

<a id="g_nmf"></a>

## G4 · NMF 表达程序

**脚本**：[`scripts/G_special/nmf_programs.py`](../scripts/G_special/nmf_programs.py)

**流程**：P1–P4

**关键代码**

```python
nmf = NMF(n_components=10, init="nndsvda", max_iter=500, random_state=cfg["seed"]).fit(fit_cells.X)   # log 标准化值，非负 / log-normalised, non-negative
usage = nmf.transform(expr.X); loadings = nmf.components_
top_genes = pd.DataFrame({p: loadings.loc[p].nlargest(20).index for p in programs})
sq.pl.spatial_scatter(adata, color=programs, library_key="sample", spatial_key="spatial_um", shape=None, cmap="magma")
sc.pl.matrixplot(adata, programs, groupby="niche", standard_scale="var", cmap="Reds")
```

**输出**（都在 `results/` 下）

- `spatial_nmf.png`：每个程序的空间分布
- `nmf_top_genes.csv`：每个程序权重最高的 20 个基因
- `nmf_by_niche.png`：各 niche 的程序使用量

### 示例输出（模拟数据）

![10 个 NMF 程序的空间分布（两个样本）](gallery/example/g_nmf_P1_spatial_nmf.png)

*`spatial_nmf.png`（P1_lowres_scrna）：10 个 NMF 程序的空间分布（两个样本）*

![各 niche 的程序使用量](gallery/example/g_nmf_P1_nmf_by_niche.png)

*`nmf_by_niche.png`（P1_lowres_scrna）：各 niche 的程序使用量*

### 这张图回答什么问题

聚类把每个 spot 硬性归到一类，但一个 spot 里可以同时有几种细胞、几种状态在活动。NMF 把表达矩阵拆成若干个「程序」：每个程序是一组一起变化的基因，每个 spot 对每个程序有一个使用量。读图分两步：先看每个程序在切片上亮在哪里，再去 `nmf_top_genes.csv` 看它由哪些基因驱动，据此给程序命名（比如「纤维化」「缺氧」「干扰素应答」）。`nmf_by_niche.png` 把程序和 niche 联系起来，说明每个微环境里哪些功能程序活跃。它适合用来发现跨细胞类型的功能状态和连续变化的梯度。

### 已发表文章里的对应图

#### G4-1 · Franzén et al., *Nature Genetics* 2024，Fig. 2a,b,d

![Franzén et al., Nature Genetics 2024 Fig. 2a,b,d](gallery/published/g_nmf_1_Franzen2024_Fig2abd.jpg)

- **平台和组织**：Visium；人肺，特发性肺纤维化和健康对照的切除标本
- **图里画了什么**：a 图是 11 个疾病相关因子的热图，显示每个因子前 5 个基因的标准化基因权重，旁边的堆叠柱状图显示因子活性最高的 spot 在对照和 IPF 各组织分级中的分布。b 图显示纤维化、蜂窝状和肺泡区域的 H&E 裁剪图，以及按因子活性（F4、F14、F5、F21、F9）着色的 spot 图，还有一张点图，给出各组织学注释区域的平均活性和活跃 spot 的百分比；d 图按基因权重列出因子 F14 的前 100 个基因。
- **作者的结论**：11 个 NMF 因子在 IPF 组织中占比偏高，并对应不同的病理改变：F4 和 F14 对应致密纤维化，F5 和 F21 对应蜂窝结构，F9 对应重塑较轻的肺泡区域。F14 由胶原和 KRT7、KRT8 等角蛋白共同驱动，标记成纤维细胞灶 niche，也是论文后面重点剖析的对象。
- **作者用的方法**：用 STUtility 的 RunNMF（NNLM 后端）对 Visium 表达数据做 NMF，分解为 30 个因子，对人的样本联合计算
- **和本 skill 脚本的差别**：思路相同（对 spot 表达做 NMF，画因子活性的空间图、top 基因和各注释区域的活性），但是在 R 中用 STUtility/NNLM 分解为 30 个因子，而不是对 log 标准化数据用 sklearn NMF。
- **出处**：Franzén et al. Mapping spatially resolved transcriptomes in human and mouse pulmonary fibrosis. *Nature Genetics* **56**, 1725–1736 (2024). [doi:10.1038/s41588-024-01819-2](https://doi.org/10.1038/s41588-024-01819-2)，Fig. 2a,b,d，CC BY 4.0。截取并缩小；e、f 图和 c 的图号已涂白。

#### G4-2 · Das et al., *Nature* 2025，Extended Data Fig. 2g

![Das et al., Nature 2025 Extended Data Fig. 2g](gallery/published/g_nmf_2_Das2025_ExtDataFig2g.jpg)

- **平台和组织**：Visium；小鼠小肠（Swiss roll），标准饮食与 LXR 激动剂 GW3965 饮食，损伤前（0 d.p.i.）
- **图里画了什么**：左侧：两个 Swiss roll 小肠的 H&E 图像，以及对应的 Visium spot 图，三个 NMF 程序分别叠加为红、绿、蓝三个通道。右侧：每个程序前 20 个基因的基因权重热图，注释为免疫/上皮、肌肉和肠上皮细胞。
- **作者的结论**：三个程序分别对应富含免疫细胞的斑块、肌肉和上皮，在标准饮食和 LXR 激动剂饮食的小鼠中，它们的空间分布看起来相似。作者据此认为，LXR 激活在稳态下不会明显改变组织组成。
- **作者用的方法**：用 Python 包 cNMF 对 Visium 数据做非负矩阵分解（展示三个程序）
- **和本 skill 脚本的差别**：使用共识 NMF（cNMF），并把三个程序叠加成每张切片一幅 RGB 合成图；本 skill 的脚本则是运行一次 sklearn NMF，每个程序一张 magma 配色的图，另有一张按 niche 汇总的矩阵图。
- **出处**：Das et al. Liver X receptor unlinks intestinal regeneration and tumorigenesis. *Nature* **637**, 1198–1206 (2025). [doi:10.1038/s41586-024-08247-6](https://doi.org/10.1038/s41586-024-08247-6)，Extended Data Fig. 2g，CC BY 4.0。截取并缩小，内容未改动。

#### G4-3 · Townes & Engelhardt, *Nature Methods* 2023，Fig. 6a,b

![Townes & Engelhardt, Nature Methods 2023 Fig. 6a,b](gallery/published/g_nmf_3_Townes2023_Fig6ab.jpg)

- **平台和组织**：Visium；小鼠脑，前部矢状切片
- **图里画了什么**：a 图是十张组织图，每个空间因子一张，每个 spot 按该因子后验均值的平方根着色（蓝色低，红色高）。b 图用同样的排布显示每个因子载荷最高的基因的表达（Igkc、Cck、Gpr88、Plp1、Gng4、Nptxr、S100a5、Hs3st2、Gad1、Ttr）。
- **作者的结论**：大多数空间因子对应可辨认的脑区，如大脑皮层、胼胝体和脉络丛，每个因子的 top 基因也重现了该因子的空间模式。这支持作者的说法：非负因子能对组织给出可解释的、基于部件的描述。
- **作者用的方法**：NSFH（nonnegative spatial factorization hybrid，非负空间因子分解混合模型：高斯过程空间因子加非空间因子，直接拟合计数），共 20 个成分，10 个空间因子和 10 个非空间因子；这是该方法自己的论文
- **和本 skill 脚本的差别**：NSF 对原始计数建模，并给因子加上空间高斯过程先验，所以因子在空间上是平滑的；本 skill 的脚本则对 log 标准化表达直接运行普通 sklearn NMF，不使用坐标（论文中的非空间 PNMF 基线更接近）。
- **出处**：Townes & Engelhardt. Nonnegative spatial factorization applied to spatial genomics. *Nature Methods* **20**, 229–238 (2023). [doi:10.1038/s41592-022-01687-w](https://doi.org/10.1038/s41592-022-01687-w)，Fig. 6a,b，CC BY 4.0。截取并缩小，内容未改动。

<a id="g_subtype"></a>

## G5 · 按微环境给一类细胞分空间亚型

**脚本**：[`scripts/G_special/nmf_subtype.py`](../scripts/G_special/nmf_subtype.py)

**流程**：P3–P7 可选（先改 `target_cell_type`）

**关键代码**

```python
target = adata[adata.obs["cell_type"] == target_cell_type].copy()
composition = pd.DataFrame(target.obsm["nhood_composition"], index=target.obs_names)       # 来自 niche_composition.py / from niche_composition.py
target.obsm["X_nhood_nmf"] = NMF(n_components=5, init="nndsvda", max_iter=500).fit_transform(composition)
sc.pp.neighbors(target, use_rep="X_nhood_nmf"); sc.tl.leiden(target, resolution=0.3, key_added="spatial_subtype")
composition.groupby(target.obs["spatial_subtype"]).mean().plot(kind="bar", stacked=True)
sc.tl.rank_genes_groups(target, groupby="spatial_subtype", method="wilcoxon")
sq.pl.spatial_scatter(target, color="spatial_subtype", library_key="sample", spatial_key="spatial_um", shape=None)
```

**输出**（都在 `results/` 下）

- `subtype_nhood.png`：每个亚型周围的细胞组成
- `spatial_subtype.png`：亚型的空间分布
- `subtype_markers.csv`：亚型之间的差异基因
- `subtype_by_condition.csv`：各分组中亚型的占比

### 示例输出（模拟数据）

![成纤维细胞各空间亚型周围的细胞组成。模拟数据细胞少，默认参数分出了 15 个亚型；真实数据要根据这张图调 `n_components` 和 `subtype_resolution`](gallery/example/g_subtype_P5_subtype_nhood.png)

*`subtype_nhood.png`（P5_imaging_scrna）：成纤维细胞各空间亚型周围的细胞组成。模拟数据细胞少，默认参数分出了 15 个亚型；真实数据要根据这张图调 `n_components` 和 `subtype_resolution`*

![成纤维细胞空间亚型的分布](gallery/example/g_subtype_P5_spatial_subtype.png)

*`spatial_subtype.png`（P5_imaging_scrna）：成纤维细胞空间亚型的分布*

### 这张图回答什么问题

同一类细胞（比如成纤维细胞）在肿瘤旁边和在血管旁边，周围的邻居完全不同。这一步只取目标细胞，按「周围有哪些细胞」把它们分成几个空间亚型，再看亚型之间表达上有没有差别。堆叠柱状图告诉你每个亚型的邻居由什么组成，据此命名（「肿瘤邻近型」「免疫邻近型」）；切片图看它们各在哪里；差异基因表回答位置不同是否带来功能不同。文章里用这种分析说明细胞状态受微环境塑造，比如 CAF 的空间亚型。发表的文章做法不一（按邻居表达聚类、按是否邻近某类细胞二分），严格用邻域组成做 NMF 的开放许可例子很少，下面三张图是最接近的。

### 已发表文章里的对应图

#### G5-1 · Fu et al., *Genome Biology* 2024，Fig. 6a-c

![Fu et al., Genome Biology 2024 Fig. 6a-c](gallery/published/g_subtype_1_Fu2024_Fig6abc.png)

- **平台和组织**：scRNA-seq 借助 10x Visium 参考在空间中定位（scHolography 重建）；人包皮皮肤（真皮成纤维细胞谱系细胞）
- **图里画了什么**：a 图：皮肤的三维重建，左边真皮细胞显示为一种类型，右边拆分为四个空间邻域 Dermal_1-4。b 图：与四个真皮组相关的细胞类型组成的堆叠柱状图（基底层、基底上层、内皮、免疫、真皮各组自身等）。c 图：热图，显示各组前 10 个差异表达基因，基于邻居表达加和计算。
- **作者的结论**：只用表达聚类无法这样区分的真皮细胞，被拆成四个由空间定义的组，它们的邻居和转录组各不相同，作者把它们鉴定为乳头层成纤维细胞、网状层成纤维细胞、血管/周细胞相关的真皮细胞和周细胞。
- **作者用的方法**：scHolography 的 findSpatialNeighborhood：对每个真皮细胞，把其推断出的空间邻居（稳定匹配邻居，SMN）的 scRNA-seq 计数相加，用 SCTransform 标准化，PCA 降维，再做 K-means 聚类，cluster 数按轮廓系数选择；每个邻域的标记基因用 Seurat 的 FindAllMarkers 得到。
- **和本 skill 脚本的差别**：对每个细胞邻居的表达加和结果做 K-means 聚类，位置由 scRNA-seq 加 Visium 推断得到；而本 skill 的脚本对实测的邻居细胞类型组成做 NMF。这也是该方法自己的论文。
- **出处**：Fu et al. scHolography: a computational method for single-cell spatial neighborhood reconstruction and analysis. *Genome Biology* **25**, 164 (2024). [doi:10.1186/s13059-024-03299-3](https://doi.org/10.1186/s13059-024-03299-3)，Fig. 6a-c，CC BY 4.0。截取并缩小，内容未改动。

#### G5-2 · McGregor et al., *Nature* 2026，Fig. 4b

![McGregor et al., Nature 2026 Fig. 4b](gallery/published/g_subtype_2_McGregor2026_Fig4b.png)

- **平台和组织**：Xenium；人克罗恩病瘘管肠组织（53 张切片）
- **图里画了什么**：仅限于一种细胞类型（FAS 成纤维细胞）的热图。行为 FAS 细胞旁边出现的细胞类型（神经元、上皮、内皮、T 细胞、巨噬细胞、中性粒细胞、B 细胞、浆细胞、肌层及其他），列为 26 个基因；颜色为该基因在具有该邻居的 FAS 细胞中的相对表达。
- **作者的结论**：FAS 成纤维细胞会根据紧邻的细胞调整自己的表达程序：靠近上皮时 WNT5A、WNT5B、NRG1 和 F3 升高，类似支持隐窝的 telocyte，提示它们支持瘘道的局灶再上皮化；靠近 B 细胞的表达更多 CXCL13，靠近中性粒细胞的表达更多 CXCL1 和 CXCL2。
- **作者用的方法**：按图注：把瘘管相关基质（FAS）细胞的表达聚合，并根据每个 FAS 细胞局部空间邻域中存在的其他细胞类型进行缩放。此图具体的分组步骤，在我找到的文本中没有说明（论文的共定位分析是对每个细胞取其 30 个最近空间邻居）。
- **和本 skill 脚本的差别**：成纤维细胞按一次一种邻近细胞类型来分组，只展示基因表达热图；没有对组成矩阵做 NMF，没有离散的亚型标签，也没有亚型图。
- **出处**：McGregor et al. Spatial fibroblast niches define Crohn’s fistulae. *Nature* **649**, 703–712 (2026). [doi:10.1038/s41586-025-09744-y](https://doi.org/10.1038/s41586-025-09744-y)，Fig. 4b，CC BY 4.0。截取并缩小，内容未改动。

#### G5-3 · Klughammer et al., *Nature Medicine* 2024，Fig. 6d-f

![Klughammer et al., Nature Medicine 2024 Fig. 6d-f](gallery/published/g_subtype_3_Klughammer2024_Fig6def.png)

- **平台和组织**：MERFISH（基于细胞分割）；人转移性乳腺癌活检
- **图里画了什么**：d 图：每个活检中仅恶性细胞的空间散点图，与 T/NK 细胞同处一个 bin 的细胞为蓝色，否则为橙色，活检按 T/NK 含量由高到低排列。e 图：二值热图，标出每个活检中哪些基因属于 T/NK 附近或 T/NK 远处恶性细胞中上调最多的前 10 个基因。f 图：合并比较的火山图。上方面板残留的标签在裁剪时被抹掉了。
- **作者的结论**：无论总体浸润程度如何，含 T/NK 的 bin 都成斑片状分布。靠近 T/NK 细胞的恶性细胞表达更多 MHC I 类和 II 类基因以及 luminal 角蛋白，而远离 T/NK 细胞的恶性细胞上调 SOX4，因此在同一个活检中，与免疫细胞接触和回避免疫的恶性细胞并存。
- **作者用的方法**：把组织划分为 100 x 100 微米的 bin；每个恶性细胞按其所在 bin 中是否至少含有一个 T/NK 细胞来标记；对两组做差异表达，分别按每个活检和合并后计算（双侧 Wilcoxon 检验，Benjamini-Hochberg 校正）。
- **和本 skill 脚本的差别**：用二分组规则（细胞所在 100 微米 bin 中有或没有 T/NK 细胞）代替对完整邻居组成矩阵做 NMF，也没有绘制邻居组成的柱状图。
- **出处**：Klughammer et al. A multi-modal single-cell and spatial expression map of metastatic breast cancer biopsies across clinicopathological features. *Nature Medicine* **30**, 3236–3249 (2024). [doi:10.1038/s41591-024-03215-z](https://doi.org/10.1038/s41591-024-03215-z)，Fig. 6d-f，CC BY 4.0。截取并缩小；上方 c 图残留的标签已涂白。

<a id="g_tendency"></a>

## G6 · 空间趋势：随离边界的距离如何变化

**脚本**：[`scripts/G_special/spatial_tendency_soapy.py`](../scripts/G_special/spatial_tendency_soapy.py)

**流程**：可选，单样本运行，需要单独的 `soapy` 环境

**关键代码**

```python
mask = sp.tl.get_mask_from_domain(adata, clusters="niche_1", KSize=35, cluster_key="niche")   # 中心区域，比如肿瘤核心 / centre region, e.g. tumour core
spearman = sp.tl.spearman_correlation(adata, mask, radius=1000, num=5)                        # 基因表达 ~ 到边界的距离 / expression ~ distance to boundary
sp.tl.spatial_tendency(adata, mask, radius=1000, location="out", frac=5)
sp.tl.gene_cluster(adata=adata, k=8, range_min=0.03, fdr=True, pvalue=0.05)
sp.pl.show_curves_cluster(adata)
```

**输出**（都在 `results/` 下）

- `tendency_mask.png`：中心区域的掩膜
- `tendency_spearman.csv`：每个基因和距离的 Spearman 相关
- `tendency_gene_clusters.png`：按变化曲线聚类后的基因趋势

### 示例输出（模拟数据）

这一步需要单独的 `soapy` 环境，本 skill 还没有在本机实测过（见 README 的测试一节），所以这里没有示例输出。

### 这张图回答什么问题

很多生物学问题是关于「离某个结构多远」的：从肿瘤边界往外，免疫细胞怎么变；离纤维化灶越远，哪些基因升高。这一步先圈出中心区域，算出每个 spot 到区域边界的距离，再看每个基因（或细胞比例）随距离的变化曲线，并把曲线形状相似的基因归成一类。读图时横轴是距离，纵轴是表达：单调下降的基因是区域自身或紧邻它的特征，在某个距离出现峰值的基因提示那里有一圈特殊的过渡带。文章里用它来定义「侵袭前沿」「边界区」这样的空间分带，并找出各带的特征基因。

### 已发表文章里的对应图

#### G6-1 · Wu et al., *Cell Research* 2023，Fig. 3e-g

![Wu et al., Cell Research 2023 Fig. 3e-g](gallery/published/g_tendency_1_Wu2023_Fig3efg.png)

- **平台和组织**：Stereo-seq（bin50，25 um 伪 spot）；人原发性肝癌（HCC/ICC）肿瘤边缘，16 位患者
- **图里画了什么**：折线图带误差线，沿八个距离带排列，从远端肿瘤经过边界到远端癌旁组织。e 图是免疫检查点基因的表达，f 图是癌症 hallmark 的 GSVA 评分，g 图是代谢通路的 GSVA 评分；每条彩色线是一个基因或通路，星号标记各层之间的显著差异。
- **作者的结论**：检查点基因以及缺氧、血管生成和 EMT 特征在肿瘤侧第一个 250-um 层达到峰值，代谢程序则在边界两侧急剧切换；作者因此把以边界为中心、宽 500 um 的区域定义为侵袭区，认为它是一个独立的、局部免疫抑制的区室。
- **作者用的方法**：作者自己的扫描与数字化模型（SDM）：描出肿瘤边界，在肿瘤侧和癌旁侧各生成平行的 250-um 层（另加距离 >= 2 mm 的远端区域），每层分成 100 个小块，对每层的基因表达（CPM）以及 GSVA hallmark/代谢评分取平均；各层之间用 Student's t 检验比较。
- **和本 skill 脚本的差别**：在边界两侧使用固定的 250-um 层，对每层取平均并做 t 检验；而不是用连续的 spot 到边界距离，配合多项式/LOESS 拟合、逐基因 Spearman 相关和趋势聚类。
- **出处**：Wu et al. An invasive zone in human liver cancer identified by Stereo-seq promotes hepatocyte–tumor cell crosstalk, local immunosuppression and tumor progression. *Cell Research* **33**, 585–603 (2023). [doi:10.1038/s41422-023-00831-1](https://doi.org/10.1038/s41422-023-00831-1)，Fig. 3e-g，CC BY 4.0。截取并缩小，内容未改动。

#### G6-2 · Franzén et al., *Nature Genetics* 2024，Fig. 3c,d

![Franzén et al., Nature Genetics 2024 Fig. 3c,d](gallery/published/g_tendency_2_Franzen2024_Fig3cd.png)

- **平台和组织**：10x Visium；人特发性肺纤维化肺组织
- **图里画了什么**：c 图显示六张切片的 spot 按到 niche 区域的径向距离着色，以及推断的细胞类型密度随到 niche 边界距离变化的平滑曲线（负距离、带阴影的部分在 niche 内部）。d 图列出与距离负相关最强和正相关最强的各 20 个基因，每个基因带一个相关系数色块，以及 0-500 um 范围内表达与距离的小拟合曲线。
- **作者的结论**：AT2 和过渡型 AT2 细胞在异常基底样 niche 外侧紧邻处最丰富，其中过渡型 AT2 的峰值离 niche 更近，这符合 AT2、过渡型、基底样的空间轨迹；基质重塑和纤维化基因随着远离 niche 而下降，肺泡和免疫球蛋白基因则上升。
- **作者用的方法**：用 semla::RadialDistance 计算每个 spot 到 F14hi C0（异常基底样 niche）区域边界的径向距离；对 1,000 个最高变基因计算距离（0-500 um）与表达的 Pearson 相关（BH 校正），对反卷积得到的细胞类型密度也做同样的计算；曲线用 GAM 平滑（ggplot2 geom_smooth，y ~ s(x, bs = 'cs')）。
- **和本 skill 脚本的差别**：逻辑几乎相同（区域掩膜、spot 到边界的距离、平滑的表达-距离拟合、逐基因相关），但是在 R 中用 semla 完成，用 Pearson 而不是 Spearman，用 GAM 而不是多项式/LOESS，并且按相关系数给基因排名，而不是按趋势对基因聚类。
- **出处**：Franzén et al. Mapping spatially resolved transcriptomes in human and mouse pulmonary fibrosis. *Nature Genetics* **56**, 1725–1736 (2024). [doi:10.1038/s41588-024-01819-2](https://doi.org/10.1038/s41588-024-01819-2)，Fig. 3c,d，CC BY 4.0。截取并缩小；相邻 e 图的一角已涂白。

#### G6-3 · McGregor et al., *Nature* 2026，Fig. 1e,f

![McGregor et al., Nature 2026 Fig. 1e,f](gallery/published/g_tendency_3_McGregor2026_Fig1ef.png)

- **平台和组织**：10x Xenium；克罗恩病队列的人肠瘘组织（13 张切片，均有清晰可辨的瘘管）
- **图里画了什么**：e 图是一张 Xenium 切片，每个细胞按到已标注瘘管边缘的距离（um）着色。f 图画出五种瘘管相关基质（FAS）细胞亚型的密度随到瘘管边缘距离变化的曲线，是 13 个瘘管的平均值，阴影带是各切片间的 s.e.m.。
- **作者的结论**：FAS 亚型按一致的同心带排列：病变邻近细胞和增殖细胞位于管腔一侧，活动性病变核心细胞紧接其下，纤维化外带细胞位于更深的基质中；这些梯度在各瘘管之间可重复。
- **作者用的方法**：在 Xenium Explorer 中手工标注瘘管边缘，并转换成 sf 多边形；用 sf::st_distance 计算每个细胞质心到最近多边形边缘的距离；对每个供体，用 R 的 density() 计算各细胞类型沿距离的核密度，以均值 +/- s.e.m. 作图；随距离变化的基因用负二项 GAM 检验（见 Extended Data Fig. 5h-j）。
- **和本 skill 脚本的差别**：这里是单细胞（Xenium）到手工绘制边界的距离，用细胞类型丰度的核密度曲线汇总（基因用 GAM），而不是 spot 水平的多项式/LOESS 拟合加 Spearman 相关和趋势聚类。
- **出处**：McGregor et al. Spatial fibroblast niches define Crohn’s fistulae. *Nature* **649**, 703–712 (2026). [doi:10.1038/s41586-025-09744-y](https://doi.org/10.1038/s41586-025-09744-y)，Fig. 1e,f，CC BY 4.0。截取并缩小；c、d 图的色标已涂白。
