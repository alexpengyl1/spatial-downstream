# Code-to-figure gallery

[中文版](figure_gallery.zh-CN.md) · back to the [README](../README.md)

This page matches every analysis in the skill to figures in published papers. Each section answers four questions:

1. which script and which lines of code draw this kind of figure;
2. what the script's output looks like (figures actually produced from the repository's simulated data);
3. what biological question the figure answers and how to read it;
4. what the same kind of figure looks like in high-impact papers, what the authors concluded from it, and how their method differs from the script.

## How to use this page

- **Choosing an analysis**: decide what question you want to answer, find the matching figure in the overview table, and run the script in that row.
- **Reading results**: after running a script, put your figure next to the published ones; the paragraph 'What the figure answers' says where to look.
- **Writing**: each published panel lists the authors' method and how it differs from the script, which helps when writing Methods and legends.

## Where the images come from

- **Example outputs** come from the simulated data written by `tests/make_test_data.py` (five cell types: tumour in the centre, a ring of fibroblasts, macrophages outside, T cells and endothelial cells scattered at random; a few hundred to two thousand points per section). They show what each plot looks like, not how complex real data are. COMMOT, CNV and spatial trend have no example figure; each section says why.
- **Published panels** are all cropped from articles published under CC BY 4.0. The full source, figure number and any modification are given under each panel and collected in [`gallery/SOURCES.tsv`](gallery/SOURCES.tsv). Copyright stays with the original authors; the panels are used under CC BY 4.0 and are **not covered by this repository's MIT licence**. Keep the attribution when reusing them.
- 'What it shows' and 'What the authors concluded' are paraphrases; check the original article before citing.
- Some well-matched papers (the myocardial infarction atlas, Kuppe et al., *Nature* 2022; spatial CAF subtypes, Liu et al., *Cancer Cell* 2025; the cell2location, RCTD and CellCharter method papers) are not CC BY, so their figures cannot be placed in the repository and are not included.

## Overview

| No. | Analysis | Script | Main output figures | Published examples |
|---|---|---|---|---|
| [B](#b_cluster) | QC, clustering, and clusters on the tissue | `preprocess_rna.py`<br>`preprocess_protein.py` | `umap_leiden.png`, `spatial_leiden.png` | Chen et al., *Cell* 2022<br>Fawkner-Corbett et al., *Cell* 2021<br>Hunter et al., *Nature Communications* 2021 |
| [C1](#c_deconv) | Deconvolution: where each cell type sits | `export_for_rctd.py`<br>`run_rctd.Rmd`<br>`import_rctd.py`<br>`run_cell2location.py` | `rctd_props.png` | Madissoon et al., *Nature Genetics* 2023<br>Arutyunyan et al., *Nature* 2023<br>Marečková et al., *Nature Genetics* 2024 |
| [C2](#c_celltype) | Cell-type map on single-cell-resolution platforms | `label_transfer.py`<br>`marker_annotation.py` | `spatial_cell_type.png`, `marker_scores.png` | Zhang et al., *Nature* 2023<br>Chen et al., *Cell* 2023<br>Vannan et al., *Nature Genetics* 2025 |
| [D1](#d_domain) | Spatial domains | `domain_cellcharter.py`<br>`domain_banksy.Rmd` | `spatial_domain.png` | Singhal et al., *Nature Genetics* 2024<br>Cranley et al., *Nature* 2026<br>Kastriti et al., *Nature Genetics* 2026 |
| [D2](#d_niche) | Cell niches / cellular neighbourhoods (CN, RCN) | `niche_composition.py` | `niche_composition_heatmap.png`, `spatial_niche.png`, `niche_by_sample.png` | Hickey et al., *Nature* 2023<br>Karimi et al., *Nature* 2023<br>Vannan et al., *Nature Genetics* 2025 |
| [E1](#e_misty) | Cell-type colocalisation (MISTy) | `misty_colocalization.py` | `misty_juxta_mean.png` | Liu et al., *Nature Communications* 2026<br>Franzén et al., *Nature Genetics* 2024<br>Kanemaru et al., *Nature* 2023 |
| [E2](#e_nhood) | Neighbourhood enrichment and co-occurrence | `nhood_enrichment.py` | `nhood_enrichment_mean.png`, `co_occurrence_S1.png` | Karimi et al., *Nature* 2023<br>Sankowski et al., *Nature Medicine* 2024<br>Palla et al., *Nature Methods* 2022 |
| [E3](#e_diffnhood) | Neighbourhood differences between two groups | `diff_nhood.py` | `diff_nhood.png` | Sorin et al., *Nature* 2023<br>Jiang et al., *Immunity* 2022<br>Aung et al., *Nature Genetics* 2025 |
| [F1](#f_liana) | Spatially constrained ligand–receptor co-expression (LIANA+) | `lr_spatial_liana.py` | `lr_local_top.png` | Dimitrov et al., *Nature Cell Biology* 2024<br>Gu et al., *Nature* 2024<br>Quintana et al., *Nature Communications* 2022 |
| [F2](#f_ligrec) | Ligand–receptor dot plot within the neighbourhood of a target cell type | `ligrec_neighborhood.py` | `ligrec_Macrophage.png` | Cranley et al., *Nature* 2026<br>Marečková et al., *Nature Genetics* 2024<br>Gu et al., *Nature* 2024 |
| [F3](#f_commot) | Direction of signalling (COMMOT) | `commot_flow.py` | `commot_<pathway>.png` | Cang et al., *Nature Methods* 2023<br>Erickson et al., *Nature Genetics* 2026<br>Kats et al., *Nature Communications* 2024 |
| [G1](#g_cnv) | Spatial CNV: tumour versus normal regions and clone distribution | `cnv_infercnvpy.py` | `cnv_heatmap.png`, `spatial_cnv.png` | Erickson et al., *Nature* 2022<br>Hu et al., *Nature Genetics* 2024<br>Russell et al., *Nature* 2024 |
| [G2](#g_svg) | Spatially variable genes (Moran's I) | `svg_moran.py` | `svg_top.png` | Ninh et al., *Nature* 2024<br>Erickson et al., *Nature Genetics* 2026<br>Palla et al., *Nature Methods* 2022 |
| [G3](#g_hotspot) | Hotspots (Getis-Ord Gi*) and distances between hotspots | `hotspot_getis.py` | `hotspot.png`, `hotspot_distance.png` | Withnell & Secrier, *Genome Biology* 2024<br>Miyoshi et al., *Nature Genetics* 2024<br>Saarenpää et al., *Nature Biotechnology* 2024 |
| [G4](#g_nmf) | NMF expression programs | `nmf_programs.py` | `spatial_nmf.png`, `nmf_by_niche.png` | Franzén et al., *Nature Genetics* 2024<br>Das et al., *Nature* 2025<br>Townes & Engelhardt, *Nature Methods* 2023 |
| [G5](#g_subtype) | Spatial subtypes of one cell type by microenvironment | `nmf_subtype.py` | `subtype_nhood.png`, `spatial_subtype.png` | Fu et al., *Genome Biology* 2024<br>McGregor et al., *Nature* 2026<br>Klughammer et al., *Nature Medicine* 2024 |
| [G6](#g_tendency) | Spatial trend: change with distance from a boundary | `spatial_tendency_soapy.py` | `tendency_gene_clusters.png` | Wu et al., *Cell Research* 2023<br>Franzén et al., *Nature Genetics* 2024<br>McGregor et al., *Nature* 2026 |

<a id="b_cluster"></a>

## B · QC, clustering, and clusters on the tissue

**Scripts**: [`scripts/B_preprocess/preprocess_rna.py`](../scripts/B_preprocess/preprocess_rna.py), [`scripts/B_preprocess/preprocess_protein.py`](../scripts/B_preprocess/preprocess_protein.py)

**Pipelines**: P1–P6 run `preprocess_rna.py`, P7 runs `preprocess_protein.py`

**Key code**

```python
sc.pp.normalize_total(adata, target_sum=1e4); sc.pp.log1p(adata)
sc.pp.pca(adata, n_comps=30, mask_var="highly_variable")
sc.external.pp.harmony_integrate(adata, "sample")            # 多样本时 / when there are several samples
sc.pp.neighbors(adata, use_rep="X_pca_harmony"); sc.tl.umap(adata)
sc.tl.leiden(adata, resolution=cfg["leiden_resolution"], flavor="igraph", n_iterations=2)
sc.pl.umap(adata, color=["leiden", "sample"])
sq.pl.spatial_scatter(adata, color="leiden", library_key="sample", spatial_key="spatial_um", shape=None)
```

**Outputs** (all under `results/`)

- `qc_violin.png`: counts, genes and mitochondrial fraction per sample
- `umap_leiden.png`: UMAP coloured by cluster and by sample
- `spatial_leiden.png`: clusters drawn back on the tissue, one panel per sample
- `markers_leiden.csv`: marker genes per cluster

### Example output (simulated data)

![UMAP coloured by Leiden cluster (left) and by sample (right)](gallery/example/b_cluster_P1_umap_leiden.png)

*`umap_leiden.png` (P1_lowres_scrna): UMAP coloured by Leiden cluster (left) and by sample (right)*

![The same clusters on the two sections](gallery/example/b_cluster_P1_spatial_leiden.png)

*`spatial_leiden.png` (P1_lowres_scrna): The same clusters on the two sections*

### What the figure answers

This is the first result figure of almost every spatial paper: spots or cells are grouped by expression alone, with no prior, and the groups are then placed on the tissue. Read the UMAP and the tissue map side by side. A cluster that is separate on the UMAP and contiguous on the section usually corresponds to an anatomical structure or tissue region; if samples are mixed in the UMAP coloured by sample, Harmony has removed the batch effect. The point of the figure is to confirm that the data reproduce known tissue architecture, because annotation, niches and communication all build on it. Cluster numbers carry no biology by themselves; name them from the marker genes in `markers_leiden.csv` and from the H&E.

### Matching figures in published papers

#### B-1 · Chen et al., *Cell* 2022, Fig. 3A

![Chen et al., Cell 2022 Fig. 3A](gallery/published/b_cluster_1_Chen2022_Fig3A.jpg)

- **Platform and tissue**: Stereo-seq (bin 50); Mouse whole-embryo sagittal sections, E9.5-E16.5
- **What it shows**: One sagittal embryo section per stage from E9.5 to E16.5, with every bin-50 spot coloured by its unsupervised cluster, named after the tissue or organ it corresponds to (legend on top). The lower strip shows the sampling scheme and 13 serial E16.5 sections coloured the same way. No UMAP is shown in this panel.
- **What the authors concluded**: Clusters obtained without supervision reproduce the positions of the major tissues and organs at every stage, and their outlines closely follow anatomical boundaries, so the data can serve as a spatial atlas of organogenesis.
- **Method used by the authors**: Unsupervised spatially constrained clustering (SCC): Leiden clustering (Scanpy) on the union of a spatial k-nearest-neighbour graph and an expression k-nearest-neighbour graph of bin-50 spots; clusters annotated from marker genes (rank_genes_groups) and anatomical atlases.
- **Difference from the skill's script**: Authors add a spatial neighbour graph to the expression graph before Leiden (spatially constrained) and cluster binned Stereo-seq spots, whereas the toolkit runs expression-only Leiden and pairs the map with a UMAP.
- **Source**: Chen et al. Spatiotemporal transcriptomic atlas of mouse organogenesis using DNA nanoball-patterned arrays. *Cell* **185**, 1777–1792.e21 (2022). [doi:10.1016/j.cell.2022.04.003](https://doi.org/10.1016/j.cell.2022.04.003), Fig. 3A, CC BY 4.0. Cropped and downscaled, content unchanged.

#### B-2 · Fawkner-Corbett et al., *Cell* 2021, Fig. 2A

![Fawkner-Corbett et al., Cell 2021 Fig. 2A](gallery/published/b_cluster_2_FawknerCorbett2021_Fig2A.jpg)

- **Platform and tissue**: Visium; Human fetal (12 and 19 PCW) terminal ileum and colon, and adult colon
- **What it shows**: Four rows, one per slide (12 PCW terminal ileum, 12 PCW colon, 19 PCW colon, adult colon). Left: UMAP of Visium spots coloured and numbered by cluster; next: the same clusters drawn on the tissue; then the H&E of the boxed region and a per-spot prediction score for one reference cell type.
- **What the authors concluded**: Each slide resolved into 5-13 spot clusters that occupy discrete positions in the tissue, mostly as concentric layers, indicating that depth in the gut wall is the main source of transcriptional variation between spots.
- **Method used by the authors**: Seurat in R, per slide: SCTransform normalisation, PCA, Louvain clustering (resolution 0.5), UMAP; cell-type prediction scores in the right-hand column from Seurat FindTransferAnchors/TransferData.
- **Difference from the skill's script**: Same approach in a different stack: Seurat SCTransform + Louvain per slide instead of Scanpy Leiden with Squidpy plotting.
- **Source**: Fawkner-Corbett et al. Spatiotemporal analysis of human intestinal development at single-cell resolution. *Cell* **184**, 810–826.e23 (2021). [doi:10.1016/j.cell.2020.12.016](https://doi.org/10.1016/j.cell.2020.12.016), Fig. 2A, CC BY 4.0. Cropped and downscaled, content unchanged.

#### B-3 · Hunter et al., *Nature Communications* 2021, Fig. 1b-e

![Hunter et al., Nature Communications 2021 Fig. 1b-e](gallery/published/b_cluster_3_Hunter2021_Fig1bcde.png)

- **Platform and tissue**: Visium; Adult zebrafish transverse sections bearing BRAF-V600E melanoma (three fish)
- **What it shows**: Panels b-c show the three fish and the H&E sections placed on the arrays. Panel d draws every Visium spot of each section coloured by its cluster in the integrated data set; panel e is the UMAP of all spots with the same 13 cluster colours and a legend of inferred tissue identities.
- **What the authors concluded**: Cluster assignments projected back on the tissue reproduce the histology (tumour, muscle, liver, brain, skin and other organs) and reveal a separate cluster at the tumour-muscle border, which the paper goes on to characterise as a transcriptionally distinct interface.
- **Method used by the authors**: Seurat v3.1.4: SCTransform normalisation, SCTransform integration of the three sections (3,000 features), PCA and UMAP with defaults, FindClusters at resolution 0.8; clusters then refined and named using histology and marker genes.
- **Difference from the skill's script**: Same approach in Seurat (SCTransform integration + FindClusters) rather than Scanpy Leiden, with clusters merged and named by hand afterwards.
- **Source**: Hunter et al. Spatially resolved transcriptomics reveals the architecture of the tumor-microenvironment interface. *Nature Communications* **12**, 6278 (2021). [doi:10.1038/s41467-021-26614-z](https://doi.org/10.1038/s41467-021-26614-z), Fig. 1b-e, CC BY 4.0. Cropped and downscaled, content unchanged.

<a id="c_deconv"></a>

## C1 · Deconvolution: where each cell type sits

**Scripts**: [`scripts/C_annotate/export_for_rctd.py`](../scripts/C_annotate/export_for_rctd.py), [`scripts/C_annotate/run_rctd.Rmd`](../scripts/C_annotate/run_rctd.Rmd), [`scripts/C_annotate/import_rctd.py`](../scripts/C_annotate/import_rctd.py), [`scripts/C_annotate/run_cell2location.py`](../scripts/C_annotate/run_cell2location.py)

**Pipelines**: P1 and P3 (RCTD); cell2location is the alternative for P1

**Key code**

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

**Outputs** (all under `results/`)

- `obsm['cell_props']`: the proportion of each cell type in every spot; niches, MISTy and hotspots all read it
- `rctd_props.png`: one small map per cell type, coloured by proportion
- `reports/run_rctd.html`: the RCTD run report
- with cell2location instead: `c2l_abundance.png` (colour is absolute abundance)

### Example output (simulated data)

![RCTD proportions of five cell types (one row per sample, one column per cell type)](gallery/example/c_deconv_P1_rctd_props.png)

*`rctd_props.png` (P1_lowres_scrna): RCTD proportions of five cell types (one row per sample, one column per cell type)*

### What the figure answers

A Visium spot holds several cells, so it cannot carry a single cell-type label. Deconvolution uses a scRNA-seq reference to split every spot into cell-type proportions, and each type is then drawn on the section by itself. Read one small map per cell type: dark areas are where that type concentrates; compare them with structures on the H&E. In papers the figure usually does two jobs: cell types with a known location (airway epithelium, smooth muscle) validate the deconvolution, and the same maps then locate new or interesting subsets. RCTD returns proportions (each spot sums to 1) while cell2location returns absolute abundance, so the colour bars mean different things.

### Matching figures in published papers

#### C1-1 · Madissoon et al., *Nature Genetics* 2023, Fig. 1c

![Madissoon et al., Nature Genetics 2023 Fig. 1c](gallery/published/c_deconv_1_Madissoon2023_Fig1c.png)

- **Platform and tissue**: Visium; Human lung, small-airway (bronchus) section
- **What it shows**: An H&E image of a small airway with epithelium, parenchyma and cartilage outlined, followed by five maps of the same section in which each Visium spot is coloured by the cell2location abundance ('density score') of one cell type: ciliated, basal, AT1, AT2 and chondrocyte. Each map has its own colour bar.
- **What the authors concluded**: Well-known cell types land where expected - ciliated and basal cells along the airway lining, AT1/AT2 cells in parenchyma, chondrocytes in cartilage - which the authors use as validation of the mapping before locating new cell types.
- **Method used by the authors**: cell2location v0.1 with reference signatures from the study's scRNA-seq/snRNA-seq atlas (negative binomial regression), estimating absolute cell-type abundance per spot across 11 fresh-frozen Visium sections.
- **Difference from the skill's script**: Same approach (cell2location abundance per cell type plotted spot by spot); the toolkit's default RCTD branch would give proportions rather than absolute abundances.
- **Source**: Madissoon et al. A spatially resolved atlas of the human lung characterizes a gland-associated immune niche. *Nature Genetics* **55**, 66–77 (2023). [doi:10.1038/s41588-022-01243-4](https://doi.org/10.1038/s41588-022-01243-4), Fig. 1c, CC BY 4.0. Cropped and downscaled, content unchanged.

#### C1-2 · Arutyunyan et al., *Nature* 2023, Fig. 1d

![Arutyunyan et al., Nature 2023 Fig. 1d](gallery/published/c_deconv_2_Arutyunyan2023_Fig1d.jpg)

- **Platform and tissue**: Visium; Human first-trimester maternal-fetal interface (placenta, decidua, myometrium; donor P13, about 8-9 PCW)
- **What it shows**: For one Visium section, an H&E image and separate spot maps for individual trophoblast states (VCT-CCC, EVT-1, EVT-2, eEVT, iEVT, GC), each coloured by the estimated number of cells of that state per spot with its own colour bar. Maps are grouped by histological microenvironment (ME2-ME5) and each has a zoomed inset.
- **What the authors concluded**: The invading trophoblast states occupy different microenvironments: cell-column cytotrophoblasts co-localise with early EVTs in the trophoblast shell, endovascular EVTs sit in arteries, interstitial EVTs deep in the decidua and giant cells in the deepest zone. The authors used these locations, together with canonical markers, to annotate the trophoblast subsets.
- **Method used by the authors**: cell2location v0.06-alpha with the donor-matched snRNA-seq as reference, after removing genes dominated by ambient RNA from reference and Visium data.
- **Difference from the skill's script**: Same approach (cell2location, one abundance map per cell state); only the reference filtering for ambient-RNA genes and the zoomed insets are extra.
- **Source**: Arutyunyan et al. Spatial multiomics map of trophoblast development in early pregnancy. *Nature* **616**, 143–151 (2023). [doi:10.1038/s41586-023-05869-0](https://doi.org/10.1038/s41586-023-05869-0), Fig. 1d, CC BY 4.0. Cropped and downscaled, content unchanged.

#### C1-3 · Marečková et al., *Nature Genetics* 2024, Fig. 2f

![Marečková et al., Nature Genetics 2024 Fig. 2f](gallery/published/c_deconv_3_Mareckova2024_Fig2f.jpg)

- **Platform and tissue**: Visium; Human endometrium, early-secretory and mid-secretory phase biopsies
- **What it shows**: A 2 x 4 grid of Visium maps: rows are two samples (early secretory, mid secretory) and columns are four epithelial populations (preLuminal, Luminal, preGlandular, Glandular). Spot colour is the cell2location-estimated cell density, with a colour bar per map; the matching H&E images with the relevant regions marked are on the right.
- **What the authors concluded**: The newly described preLuminal and preGlandular states map to the lumen and the functionalis glands in the early-secretory sample but are essentially absent in the mid-secretory sample, where the luminal and glandular states take over the same structures.
- **Method used by the authors**: cell2location with scRNA-seq cell-state signatures as reference (cells with more than 2,000 genes), default parameters except cells_per_spot = 20, each Visium section run separately.
- **Difference from the skill's script**: Same approach (cell2location abundance, one map per cell type per section).
- **Source**: Marečková et al. An integrated single-cell reference atlas of the human endometrium. *Nature Genetics* **56**, 1925–1937 (2024). [doi:10.1038/s41588-024-01873-w](https://doi.org/10.1038/s41588-024-01873-w), Fig. 2f, CC BY 4.0. Cropped and downscaled, content unchanged.

<a id="c_celltype"></a>

## C2 · Cell-type map on single-cell-resolution platforms

**Scripts**: [`scripts/C_annotate/label_transfer.py`](../scripts/C_annotate/label_transfer.py), [`scripts/C_annotate/marker_annotation.py`](../scripts/C_annotate/marker_annotation.py)

**Pipelines**: P5 runs `label_transfer.py` (with a reference); P2, P4, P6 and P7 run `marker_annotation.py` (no reference)

**Key code**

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

**Outputs** (all under `results/`)

- `obs['cell_type']` and `obs['cell_type_score']` (label-transfer confidence)
- `spatial_cell_type.png`: every cell coloured by type
- `marker_scores.png`: marker dot plot per cluster (no-reference route)

### Example output (simulated data)

![Simulated Xenium data: cell types after label transfer](gallery/example/c_celltype_P5_spatial_cell_type.png)

*`spatial_cell_type.png` (P5_imaging_scrna): Simulated Xenium data: cell types after label transfer*

![No-reference route: marker dot plot per Leiden cluster](gallery/example/c_celltype_P6_marker_scores.png)

*`marker_scores.png` (P6_imaging_noref): No-reference route: marker dot plot per Leiden cluster*

### What the figure answers

On Xenium, CosMx, MERFISH or Visium HD each point is a cell, so cells can be labelled directly. This figure draws every cell in place, coloured by type, and is the starting point of all neighbourhood analyses. Check familiar structures first (is the epithelium layered, are endothelial cells and pericytes around vessels), then look at where the cells of interest fall. Targeted panels have few genes and annotation errors are common, so check `cell_type_score` on the reference route, and use the dot plot to confirm that each cluster really expresses its markers on the no-reference route.

### Matching figures in published papers

#### C2-1 · Zhang et al., *Nature* 2023, Fig. 1c

![Zhang et al., Nature 2023 Fig. 1c](gallery/published/c_celltype_1_Zhang2023_Fig1c.jpg)

- **Platform and tissue**: MERFISH (about 1,100-gene panel); Adult mouse whole brain, coronal and sagittal sections
- **What it shows**: Left: UMAP of the integrated MERFISH and scRNA-seq cells coloured by cell subclass. Right: nine coronal and three sagittal MERFISH sections in which every cell is a dot coloured by its transferred subclass, with black lines marking major brain-region boundaries (drawn by the authors from Allen CCFv3 coordinates). There is no colour legend in the panel.
- **What the authors concluded**: Labels transferred from scRNA-seq with high confidence and all 338 subclasses were recovered in the imaging data; after registration to the Allen common coordinate framework every labelled cell could be placed in a common 3D brain space for region-by-region quantification.
- **Method used by the authors**: CCA-based co-embedding of MERFISH and scRNA-seq cells (SeuratIntegration class of the ALLCools Python package), anchors used for k-nearest-neighbour label transfer of subclass and cluster labels with confidence thresholds (0.8 subclass, 0.5 cluster).
- **Difference from the skill's script**: Same idea (integrate with an scRNA-seq reference, then KNN label transfer) but with CCA anchors and confidence filtering instead of Harmony + KNN.
- **Source**: Zhang et al. Molecularly defined and spatially resolved cell atlas of the whole mouse brain. *Nature* **624**, 343–354 (2023). [doi:10.1038/s41586-023-06808-9](https://doi.org/10.1038/s41586-023-06808-9), Fig. 1c, CC BY 4.0. Cropped and downscaled, content unchanged.

#### C2-2 · Chen et al., *Cell* 2023, Fig. 2D

![Chen et al., Cell 2023 Fig. 2D](gallery/published/c_celltype_2_Chen2023_Fig2D.jpg)

- **Platform and tissue**: Stereo-seq with image-based single-cell segmentation (cellbin); Macaque cerebral cortex, coronal sections along the anterior-posterior axis (monkey #1)
- **What it shows**: Top: all coronal Stereo-seq sections of one monkey stacked along the anterior-posterior axis. Bottom: five example sections in which each segmented cell is a dot coloured by one of 23 cell subclasses (layer-specific excitatory, inhibitory and glial classes), with the legend on the right and scale bars.
- **What the authors concluded**: Cell-type maps were consistent between neighbouring sections and animals, and many subclasses show clear laminar preferences across the cortical sheet, giving a single-cell-resolved 3D map of cortical cell types.
- **Method used by the authors**: Spatial-ID: a deep neural network trained on the study's snRNA-seq taxonomy gives initial cell-type probabilities for each segmented Stereo-seq cell, which are refined using the spatial neighbourhood graph (transfer learning plus spatial embedding).
- **Difference from the skill's script**: Authors transfer labels with Spatial-ID (neural network plus spatial graph) rather than the toolkit's Harmony + KNN label transfer; the plot type is the same.
- **Source**: Chen et al. Single-cell spatial transcriptome reveals cell-type organization in the macaque cortex. *Cell* **186**, 3726–3743.e24 (2023). [doi:10.1016/j.cell.2023.06.009](https://doi.org/10.1016/j.cell.2023.06.009), Fig. 2D, CC BY 4.0. Cropped and downscaled, content unchanged.

#### C2-3 · Vannan et al., *Nature Genetics* 2025, Fig. 2h

![Vannan et al., Nature Genetics 2025 Fig. 2h](gallery/published/c_celltype_3_Vannan2025_Fig2h.png)

- **Platform and tissue**: Xenium (343-gene panel, nucleus-based segmentation); Human lung tissue-microarray core, idiopathic pulmonary fibrosis
- **What it shows**: One lung core plotted in spatial coordinates (sp_1, sp_2) with each mesenchymal-lineage nucleus drawn as a dot coloured by annotated cell type (eight fibroblast, smooth-muscle/pericyte and mesothelial types; legend on the right). Other lineages are not drawn in this panel and an airway is bracketed.
- **What the authors concluded**: Fibroblast subtypes occupy different places: alveolar fibroblasts are spread throughout, myofibroblasts wrap airways and ducts, activated fibrotic fibroblasts form patchy foci and subpleural fibroblasts lie next to mesothelium at the pleural surface.
- **Method used by the authors**: Scanpy (RAPIDS) log1p normalisation, PCA and Leiden clustering of segmented nuclei, split by lineage and re-clustered; clusters labelled by hand from marker genes (Seurat v5 FindMarkers) together with spatial context, morphology and histology.
- **Difference from the skill's script**: Authors annotate Leiden clusters manually from marker genes plus spatial context (close to the toolkit's marker-scoring branch) instead of label transfer from an scRNA-seq reference, and show one lineage at a time.
- **Source**: Vannan et al. Spatial transcriptomics identifies molecular niche dysregulation associated with distal lung remodeling in pulmonary fibrosis. *Nature Genetics* **57**, 647–658 (2025). [doi:10.1038/s41588-025-02080-x](https://doi.org/10.1038/s41588-025-02080-x), Fig. 2h, CC BY 4.0. Cropped and downscaled, content unchanged.

<a id="d_domain"></a>

## D1 · Spatial domains

**Scripts**: [`scripts/D_domain_niche/domain_cellcharter.py`](../scripts/D_domain_niche/domain_cellcharter.py), [`scripts/D_domain_niche/domain_banksy.Rmd`](../scripts/D_domain_niche/domain_banksy.Rmd)

**Pipelines**: P1–P7 all run `domain_cellcharter.py`; `domain_banksy.Rmd` is the R alternative

**Key code**

```python
sq.gr.spatial_neighbors(adata, library_key="sample", spatial_key="spatial_um", coord_type="generic", delaunay=True)
cc.gr.remove_long_links(adata)
cc.gr.aggregate_neighbors(adata, n_layers=3, use_rep="X_pca_harmony", out_key="X_cellcharter")   # 自身 + 1~3 层邻居 / self + 1–3 neighbour layers
sc.pp.neighbors(adata, use_rep="X_cellcharter", key_added="domain_nn")
sc.tl.leiden(adata, neighbors_key="domain_nn", key_added="domain", resolution=0.5)
sq.pl.spatial_scatter(adata, color="domain", library_key="sample", spatial_key="spatial_um", shape=None)
```

**Outputs** (all under `results/`)

- `obs['domain']`
- `spatial_domain.png`: every spot or cell coloured by domain
- `04_domain.h5ad`

### Example output (simulated data)

![Spatial domains on simulated Visium data: more contiguous than expression clusters](gallery/example/d_domain_P1_spatial_domain.png)

*`spatial_domain.png` (P1_lowres_scrna): Spatial domains on simulated Visium data: more contiguous than expression clusters*

![Spatial domains on simulated Xenium data](gallery/example/d_domain_P5_spatial_domain.png)

*`spatial_domain.png` (P5_imaging_scrna): Spatial domains on simulated Xenium data*

### What the figure answers

Ordinary clustering looks only at a point's own expression, and on the section the result is often a mix of colours. Spatial domains add the neighbours' expression and return contiguous tissue regions, such as cortical layers, adrenal zones, or tumour core and stroma. Look for two things: whether regions are contiguous, and whether their borders coincide with anatomical borders on the H&E. The value of the figure is that it divides the section into nameable compartments, so one can then ask which cells and genes each compartment holds. Parameters decide what you get: a small BANKSY λ (0.2) leans towards cell types and a large one (0.8) gives tissue domains; the more neighbour layers CellCharter aggregates, the larger and smoother the domains.

### Matching figures in published papers

#### D1-1 · Singhal et al., *Nature Genetics* 2024, Fig. 5a,b

![Singhal et al., Nature Genetics 2024 Fig. 5a,b](gallery/published/d_domain_1_Singhal2024_Fig5ab.png)

- **Platform and tissue**: 10x Visium; Human dorsolateral prefrontal cortex (DLPFC, sample 151673 shown; 12 sections benchmarked)
- **What it shows**: Panel a: the same Visium cortex section drawn nine times, spots coloured by spatial domain - manual layer annotation (L1-L6, white matter) followed by the domains returned by non-spatial clustering and seven spatial methods including BANKSY, each with its ARI in brackets. Panel b: box plot of ARI over the 12 DLPFC sections for each method, with paired significance tests against BANKSY.
- **What the authors concluded**: Neighbour-augmented clustering recovers contiguous cortical layers where non-spatial clustering gives salt-and-pepper labels; BANKSY was more accurate than Giotto, BayesSpace, SpaGCN and SpiceMix and statistically indistinguishable from the two best deep-learning methods (STAGATE, GraphST).
- **Method used by the authors**: BANKSY (own expression augmented with mean neighbour expression and an azimuthal Gabor filter, then graph clustering); for the Visium DLPFC data the Methods state default settings except k_geom = 18 (second-order hexagonal neighbours), lambda in {0, 0.2}, and the clustering resolution tuned so the cluster number equals the annotated layer number. Compared with Giotto HMRF, BayesSpace, SpiceMix, SpaGCN, STAGATE and GraphST; accuracy scored by adjusted Rand index (ARI) against manual layer annotation.
- **Difference from the skill's script**: Same BANKSY algorithm, but run on Visium spots with lambda = 0.2 and k_geom = 18 and with the Leiden resolution tuned to a known layer count, whereas the toolkit uses lambda = 0.8 (or CellCharter's Gaussian mixture) and draws a single domain map.
- **Source**: Singhal et al. BANKSY unifies cell typing and tissue domain segmentation for scalable spatial omics data analysis. *Nature Genetics* **56**, 431–441 (2024). [doi:10.1038/s41588-024-01664-3](https://doi.org/10.1038/s41588-024-01664-3), Fig. 5a,b, CC BY 4.0. Cropped and downscaled, content unchanged.

#### D1-2 · Cranley et al., *Nature* 2026, Fig. 2a

![Cranley et al., Nature 2026 Fig. 2a](gallery/published/d_domain_2_Cranley2026_Fig2a.jpg)

- **Platform and tissue**: Visium HD (bin2cell-segmented cells); Human fetal heart (6 and 9 post-conception weeks shown)
- **What it shows**: Top: workflow sketch (segmented cells -> neighbourhood aggregation -> clustering -> re-clustering -> 19 cellular niches). Below: for five regions of 9- and 6-week hearts, three aligned columns - H&E, the same field with cells coloured by CellCharter niche (contiguous blocks labelled sinus horn, SAN head, SAN tail, ductus arteriosus, valve, compact, trabeculated, distal VCS), and the same field coloured by individual cell type, with the cell-type legend on the right.
- **What the authors concluded**: CellCharter resolved 19 spatially coherent cardiac niches that agree with histology, including sub-domains of the sinoatrial node, a ductus arteriosus niche distinct from the other great vessels, a valve niche, and a layered ventricular wall (compact, trabeculated, conduction system) that was consistent across developmental stages.
- **Method used by the authors**: CellCharter on bin2cell-segmented Visium HD cells embedded in an scVI latent space: neighbourhood aggregation over spatial layers 0-3 on a Delaunay graph, clustering with k = 8 chosen by cluster stability, then each cluster re-clustered (k = 8) to give 19 niches, which were named from odds-ratio cell-type enrichment and matched H&E.
- **Difference from the skill's script**: Same CellCharter approach (neighbour aggregation plus mixture-model clustering), but applied hierarchically (cluster, then re-cluster each cluster) on an scVI embedding with stability-based parameter selection.
- **Source**: Cranley et al. Dynamics of human cardiogenesis and its disruption in trisomy 21. *Nature* **658**, 1260–1271 (2026). [doi:10.1038/s41586-026-11125-y](https://doi.org/10.1038/s41586-026-11125-y), Fig. 2a, CC BY 4.0. Cropped and downscaled, content unchanged.

#### D1-3 · Kastriti et al., *Nature Genetics* 2026, Fig. 3c,d

![Kastriti et al., Nature Genetics 2026 Fig. 3c,d](gallery/published/d_domain_3_Kastriti2026_Fig3cd.jpg)

- **Platform and tissue**: Stereo-seq; Human adult adrenal gland (three donors)
- **What it shows**: Panel c, top row: three adrenal sections (whole section plus a boxed cortical inset) with every cell coloured by its unsupervised zone - capsule, zona glomerulosa, zona fasciculata, zona reticularis, medulla, other - forming continuous concentric bands, with horizontal lines marking zone boundaries in the insets. Bottom row: the same sections coloured by reference-annotated cortical cell state, which looks intermixed. Panel d: stacked bars of cell-state fractions in successive bins from zona reticularis to zona glomerulosa.
- **What the authors concluded**: With zones defined from spatial data alone, the authors placed their steroidogenic sub-clusters on the tissue: VCAN-, CCN3- and CYP11B2-high states dominate the apical zona glomerulosa, HSD3B2-high cells occupy subcapsular domains, and DLK1-high cells extend more basally in the younger donors than in the older one.
- **Method used by the authors**: 'Tissue-pattern identification' with BANKSY v0.99.13 through SeuratWrappers RunBanksy (lambda = 0.2, k_geom = 20) on SCTransform-normalised bin-40 data, PCA (20 PCs), FindNeighbors/FindClusters (resolution 0.2-0.3); bin-level zone labels were transferred to segmented cells by spatial k-nearest neighbours (k = 4). Cell states were annotated separately from an scRNA-seq reference.
- **Difference from the skill's script**: Same BANKSY method, but with lambda = 0.2 on 40-bin squares and the resulting zone labels copied onto segmented cells, rather than lambda = 0.8 clustering of cells directly.
- **Source**: Kastriti et al. Human and mouse adrenal glands are characterized by species-specific steroidogenic states and tissue turnover. *Nature Genetics* **58**, 2270–2283 (2026). [doi:10.1038/s41588-026-02737-1](https://doi.org/10.1038/s41588-026-02737-1), Fig. 3c,d, CC BY 4.0. Cropped and downscaled, content unchanged.

<a id="d_niche"></a>

## D2 · Cell niches / cellular neighbourhoods (CN, RCN)

**Scripts**: [`scripts/D_domain_niche/niche_composition.py`](../scripts/D_domain_niche/niche_composition.py)

**Pipelines**: P1–P7

**Key code**

```python
# 单细胞级：半径内各类细胞的比例；spot 级：直接用去卷积比例 / cell level: composition within a radius; spot level: deconvolved proportions
sq.gr.spatial_neighbors(adata, library_key="sample", spatial_key="spatial_um", coord_type="generic", radius=cfg["radius_um"], set_diag=True)
composition = adata.obsp["spatial_connectivities"] @ pd.get_dummies(adata.obs["cell_type"])
adata.obs["niche"] = KMeans(n_clusters=cfg["n_niches"]).fit_predict(composition)      # 所有样本一起聚 / all samples together
sns.clustermap(niche_means, standard_scale=1, cmap="Reds")
pd.crosstab(adata.obs["sample"], adata.obs["niche"], normalize="index").plot(kind="bar", stacked=True)
sq.pl.spatial_scatter(adata, color="niche", library_key="sample", spatial_key="spatial_um", shape=None)
```

**Outputs** (all under `results/`)

- `niche_composition_heatmap.png`: mean composition, niche × cell type, used to name the niches
- `spatial_niche.png`: niches on the tissue
- `niche_by_sample.png` / `.csv`: share of each niche per sample
- `niche_composition_by_sample.csv`: niche composition per sample
- `05_niche.h5ad` (with `obsm['nhood_composition']`)

### Example output (simulated data)

![Mean cell composition of each niche (column-scaled)](gallery/example/d_niche_P5_niche_composition_heatmap.png)

*`niche_composition_heatmap.png` (P5_imaging_scrna): Mean cell composition of each niche (column-scaled)*

![Niches on the tissue, four samples](gallery/example/d_niche_P5_spatial_niche.png)

*`spatial_niche.png` (P5_imaging_scrna): Niches on the tissue, four samples*

![Niche share per sample (S1, S2 control; S3, S4 treated)](gallery/example/d_niche_P5_niche_by_sample.png)

*`niche_by_sample.png` (P5_imaging_scrna): Niche share per sample (S1, S2 control; S3, S4 treated)*

### What the figure answers

A niche answers the question: which cells consistently live together and form a recurring microenvironment. The cell-type composition around every cell (or within every spot) is counted, and those composition vectors are clustered. Read the three plots together. Each row of the heat map is a niche; the enriched cell types give it a name ('tumour core', 'vascular niche', 'immune aggregate'). The tissue map shows whether the niches sit where they should. The stacked bars compare how much of each sample or group each niche occupies. The usual conclusion in papers is that a niche expands or shrinks in disease. All samples are clustered together, so niche labels are comparable across samples; statistics should use the sample as the unit.

### Matching figures in published papers

#### D2-1 · Hickey et al., *Nature* 2023, Fig. 2a,b

![Hickey et al., Nature 2023 Fig. 2a,b](gallery/published/d_niche_1_Hickey2023_Fig2ab.png)

- **Platform and tissue**: CODEX; Human small intestine and colon (eight sites, eight donors)
- **What it shows**: Panel a: heat map with 20 multicellular neighbourhoods as rows (grouped as epithelial, immune, stromal, each with its map colour) and 25 cell types as columns; colour is log2 fold enrichment of the cell type in the neighbourhood relative to its overall frequency (blue depleted, red enriched). Panel b: a tissue section with cells coloured by neighbourhood, showing layered tissue structure. Part of the neighbouring panel was blanked out in the crop.
- **What the authors concluded**: The neighbourhoods correspond to recognisable multicellular structures of the gut wall - epithelial zones, follicles and other immune hubs, vasculature, innervated stroma and smooth muscle. For example a plasma-cell-enriched neighbourhood also contains CD4 T cells and antigen-presenting cells, and CD8 T cells fall into two distinct neighbourhoods.
- **Method used by the authors**: Cellular neighbourhood analysis: a window of the 10 nearest neighbours around every cell, cell-type counts per window, clustering of the count vectors (over-clustered to 30 clusters, then merged to 20 named neighbourhoods by cell-type enrichment). The Methods do not name the clustering algorithm for this step; the analogous 'community' step is stated to use k-means.
- **Difference from the skill's script**: Uses a fixed 10-nearest-neighbour window instead of a radius, over-clusters and then merges clusters by hand, and plots enrichment relative to tissue-wide frequency rather than a clustered composition matrix.
- **Source**: Hickey et al. Organization of the human intestine at single-cell resolution. *Nature* **619**, 572–584 (2023). [doi:10.1038/s41586-023-05915-x](https://doi.org/10.1038/s41586-023-05915-x), Fig. 2a,b, CC BY 4.0. Cropped and downscaled; edge of the neighbouring panel f blanked.

#### D2-2 · Karimi et al., *Nature* 2023, Fig. 3a-c

![Karimi et al., Nature 2023 Fig. 3a-c](gallery/published/d_niche_2_Karimi2023_Fig3abc.png)

- **Platform and tissue**: Imaging mass cytometry (IMC); Human glioblastoma and brain metastasis cores
- **What it shows**: Panel a: schematic of the procedure ending in a tissue image redrawn as a Voronoi map coloured by cellular neighbourhood. Panel b: clustered heat map of the CN enrichment score for 20 cell populations (columns) across the 9 CNs (rows, each named, e.g. tumour boundary, vascular niche, macrophage enriched). Panel c: ring charts of the average share of each CN in glioblastoma and in brain-metastasis cores. The adjacent panel d was blanked out in the crop.
- **What the authors concluded**: The nine neighbourhoods reproduce known tissue features (tumour boundary, tumour compartment, immune hotspots, astrocyte-rich areas, a vascular niche, a macrophage-rich niche). Glioblastoma is dominated by astrocyte-rich neighbourhoods and metastases by the tumour-compartment neighbourhood, consistent with the infiltrative growth of gliomas.
- **Method used by the authors**: Neighbour windows defined as the N = 10 nearest cells of each cell; each window is a frequency vector of cell types; windows clustered with scikit-learn MiniBatchKMeans into 9 cellular neighbourhoods (CNs); each cell assigned to the CN of its window. CN frequency per image averaged per disease type.
- **Difference from the skill's script**: Same approach in essence (neighbour cell-type counts then k-means); it uses 10 nearest neighbours instead of a radius, MiniBatchKMeans, and ring charts per disease group instead of stacked bars per sample.
- **Source**: Karimi et al. Single-cell spatial immune landscapes of primary and metastatic brain tumours. *Nature* **614**, 555–563 (2023). [doi:10.1038/s41586-022-05680-3](https://doi.org/10.1038/s41586-022-05680-3), Fig. 3a-c, CC BY 4.0. Cropped and downscaled; the adjacent panel d blanked.

#### D2-3 · Vannan et al., *Nature Genetics* 2025, Fig. 3a-d

![Vannan et al., Nature Genetics 2025 Fig. 3a-d](gallery/published/d_niche_3_Vannan2025_Fig3abcd.jpg)

- **Platform and tissue**: Xenium (343-gene custom panel); Human lung, unaffected and pulmonary fibrosis
- **What it shows**: Panel a: an unaffected and a more-affected lung core drawn twice, coloured by transcript niche (left pair) and by cell niche (right pair). Panel b: dot matrix of the proportion of each annotated cell type (columns, grouped by lineage) assigned to each niche (rows). Panel c: stacked bars of niche proportions in unaffected, less affected and more affected samples. Panel d: dot matrix of niche composition for each pathologist annotation (normal alveoli, fibroblastic focus, granuloma, TLS and others).
- **What the authors concluded**: Unaffected lungs consist mainly of healthy alveolar niches, which shrink in fibrosis, while immune, fibrotic and transitional-epithelial niches emerge or expand; lymphocyte-rich niches are most prevalent in the most remodelled samples, pointing to a later role in disease.
- **Method used by the authors**: Two niche definitions, 12 niches each. Cell niches (C1-C12): Seurat v5, a local neighbourhood built from spatial proximity and cell-type annotation followed by k-means clustering. Transcript niches (T1-T12): a GraphSAGE graph neural network embedding of individual transcripts clustered with Gaussian mixture models, cells assigned by consensus.
- **Difference from the skill's script**: The cell-niche half is the same approach (neighbour cell-type composition then k-means, via Seurat v5); the authors add a segmentation-free transcript-level niche definition and show composition as dot matrices rather than a clustermap.
- **Source**: Vannan et al. Spatial transcriptomics identifies molecular niche dysregulation associated with distal lung remodeling in pulmonary fibrosis. *Nature Genetics* **57**, 647–658 (2025). [doi:10.1038/s41588-025-02080-x](https://doi.org/10.1038/s41588-025-02080-x), Fig. 3a-d, CC BY 4.0. Cropped and downscaled, content unchanged.

<a id="e_misty"></a>

## E1 · Cell-type colocalisation (MISTy)

**Scripts**: [`scripts/E_neighborhood/misty_colocalization.py`](../scripts/E_neighborhood/misty_colocalization.py)

**Pipelines**: P1, P2 and P7

**Key code**

```python
for sample in adata.obs["sample"].unique():                                   # 逐样本建模 / one model per sample
    comps = li.ut.obsm_to_adata(adata[adata.obs["sample"] == sample], key)     # key = cell_props
    misty = genericMistyData(intra=comps, extra=comps, cutoff=0.05, bandwidth=200, n_neighs=6)
    misty(model=RandomForestModel, n_jobs=cfg["threads"], seed=cfg["seed"])
juxta_mean = juxta.pivot_table(index="target", columns="predictor", values="importances", aggfunc="mean")
sns.heatmap(juxta_mean, cmap="Blues", linewidths=0.5)
```

**Outputs** (all under `results/`)

- `misty_juxta_mean.png` / `.csv`: importance of each predictor cell type for each target, averaged over samples
- `misty_interactions_by_sample.csv`: per-sample results for group comparisons
- `misty_target_metrics_by_sample.csv`: how much of each cell type is explained by its surroundings (R²)

### Example output (simulated data)

![Importance heat map of the juxta view, mean of two samples](gallery/example/e_misty_P1_misty_juxta_mean.png)

*`misty_juxta_mean.png` (P1_lowres_scrna): Importance heat map of the juxta view, mean of two samples*

### What the figure answers

A spot is a mixture, so one cannot count who touches whom. A model asks instead: does the amount of cell type A in neighbouring spots predict the amount of cell type B in this spot? Rows of the heat map are targets, columns are predictors, and a darker tile means that neighbour type matters more for the prediction, i.e. the two are spatially related. The relation is directed, and 'related' can mean colocalised or mutually exclusive, so confirm the sign on the proportion maps. Papers use it to find pairs of cell types that occur together, as candidates for ligand–receptor analysis; the per-sample results also show whether colocalisation changes between groups.

### Matching figures in published papers

#### E1-1 · Liu et al., *Nature Communications* 2026, Fig. 6c

![Liu et al., Nature Communications 2026 Fig. 6c](gallery/published/e_misty_1_Liu2026_Fig6c.png)

- **Platform and tissue**: Stereo-seq (binned spots; the same analysis on 10x Visium is in the paper's Supplementary Fig. 13); Human high-grade serous ovarian cancer (adnexal tumours and metastases)
- **What it shows**: Heat map of MISTy importances linking malignant-epithelial meta-program scores (rows, mEpi-MP1 to MP7) to tumour-microenvironment cell types and subsets (columns: B cells, CAFs, endothelial cells, fibroblasts, SELENOP+ and SPP1+ macrophages, plasma cells, pericytes, three CD8 T-cell subsets). Colour runs from blue (about -1) through white to red (about 2); a dashed box marks the hypoxia program MP6 against the two macrophage subsets.
- **What the authors concluded**: SPP1+ macrophages, not SELENOP+ macrophages, sit close to malignant cells carrying the hypoxia-associated MP6 program, which the authors take as spatial support for hypoxic tumour cells driving a SELENOP+ to SPP1+ macrophage shift during metastasis.
- **Method used by the authors**: cell2location cell-type mapping followed by MISTy (mistyR) spatial-neighbourhood modelling of cell-type abundance relationships (main Methods; parameters are in the Supplementary Methods, which were not opened)
- **Difference from the skill's script**: Same MISTy idea, but run with the R package mistyR on cell2location abundances and signature scores from Stereo-seq bins, and only the tumour-program rows are shown rather than a full predictor x target matrix averaged over samples.
- **Source**: Liu et al. Hypoxia-driven remodeling of SELENOP+ macrophages shapes T cell dynamics and promotes ovarian cancer metastasis. *Nature Communications* **17**, 1097 (2026). [doi:10.1038/s41467-025-67859-2](https://doi.org/10.1038/s41467-025-67859-2), Fig. 6c, CC BY 4.0. Cropped and downscaled, content unchanged.

#### E1-2 · Franzén et al., *Nature Genetics* 2024, Fig. 4e

![Franzén et al., Nature Genetics 2024 Fig. 4e](gallery/published/e_misty_2_Franzen2024_Fig4e.png)

- **Platform and tissue**: Visium; Mouse lung, bleomycin fibrosis model (vehicle, day 7, day 21)
- **What it shows**: Three clustered cell type x cell type heat maps (vehicle, bleomycin day 7, bleomycin day 21) of Pearson correlation between cell2location densities (green negative, purple positive, about -0.6 to 0.6), with dendrograms cut into compartments A-H and a zoom on compartment G. A Sankey diagram below traces how cell types move between compartments across conditions, with Krt8+ ADI cells and myofibroblasts highlighted.
- **What the authors concluded**: Cell-type colocalisation compartments are reorganised after bleomycin injury; by day 21 a distinct compartment containing alveolar epithelium, macrophages and Krt8+ ADI transitional cells appears, which the authors interpret as regenerating alveolar tissue next to remodelled fibrotic tissue.
- **Method used by the authors**: cell2location cell-type densities per Visium spot; pairwise Pearson correlation between cell types across all spots of each group; hierarchical clustering with a tree-height cutoff of 1.5 to define colocalisation compartments; Sankey diagram of compartment membership
- **Difference from the skill's script**: Uses plain Pearson correlation of deconvolved abundances pooled over spots per condition (a symmetric colocalisation matrix) instead of MISTy's directed, multi-view predictor importances.
- **Source**: Franzén et al. Mapping spatially resolved transcriptomes in human and mouse pulmonary fibrosis. *Nature Genetics* **56**, 1725–1736 (2024). [doi:10.1038/s41588-024-01819-2](https://doi.org/10.1038/s41588-024-01819-2), Fig. 4e, CC BY 4.0. Cropped and downscaled, content unchanged.

#### E1-3 · Kanemaru et al., *Nature* 2023, Fig. 2c,d

![Kanemaru et al., Nature 2023 Fig. 2c,d](gallery/published/e_misty_3_Kanemaru2023_Fig2cd.png)

- **Platform and tissue**: Visium; Adult human heart, sinoatrial node region
- **What it shows**: Panel c maps the spot loadings of two NMF factors (central node and peripheral node) on a sinoatrial-node Visium section. Panel d is a dot plot of the normalised abundance of each cell state (columns) in the two factors (rows); dot size and colour both encode abundance, and only cell states above 0.4 are shown.
- **What the authors concluded**: The sinoatrial node is compartmentalised: pacemaker cells co-occur with activated fibroblasts and NGF+ glia in a central niche, surrounded by a peripheral niche of LYVE1+ macrophages and other fibroblasts.
- **Method used by the authors**: cell2location mapping of sc/snRNA-seq cell states to Visium spots, then non-negative matrix factorisation (cell2location NMF) of the spot-by-cell-state abundance matrix to find factors of co-occurring cell states
- **Difference from the skill's script**: NMF groups co-occurring cell states into factors (cell state x factor dot plot) rather than scoring each predictor-target cell-type pair with MISTy; legend note: only the schematic in panel a (not cropped) is reproduced from elsewhere with permission.
- **Source**: Kanemaru et al. Spatially resolved multiomics of human cardiac niches. *Nature* **619**, 801–810 (2023). [doi:10.1038/s41586-023-06311-1](https://doi.org/10.1038/s41586-023-06311-1), Fig. 2c,d, CC BY 4.0. Cropped and downscaled, content unchanged.

<a id="e_nhood"></a>

## E2 · Neighbourhood enrichment and co-occurrence

**Scripts**: [`scripts/E_neighborhood/nhood_enrichment.py`](../scripts/E_neighborhood/nhood_enrichment.py)

**Pipelines**: P3–P7 (single-cell-resolution platforms)

**Key code**

```python
for sample in adata.obs["sample"].unique():                                   # 逐样本做置换检验 / permutation test per sample
    sq.gr.spatial_neighbors(sub, spatial_key="spatial_um", coord_type="generic", delaunay=True)
    sq.gr.nhood_enrichment(sub, cluster_key="cell_type", n_perms=1000, show_progress_bar=False)
mean_z = np.nanmean(stacked, axis=0)                                           # 各样本 z 分数取平均 / mean z over samples
sns.heatmap(plot_z, cmap="bwr", center=0, annot=n_positive.astype(str) + f"/{len(zscores)}", fmt="")
sq.gr.co_occurrence(sub, cluster_key="cell_type", spatial_key="spatial_um", interval=np.linspace(5, 300, 30))
sq.pl.co_occurrence(sub, cluster_key="cell_type", clusters=[...])
```

**Outputs** (all under `results/`)

- `nhood_enrichment_mean.png` / `.csv`: mean z-score for every pair of cell types; each tile is annotated 'samples with z > 0 / all samples'
- `nhood_enrichment_<sample>.csv`
- `co_occurrence_<sample>.png`: co-occurrence ratio against distance

### Example output (simulated data)

![Mean neighbourhood-enrichment z-score over four samples](gallery/example/e_nhood_P5_nhood_enrichment_mean.png)

*`nhood_enrichment_mean.png` (P5_imaging_scrna): Mean neighbourhood-enrichment z-score over four samples*

![Co-occurrence curves for sample S1](gallery/example/e_nhood_P5_co_occurrence_S1.png)

*`co_occurrence_S1.png` (P5_imaging_scrna): Co-occurrence curves for sample S1*

### What the figure answers

With a cell-type map at single-cell resolution one can ask directly: are A cells next to B cells more or less often than when labels are shuffled? Red tiles (z > 0) mean the two types tend to be neighbours, blue tiles (z < 0) that they avoid each other. The diagonal is self-clustering, usually very strong, so the script leaves it blank. The numbers in the tiles say in how many samples the direction holds; a red tile seen in one sample is not a result. Co-occurrence curves add distance: a curve above 1 at short range that falls with distance means the two types aggregate within tens of micrometres. The figure turns 'they look adjacent' into a statistic with a null distribution.

### Matching figures in published papers

#### E2-1 · Karimi et al., *Nature* 2023, Fig. 2c

![Karimi et al., Nature 2023 Fig. 2c](gallery/published/e_nhood_1_Karimi2023_Fig2c.png)

- **Platform and tissue**: Imaging mass cytometry (IMC); Human glioblastoma and brain metastases (cores and margins)
- **What it shows**: Cell type x cell type heat map (read row to column) of pairwise interaction-avoidance scores, blue for avoidance (-1) and red for interaction (+1). Each tile is split into three stripes for glioblastoma (192 images), brain-metastasis cores (59) and brain-metastasis margins (40).
- **What the authors concluded**: Cancer cells in brain metastases avoid most non-cancer lineages more than in glioblastoma, consistent with compact versus infiltrative growth, while heterotypic interactions are overall higher in metastases; endothelial cells interact strongly with astrocytes, cancer cells and monocyte-derived macrophages.
- **Method used by the authors**: Permutation tests on individual images (1,000 permutations each) for pairwise cell-cell interaction or avoidance, following the approach of Jackson et al. 2020; summarised as an interaction-avoidance score from -1 to +1
- **Difference from the skill's script**: Per-image permutation test summarised as a bounded interaction-avoidance score (-1 to +1) rather than squidpy nhood_enrichment z-scores averaged over samples; three tumour groups are shown as stripes within each tile.
- **Source**: Karimi et al. Single-cell spatial immune landscapes of primary and metastatic brain tumours. *Nature* **614**, 555–563 (2023). [doi:10.1038/s41586-022-05680-3](https://doi.org/10.1038/s41586-022-05680-3), Fig. 2c, CC BY 4.0. Cropped and downscaled, content unchanged.

#### E2-2 · Sankowski et al., *Nature Medicine* 2024, Fig. 3e,f

![Sankowski et al., Nature Medicine 2024 Fig. 3e,f](gallery/published/e_nhood_2_Sankowski2024_Fig3ef.png)

- **Platform and tissue**: In situ sequencing (ISS), single-cell resolution; Human frontal cortex with leptomeninges (control)
- **What it shows**: Panel e is a clustered cell type x cell type heat map of squidpy neighbourhood enrichment scores (viridis, 0 to about 200) for nine annotated cell types. Panel f shows the squidpy interaction matrices computed separately for the leptomeninges and for the parenchyma/perivascular compartment.
- **What the authors concluded**: CNS-associated macrophages in the leptomeninges preferentially co-occur and interact with fibroblasts and endothelial cells.
- **Method used by the authors**: Squidpy v1.3.0: nhood_enrichment for neighbourhood enrichment scores and interaction_matrix for cell-type interaction scores; plotted with Scanpy
- **Difference from the skill's script**: Same approach (squidpy nhood_enrichment), but on a single ISS section and without averaging z-scores across samples or annotating agreement counts.
- **Source**: Sankowski et al. Multiomic spatial landscape of innate immune cells at human central nervous system borders. *Nature Medicine* **30**, 186–198 (2024). [doi:10.1038/s41591-023-02673-1](https://doi.org/10.1038/s41591-023-02673-1), Fig. 3e,f, CC BY 4.0. Cropped and downscaled, content unchanged.

#### E2-3 · Palla et al., *Nature Methods* 2022, Fig. 2b,c

![Palla et al., Nature Methods 2022 Fig. 2b,c](gallery/published/e_nhood_3_Palla2022_Fig2bc.png)

- **Platform and tissue**: seqFISH; Mouse embryo (published gastrulation/organogenesis seqFISH dataset)
- **What it shows**: Panel b is a clustered cell type x cell type heat map of neighbourhood enrichment z-scores (blue depleted, red enriched, colour bar -50 to 50). Panel c plots the enriched clusters in tissue coordinates to show their physical proximity.
- **What the authors concluded**: The test recovers known neighbour relationships, for example lateral plate mesoderm with allantois and intermediate mesoderm, and endothelium with haematoendothelial progenitors, in agreement with the original dataset's authors. This is the method's own paper.
- **Method used by the authors**: Squidpy permutation-based neighbourhood enrichment test on a Delaunay-triangulation spatial graph (cluster labels shuffled, z-score of observed versus permuted neighbour counts)
- **Difference from the skill's script**: Same approach (it is the source of sq.gr.nhood_enrichment), shown for one sample rather than as a mean over samples with agreement counts.
- **Source**: Palla et al. Squidpy: a scalable framework for spatial omics analysis. *Nature Methods* **19**, 171–178 (2022). [doi:10.1038/s41592-021-01358-2](https://doi.org/10.1038/s41592-021-01358-2), Fig. 2b,c, CC BY 4.0. Cropped and downscaled, content unchanged.

<a id="e_diffnhood"></a>

## E3 · Neighbourhood differences between two groups

**Scripts**: [`scripts/E_neighborhood/diff_nhood.py`](../scripts/E_neighborhood/diff_nhood.py)

**Pipelines**: P3–P7; needs two groups with at least two samples each

**Key code**

```python
zscores = np.stack([nhood z-score matrix of each sample])                      # 样本 x 细胞类型 x 细胞类型
diff = zscores[in_group2].mean(axis=0) - zscores[in_group1].mean(axis=0)
pvalues = ttest_ind(zscores[in_group2], zscores[in_group1], axis=0, equal_var=False).pvalue   # Welch t 检验，样本为重复 / samples as replicates
sns.heatmap(diff, cmap="bwr", center=0, annot=np.where(pvalues < 0.05, "*", ""), fmt="", linewidths=0.5)
```

**Outputs** (all under `results/`)

- `diff_nhood.png`: difference of mean z-scores (group 2 − group 1); `*` marks p < 0.05
- `diff_nhood_zscore.csv`, `diff_nhood_pvalue.csv`

### Example output (simulated data)

![Treated − Control difference in neighbourhood enrichment (two samples per group)](gallery/example/e_diffnhood_P5_diff_nhood.png)

*`diff_nhood.png` (P5_imaging_scrna): Treated − Control difference in neighbourhood enrichment (two samples per group)*

### What the figure answers

The previous figure says who is next to whom; this one says whether that adjacency changes between two groups. Red means the pair is more adjacent in group 2 than in group 1, blue the opposite, and the asterisks come from a Welch t-test with samples as replicates. In papers the corresponding conclusion reads like 'CD8 T cells contact macrophages more in responders'. With two or three samples per group the test has little power, so use the figure to pick candidates and confirm them with more samples or an independent cohort. Published versions are drawn in very different ways (side-by-side heat maps, dumbbell plots, coefficient heat maps), but they compare the same thing.

### Matching figures in published papers

#### E3-1 · Sorin et al., *Nature* 2023, Fig. 2d

![Sorin et al., Nature 2023 Fig. 2d](gallery/published/e_diffnhood_1_Sorin2023_Fig2d.png)

- **Platform and tissue**: Imaging mass cytometry (IMC); Human lung adenocarcinoma (416 patients, five histological patterns)
- **What it shows**: Cell type x cell type heat map in which every tile is divided into five stripes, one per histological pattern (lepidic, papillary, acinar, micropapillary, solid). Colour gives the proportion of images with significant interaction (red) or avoidance (blue); numbered dashed boxes mark the pairs whose scores differ between patterns and are discussed in the text.
- **What the authors concluded**: Pairwise interactions shift with tumour grade: in high-grade solid and micropapillary patterns neutrophils and endothelial cells interact more with cancer cells and CD163+ macrophages with CD8 T cells, whereas T cells contact cancer cells more in low-grade lepidic tumours. The authors conclude that spatial relationships carry information beyond cell frequencies.
- **Method used by the authors**: Permutation-test-based pairwise cell-cell interaction/avoidance analysis per image (1,000 permutations; cells within six pixels count as interacting; P < 0.01), following Jackson et al. 2020; plotted as the proportion of images with significant interaction or avoidance in each histological subgroup
- **Difference from the skill's script**: Compares five patient groups side by side as stripes of per-group significant-interaction proportions and highlights differing pairs with boxes, instead of plotting a two-group difference of z-scores with Welch t-test asterisks.
- **Source**: Sorin et al. Single-cell spatial landscapes of the lung tumour immune microenvironment. *Nature* **614**, 548–554 (2023). [doi:10.1038/s41586-022-05672-3](https://doi.org/10.1038/s41586-022-05672-3), Fig. 2d, CC BY 4.0. Cropped and downscaled, content unchanged.

#### E3-2 · Jiang et al., *Immunity* 2022, Fig. 5E

![Jiang et al., Immunity 2022 Fig. 5E](gallery/published/e_diffnhood_2_Jiang2022_Fig5E.jpg)

- **Platform and tissue**: MIBI-TOF multiplexed ion beam imaging (PANINI protein plus nucleic-acid panel); Rhesus macaque lymph node, SIV-infected versus uninfected
- **What it shows**: Dumbbell dot plot in which each row is a directed cell-type pair (A to B, identified by the colour strips at right) and the x axis is the log2 fold change of observed versus permuted neighbour distance, so points left of zero are closer than expected. Red triangles are SIV-infected and teal squares uninfected animals, joined by a line; arrows flag the pairs the authors discuss.
- **What the authors concluded**: Infection reorganises lymph-node cell positioning: B cell-macrophage interactions increase in infected tissue, as do NK-CD4 T cell and NK-NK interactions, which leads the authors to examine B cell and macrophage driven immunosuppression.
- **Method used by the authors**: Delaunay triangulation of cell centroids per field of view (R package deldir); mean neighbour distance for each directed cell-type pair compared with 1,000 label permutations (Wilcoxon test); log2 fold enrichment of observed over expected distance, computed separately for infected and uninfected animals
- **Difference from the skill's script**: Scores each pair by permutation-normalised Delaunay edge distance and shows both conditions as paired points with arrows on selected pairs, rather than a heat map of the between-group difference in enrichment z-scores with t-test asterisks.
- **Source**: Jiang et al. Combined protein and nucleic acid imaging reveals virus-dependent B cell and macrophage immunosuppression of tissue microenvironments. *Immunity* **55**, 1118–1134.e8 (2022). [doi:10.1016/j.immuni.2022.03.020](https://doi.org/10.1016/j.immuni.2022.03.020), Fig. 5E, CC BY 4.0. Cropped and downscaled, content unchanged.

#### E3-3 · Aung et al., *Nature Genetics* 2025, Fig. 4e,f

![Aung et al., Nature Genetics 2025 Fig. 4e,f](gallery/published/e_diffnhood_3_Aung2025_Fig4ef.png)

- **Platform and tissue**: CODEX (PhenoCycler-Fusion); Human non-small cell lung cancer tissue microarrays, pre-immunotherapy (progressors versus non-progressors)
- **What it shows**: Panel e is a clustered heat map of OLS coefficients for cell types (rows) across cellular neighbourhoods (columns), with the value printed in each tile and an asterisk where P < 0.05. Panel f shows two cell type x cell type interaction-score heat maps side by side, one for non-progressors and one for progressors, each with its own diverging colour scale.
- **What the authors concluded**: Non-progressors show stronger M2 macrophage-CD4 T cell and M2 macrophage-CD8 T cell interactions, which the authors read as an immune-supportive microenvironment, while proliferating tumour cells mainly interact with granulocytes and vessels.
- **Method used by the authors**: Nolan-lab NeighborhoodCoordination pipeline (ten nearest neighbours, ten cellular neighbourhoods); differential enrichment by binary progression-free-survival outcome tested with an ordinary least squares linear model (F test); how the pairwise interaction scores in panel f were computed is not stated in the Methods text that was read
- **Difference from the skill's script**: The difference is a regression coefficient on progression status per cell type and neighbourhood (with asterisks), plus per-group pairwise heat maps, rather than a Welch t-test on per-sample pairwise nhood-enrichment z-scores.
- **Source**: Aung et al. Spatial signatures for predicting immunotherapy outcomes using multi-omics in non-small cell lung cancer. *Nature Genetics* **57**, 2482–2493 (2025). [doi:10.1038/s41588-025-02351-7](https://doi.org/10.1038/s41588-025-02351-7), Fig. 4e,f, CC BY 4.0. Cropped and downscaled, content unchanged.

<a id="f_liana"></a>

## F1 · Spatially constrained ligand–receptor co-expression (LIANA+)

**Scripts**: [`scripts/F_communication/lr_spatial_liana.py`](../scripts/F_communication/lr_spatial_liana.py)

**Pipelines**: P1–P6

**Key code**

```python
li.ut.spatial_neighbors(sub, bandwidth=bandwidth_um, cutoff=0.1, kernel="gaussian", set_diag=True)   # spot: 200 µm；cell: 50 µm
lrdata = li.mt.bivariate(sub, resource_name="consensus", local_name="cosine", global_name="morans", n_perms=100, nz_prop=0.2, use_raw=False)
lrdata.var.sort_values("morans", ascending=False).to_csv(f"lr_global_{sample}.csv")
sq.pl.spatial_scatter(lrdata, color=top_pairs, shape=None, cmap="coolwarm")
```

**Outputs** (all under `results/`)

- `lr_global_<sample>.csv`: ligand–receptor pairs ranked by global spatial score (Moran's R)
- `lr_local_<sample>.h5ad`: local score, spot × pair
- `lr_local_top.png`: local-score maps of the four top-ranked pairs

### Example output (simulated data)

![Local scores of the four top-ranked ligand–receptor pairs (sample S1)](gallery/example/f_liana_P1_lr_local_top.png)

*`lr_local_top.png` (P1_lowres_scrna): Local scores of the four top-ranked ligand–receptor pairs (sample S1)*

### What the figure answers

Ligand–receptor analysis on scRNA-seq only knows that A cells express a ligand and B cells a receptor, not whether they are actually close. This step requires ligand and receptor to be expressed at neighbouring positions: the global score ranks the pairs, and the local-score maps show where on the tissue each pair is co-expressed. Red areas are where that signalling axis may act; overlaying them on the niche and cell-type maps supports statements such as 'this signal concentrates at the tumour–stroma interface'. The output is a list of candidates, not proof; on targeted panels check first how many pairs survive.

### Matching figures in published papers

#### F1-1 · Dimitrov et al., *Nature Cell Biology* 2024, Fig. 5f,g

![Dimitrov et al., Nature Cell Biology 2024 Fig. 5f,g](gallery/published/f_liana_1_Dimitrov2024_Fig5fg.png)

- **Platform and tissue**: Visium (10x Genomics); Human heart after myocardial infarction (ischaemic sample ACH0014; public Visium dataset of Kuppe et al., Nature 2022, reanalysed)
- **What it shows**: Two Visium maps of one ischaemic heart section in which every spot is coloured by the local, spatially weighted cosine similarity of a ligand–receptor pair: FN1→ITGA5_ITGB1 (f) and SPP1→ITGA5_ITGB1 (g). The colour bar runs from 0 to about 0.9 (viridis); yellow regions are where ligand and receptor complex are co-expressed in neighbouring spots.
- **What the authors concluded**: The pro-fibrotic ligands FN1 and SPP1 locally co-occur with ITGB1-containing integrin receptors inside ischaemic regions, consistent with the fibrosis-associated intercellular programme (NMF factor 1) and with published work on myofibroblast/macrophage-driven remodelling after infarction.
- **Method used by the authors**: LIANA+ local bivariate metric: spatially weighted cosine similarity between ligand and receptor (complex) expression, computed per spot on each of 28 slides; local scores were then decomposed with NMF across slides
- **Difference from the skill's script**: Same local metric (LIANA+ spatially weighted cosine); the authors chose the pairs shown from an NMF factorisation of local scores across 28 slides rather than from a per-slide ranking by global Moran's R.
- **Source**: Dimitrov et al. LIANA+ provides an all-in-one framework for cell–cell communication inference. *Nature Cell Biology* **26**, 1613–1622 (2024). [doi:10.1038/s41556-024-01469-w](https://doi.org/10.1038/s41556-024-01469-w), Fig. 5f,g, CC BY 4.0. Cropped and downscaled, content unchanged.

#### F1-2 · Gu et al., *Nature* 2024, Extended Data Fig. 9g

![Gu et al., Nature 2024 Extended Data Fig. 9g](gallery/published/f_liana_2_Gu2024_ExtDataFig9g.jpg)

- **Platform and tissue**: Visium (10x Genomics); Mouse caecum / proximal colon Swiss-roll sections, Helicobacter hepaticus-colonised mice (two representative animals)
- **What it shows**: Four Visium tissue maps (two mice × two ligand–receptor pairs) where each spot is coloured by −log10 of the adjusted per-spot P value of the stLearn LR score, on a blue-to-red scale over the H&E image. Panel titles read 'Ccl8-Ccr2' and 'Ccl9-Cxcr3' (the Methods name the second pair Cxcl9_Cxcr3).
- **What the authors concluded**: Spots with significant Ccl8–Ccr2 and Cxcl9–Cxcr3 scores were used as spatial support for the niche-specific chemokine axes inferred from NICHE-seq/CellPhoneDB, i.e. a CCR2 axis in the lamina propria and a CXCR3 axis in lymphoid aggregates that position effector Treg cells.
- **Method used by the authors**: stLearn spatial ligand–receptor analysis (st.tl.cci.run, connectomeDB2020_lit, within-spot mode with distance=None, 10,000 random pairs); per-spot P values BH-adjusted (st.tl.cci.adj_pvals) and plotted with st.pl.lr_result_plot
- **Difference from the skill's script**: stLearn scores ligand–receptor co-expression within each spot and colours spots by permutation significance, whereas the toolkit colours spots by a Gaussian-kernel neighbour-weighted cosine score from LIANA+.
- **Note**: The published legend letters this panel 'e', but the image is lettered g and the Results cite it as Extended Data Fig. 9f,g; the image title reads Ccl9-Cxcr3 while the Methods name the pair Cxcl9_Cxcr3.
- **Source**: Gu et al. Immune microniches shape intestinal Treg function. *Nature* **628**, 854–862 (2024). [doi:10.1038/s41586-024-07251-0](https://doi.org/10.1038/s41586-024-07251-0), Extended Data Fig. 9g, CC BY 4.0. Cropped and downscaled, content unchanged.

#### F1-3 · Quintana et al., *Nature Communications* 2022, Fig. 6E

![Quintana et al., Nature Communications 2022 Fig. 6E](gallery/published/f_liana_3_Quintana2022_Fig6E.png)

- **Platform and tissue**: Visium (10x Genomics); Mouse brain section, chronic Trypanosoma brucei infection (45 days post-infection)
- **What it shows**: A Visium map of an infected mouse brain section in which each spot is coloured (low-to-high rainbow scale) by the predicted spatial ligand–receptor signal for Tnfsf13b (BAFF) and its receptor Tnfrsf17 (BCMA). High values are confined to areas labelled LV, d3V and M in the figure.
- **What the authors concluded**: Co-expression of the BAFF–BCMA pair is restricted to the circumventricular organs and leptomeninges, the same regions where plasma cells accumulate, supporting a microglia-to-plasma-cell survival signal during chronic infection (subsequently checked by smFISH and flow cytometry).
- **Method used by the authors**: NICHES v0.0.2 (ligand–receptor co-expression in the spatial context, FANTOM5 ligand–receptor database, default parameters), visualised as a spatial feature plot
- **Difference from the skill's script**: NICHES multiplies ligand expression in neighbouring spots by receptor expression in the receiving spot instead of computing a kernel-weighted cosine similarity, and a single hypothesis-driven pair is shown rather than the top pairs ranked by a global spatial statistic.
- **Source**: Quintana et al. Single cell and spatial transcriptomic analyses reveal microglia-plasma cell crosstalk in the brain during Trypanosoma brucei infection. *Nature Communications* **13**, 5752 (2022). [doi:10.1038/s41467-022-33542-z](https://doi.org/10.1038/s41467-022-33542-z), Fig. 6E, CC BY 4.0. Cropped and downscaled, content unchanged.

<a id="f_ligrec"></a>

## F2 · Ligand–receptor dot plot within the neighbourhood of a target cell type

**Scripts**: [`scripts/F_communication/ligrec_neighborhood.py`](../scripts/F_communication/ligrec_neighborhood.py)

**Pipelines**: optional in P3–P6 (set `target_cell_type` first)

**Key code**

```python
sq.gr.spatial_neighbors(adata, library_key="sample", spatial_key="spatial_um", coord_type="generic", radius=cfg["radius_um"])
neighbor_index = adata.obsp["spatial_connectivities"][is_target].nonzero()[1]
nhood = adata[np.union1d(np.where(is_target)[0], neighbor_index)].copy()        # 目标细胞 + 它的邻居 / target cells + their neighbours
li.mt.cellphonedb(nhood, groupby="cell_type", resource_name="consensus", expr_prop=0.1, use_raw=False, n_perms=1000)
li.pl.dotplot(adata=nhood, colour="lr_means", size="cellphone_pvals", inverse_size=True, source_labels=[target_cell_type], top_n=20, ...)
```

**Outputs** (all under `results/`)

- `ligrec_<target>.png`: significant pairs with the target cell type as sender
- `ligrec_<target>.csv`: full results

### Example output (simulated data)

![Significant ligand–receptor pairs among macrophages and their 50 µm neighbours](gallery/example/f_ligrec_P5_ligrec_Macrophage.png)

*`ligrec_Macrophage.png` (P5_imaging_scrna): Significant ligand–receptor pairs among macrophages and their 50 µm neighbours*

### What the figure answers

This is the CellPhoneDB-style dot plot seen in most papers, with one difference: only the target cells and their spatial neighbours enter the analysis, and distant cells are left out. Rows are ligand–receptor pairs, columns are sender → receiver cell-type pairs, colour is mean expression and larger dots are more significant. Read across a row to see between which cell pairs an interaction occurs, and down a column to see which signals connect one pair of cell types. The figure moves from 'these two cell types are neighbours' (the neighbourhood-enrichment result) to 'this is the signal they may use'. As with the previous step, the result is a hypothesis that needs in situ or functional validation.

### Matching figures in published papers

#### F2-1 · Cranley et al., *Nature* 2026, Fig. 3j

![Cranley et al., Nature 2026 Fig. 3j](gallery/published/f_ligrec_1_Cranley2026_Fig3j.png)

- **Platform and tissue**: Visium HD (10x Genomics); Human fetal heart, sinoatrial node region
- **What it shows**: A CellPhoneDB dot plot with sender→receiver pairs as rows (sinus horn pacemaker cells, SAN head, SAN tail and right atrial cardiomyocytes, each signalling to parasympathetic neurons) and axon-guidance ligand–receptor pairs as columns. Dot size and colour both encode the mean expression of the interacting pair, and a red outline marks pairs with permutation P < 0.1; a small workflow sketch on the left states the Visium HD niche restriction.
- **What the authors concluded**: Within the node niche, SAN-head and sinus-horn pacemaker cells show more and stronger semaphorin, ephrin and SLIT–ROBO interactions with parasympathetic neurons than working atrial cardiomyocytes do, suggesting that pacemaker cells provide the cues that recruit neurons to the developing node.
- **Method used by the authors**: CellPhoneDB v5 (statistical_analysis_method, default parameters; genes expressed in ≥5% of cells) run on Visium HD cell types and ligand–receptor genes constrained to the spatially defined sinoatrial-node niche identified with TissueTypist
- **Difference from the skill's script**: Cells were restricted to an annotated tissue niche (TissueTypist) rather than to a fixed radius around a target cell type, and the native CellPhoneDB v5 statistical method was used instead of LIANA's CellPhoneDB re-implementation; rows and columns are transposed relative to li.pl.dotplot.
- **Source**: Cranley et al. Dynamics of human cardiogenesis and its disruption in trisomy 21. *Nature* **658**, 1260–1271 (2026). [doi:10.1038/s41586-026-11125-y](https://doi.org/10.1038/s41586-026-11125-y), Fig. 3j, CC BY 4.0. Cropped and downscaled, content unchanged.

#### F2-2 · Marečková et al., *Nature Genetics* 2024, Extended Data Fig. 9c

![Marečková et al., Nature Genetics 2024 Extended Data Fig. 9c](gallery/published/f_ligrec_2_Mareckova2024_ExtDataFig9c.jpg)

- **Platform and tissue**: scRNA-seq/snRNA-seq atlas; cell types were assigned to spatial microenvironments from prior knowledge, smFISH or cell2location deconvolution of Visium spots; Human endometrium (vascular niche: endothelial, perivascular, macrophage and uterine NK cells)
- **What it shows**: A dot plot of ligand–receptor pairs (rows, grouped as recruitment or pro-angiogenic) against sender→receiver cell-type pairs of the endometrial vascular niche (columns). Dot size is the mean expression of the interacting partners, colour the scaled mean expression (viridis), and a red ring marks significant interactions in which one partner is differentially expressed.
- **What the authors concluded**: Endothelial and perivascular cells express extracellular-matrix proteins, chemokines (CCL14, CCL23, CCL26) and CSF1 that could recruit and support macrophages and uterine NK1 cells, while macrophages return pro-angiogenic VEGF-family signals, pointing to immune–vascular crosstalk in endometrial regeneration.
- **Method used by the authors**: CellPhoneDB v4.0.0 DEG-based method; interactions kept only if partners are expressed in ≥10% of cells, the two cell types share a manually defined spatiotemporal endometrial microenvironment, and at least one partner is differentially expressed
- **Difference from the skill's script**: Spatial restriction was imposed by assigning cell types from dissociated data to co-localisation microenvironments and significance comes from differential expression, not from permutation testing on cells within a measured radius in imaging-based data.
- **Source**: Marečková et al. An integrated single-cell reference atlas of the human endometrium. *Nature Genetics* **56**, 1925–1937 (2024). [doi:10.1038/s41588-024-01873-w](https://doi.org/10.1038/s41588-024-01873-w), Extended Data Fig. 9c, CC BY 4.0. Cropped and downscaled; a corner of the neighbouring panel b blanked.

#### F2-3 · Gu et al., *Nature* 2024, Fig. 5a

![Gu et al., Nature 2024 Fig. 5a](gallery/published/f_ligrec_3_Gu2024_Fig5a.png)

- **Platform and tissue**: NICHE-seq (two-photon photo-activation of cells in defined tissue niches followed by 10x scRNA-seq); Mouse caecum/colon, Helicobacter hepaticus-colonised: lamina propria (LP) and lymphoid aggregate (LA) microniches
- **What it shows**: Two CellPhoneDB dot plots, one per spatial niche (LP left, LA right), with ligand–receptor pairs as rows and sender→receiver pairs involving effector Treg cells as columns. Dot size is −log10 P value and colour is the log2 mean expression of the two partner molecules.
- **What the authors concluded**: In the lamina propria effector Treg cells are predicted to interact mainly with CD206+ and IL-1β+ macrophages (for example CCR2/CCR5 with CCL7/CCL8, CSF1R–CSF1), whereas in lymphoid aggregates they connect to dendritic cells and ILC3s (for example CXCR3–CXCL9, ICAM1–ITGAL), so the niche determines the partners and signals Treg cells receive.
- **Method used by the authors**: CellPhoneDB (default parameters) run separately on cells recovered from each photo-labelled niche (LP, LA); only cell types with >30 cells per region, unique pairs with P < 0.01, MHCII interactions excluded
- **Difference from the skill's script**: Proximity was fixed experimentally by photo-labelling cells inside a niche before dissociation rather than computationally by selecting cells within a radius of a target cell type on Xenium/CosMx/HD, and CellPhoneDB itself was run rather than LIANA's implementation.
- **Source**: Gu et al. Immune microniches shape intestinal Treg function. *Nature* **628**, 854–862 (2024). [doi:10.1038/s41586-024-07251-0](https://doi.org/10.1038/s41586-024-07251-0), Fig. 5a, CC BY 4.0. Cropped and downscaled; only the two dot plots of panel a; the schematic below them is not included.

<a id="f_commot"></a>

## F3 · Direction of signalling (COMMOT)

**Scripts**: [`scripts/F_communication/commot_flow.py`](../scripts/F_communication/commot_flow.py)

**Pipelines**: optional in P1 and P2; one sample at a time; needs a separate `commot` environment

**Key code**

```python
lr_table = ct.pp.ligand_receptor_database(species=cfg["species"], signaling_type="Secreted Signaling", database="CellChat")
lr_table = ct.pp.filter_lr_database(lr_table, adata, min_cell_pct=0.05)
ct.tl.spatial_communication(adata, database_name="cellchat", df_ligrec=lr_table, dis_thr=200, heteromeric=True, pathway_sum=True)
ct.tl.communication_direction(adata, database_name="cellchat", pathway_name=pathway, k=5)
ct.pl.plot_cell_communication(adata, database_name="cellchat", pathway_name=pathway, plot_method="grid", background="cluster", clustering="niche", ...)
```

**Outputs** (all under `results/`)

- `commot_<pathway>.png`: one flow map per pathway, background coloured by niche
- `obsm['commot-cellchat-sum-sender' / '-receiver']`: sending and receiving strength per spot

### Example output (simulated data)

This step needs a separate `commot` environment and has not been tested in this skill (see Testing in the README), so no example output is shown.

### What the figure answers

The two previous steps answer where ligand and receptor are co-expressed; this one adds the direction in which the signal travels. COMMOT matches ligand sources to receptor sinks by optimal transport under a maximum signalling distance, and draws arrows or streamlines on the section. Arrows point from sending to receiving regions; dense, coherent arrows mark regions with a clear flow. Papers use the figure to support directed statements such as 'this cell type signals towards that region'. The direction is inferred from expression and distance, not measured, and the method runs on one sample at a time.

### Matching figures in published papers

#### F3-1 · Cang et al., *Nature Methods* 2023, Fig. 5a,b

![Cang et al., Nature Methods 2023 Fig. 5a,b](gallery/published/f_commot_1_Cang2023_Fig5ab.png)

- **Platform and tissue**: Visium (10x Genomics); Human breast cancer (3,798 spots)
- **What it shows**: Panel a overlays a grid of black arrows on the H&E image, each arrow giving the inferred local direction of midkine (MK) signalling. Panel b shows the same section with each spot coloured by the amount of midkine signal it receives (blue low to red high).
- **What the authors concluded**: Midkine was the most active pathway in this tumour section and showed a clear spatial directionality with distinct signal-receiving regions; the received-signal map was then used as the covariate to find genes whose expression depends on midkine signalling.
- **Method used by the authors**: COMMOT (collective optimal transport) cell–cell communication inference followed by its signalling-direction vector field, for the midkine (MK) pathway; this is the method's own paper
- **Difference from the skill's script**: Same approach (COMMOT communication direction drawn as a grid vector field), drawn over the H&E image instead of over clusters.
- **Source**: Cang et al. Screening cell–cell communication in spatial transcriptomics via collective optimal transport. *Nature Methods* **20**, 218–228 (2023). [doi:10.1038/s41592-022-01728-4](https://doi.org/10.1038/s41592-022-01728-4), Fig. 5a,b, CC BY 4.0. Cropped and downscaled, content unchanged.

#### F3-2 · Erickson et al., *Nature Genetics* 2026, Fig. 7c

![Erickson et al., Nature Genetics 2026 Fig. 7c](gallery/published/f_commot_2_Erickson2026_Fig7c.jpg)

- **Platform and tissue**: Stereo-seq (the legend of this panel does not name the platform; Stereo-seq was the study's main spatial dataset and COMMOT was run on all spatial datasets); Human embryonic face, post-conception week 6
- **What it shows**: Two facial tissue sections with positions coloured by selected cell types (FOX+ mesenchyme, neurons, chondrocytes, NPCs, osteoblasts, other) and overlaid with a grid of arrows for neuregulin (NRG, left) and pleiotrophin (PTN, right) signalling. Arrow direction and length give the direction and magnitude of the COMMOT signalling score.
- **What the authors concluded**: Neuregulin and pleiotrophin signals are predicted to pass between peripheral neurons and several mesenchymal subtypes, which led the authors to propose, and then test in Neurog1-knockout mice, that peripheral neurons help fine-tune the shaping of the facial skeleton.
- **Method used by the authors**: COMMOT signalling activity and direction for the NRG and PTN pathways; cell types from CellTypist label transfer
- **Difference from the skill's script**: Same approach (COMMOT direction as a grid of arrows over cell-type colours), applied to Stereo-seq data.
- **Source**: Erickson et al. Atlas of cell types and regulatory elements underlying human facial diversity. *Nature Genetics* **58**, 2645–2659 (2026). [doi:10.1038/s41588-026-02748-y](https://doi.org/10.1038/s41588-026-02748-y), Fig. 7c, CC BY 4.0. Cropped and downscaled, content unchanged.

#### F3-3 · Kats et al., *Nature Communications* 2024, Fig. 3C

![Kats et al., Nature Communications 2024 Fig. 3C](gallery/published/f_commot_3_Kats2024_Fig3C.png)

- **Platform and tissue**: Visium (10x Genomics); Human SHH-medulloblastoma with germline TP53 mutation (Li–Fraumeni syndrome; sample LFS8, 3,983 spots)
- **What it shows**: Left: two maps of one tumour section with spots coloured blue-to-red by the midkine signal they emit (top) or receive (bottom), overlaid with streamlines whose arrowheads show the overall direction of signalling. Right: bar chart of the mean COMMOT communication score for the ten leading pathways in the same sample, midkine first.
- **What the authors concluded**: Midkine is the dominant cell–cell communication pathway in Li–Fraumeni medulloblastoma and is about twice as active as in sporadic tumours, which the authors interpret as an important route of communication between cell populations in these tumours.
- **Method used by the authors**: COMMOT with the built-in human CellChat ligand–receptor database; maximum communication distance set to five times the minimal spot-centre distance
- **Difference from the skill's script**: Same COMMOT workflow, but direction is drawn as streamlines over sender/receiver signal intensity rather than as a grid of arrows over clusters.
- **Source**: Kats et al. Spatio-temporal transcriptomics of chromothriptic SHH-medulloblastoma identifies multiple genetic clones that resist treatment and drive relapse. *Nature Communications* **15**, 10370 (2024). [doi:10.1038/s41467-024-54709-w](https://doi.org/10.1038/s41467-024-54709-w), Fig. 3C, CC BY 4.0. Cropped and downscaled, content unchanged.

<a id="g_cnv"></a>

## G1 · Spatial CNV: tumour versus normal regions and clone distribution

**Scripts**: [`scripts/G_special/cnv_infercnvpy.py`](../scripts/G_special/cnv_infercnvpy.py)

**Pipelines**: optional in P1–P4 (whole-transcriptome platforms); set `gtf` and `cnv_reference` in the config first

**Key code**

```python
cnv.io.genomic_position_from_gtf(cfg["gtf"], adata)
cnv.tl.infercnv(adata, reference_key="cell_type", reference_cat=cfg["cnv_reference"], window_size=250)
cnv.tl.pca(adata); cnv.pp.neighbors(adata); cnv.tl.leiden(adata, resolution=0.3); cnv.tl.cnv_score(adata)
cnv.pl.chromosome_heatmap(adata, groupby="cnv_leiden")
sq.pl.spatial_scatter(adata, color=["cnv_score", "cnv_leiden"], library_key="sample", spatial_key="spatial_um", shape=None)
```

**Outputs** (all under `results/`)

- `cnv_heatmap.png`: chromosome heat map grouped by CNV cluster
- `spatial_cnv.png`: CNV score and CNV clusters on the tissue
- `cnv_per_spot.csv`

### Example output (simulated data)

The simulated data have about 300 genes, too few to smooth along chromosomes, so no example output is shown; the step needs real whole-transcriptome data.

### What the figure answers

Tumour cells carry large copy-number changes that raise or lower the expression of neighbouring genes together, so CNV can be inferred from expression. Columns of the heat map are genes in chromosome order, rows are spots, red is gain and blue is loss; rows are clustered by CNV pattern and each cluster can be read as a clone. Putting the clones back on the section shows which regions are tumour and which are normal, and where each clone sits. The figure has two uses: it finds malignant regions without pathology annotation, and it shows the clonal structure inside the tumour, sometimes revealing regions that look normal but already carry CNVs. The result depends on the normal reference; tumour cells in the reference erase real CNVs.

### Matching figures in published papers

#### G1-1 · Erickson et al., *Nature* 2022, Fig. 3a,c,d

![Erickson et al., Nature 2022 Fig. 3a,c,d](gallery/published/g_cnv_1_Erickson2022_Fig3acd.jpg)

- **Platform and tissue**: Visium; Human prostate (section H2_1, mixed tumour and benign epithelium)
- **What it shows**: Panel a is a genome-wide inferred-CNV heat map: rows are Visium spots, columns are genes ordered along chromosomes 1-X, red marks inferred gain and blue inferred loss, and a side bar assigns each block of spots to clone A-G (MYC and PTEN loci are arrowed). Panels c and d put the same spots back on the H&E image, coloured by pathologist-consensus histology (benign, PIN, Gleason grade group) and by CNV clone respectively.
- **What the authors concluded**: Clones form spatially coherent patches that only partly follow histology. Clone C is made up of histologically benign glands yet already carries many of the copy-number changes seen in the adjacent cancer clones (including chromosome 8 and 10 events), so clonal CNV expansion precedes and crosses the histological tumour boundary.
- **Method used by the authors**: SpatialInferCNV (authors' R package wrapping inferCNV, with a histologically benign reference set of spots); spots grouped into clones A-G by hierarchical clustering of the inferred CNV profiles
- **Difference from the skill's script**: Authors ran R inferCNV per spot with a manually curated benign-spot reference and cut a hierarchical-clustering dendrogram into clones, whereas the toolkit uses infercnvpy with a normal reference cell type and Leiden clustering of the CNV matrix (cnv_leiden).
- **Source**: Erickson et al. Spatially resolved clonal copy number alterations in benign and malignant tissue. *Nature* **608**, 360–367 (2022). [doi:10.1038/s41586-022-05023-2](https://doi.org/10.1038/s41586-022-05023-2), Fig. 3a,c,d, CC BY 4.0. Cropped and downscaled; panel b blanked.

#### G1-2 · Hu et al., *Nature Genetics* 2024, Extended Data Fig. 10f-h

![Hu et al., Nature Genetics 2024 Extended Data Fig. 10f-h](gallery/published/g_cnv_2_Hu2024_ExtDataFig10fgh.jpg)

- **Platform and tissue**: Visium; Human clear cell renal cell carcinoma (tumours Y7_T and X98_T)
- **What it shows**: For two tumours, the Visium spots are drawn in tissue coordinates coloured by Seurat cluster (f, h left), next to heat maps of inferred copy-number score per spot along chromosomes 1-22 (blue loss, red gain), with rows grouped by the same clusters (g, h right). In h a dashed box links one spatial region to its block of rows in the heat map.
- **What the authors concluded**: In X98_T, loss of chromosome 9 is found in the region with the de-clear cell differentiated (DCCD, IM4-like) phenotype while the IM2-like region keeps a diploid chromosome 9, matching the snRNA-seq result; Y7_T shows no subclonal copy-number differences between its regions. The authors conclude that the DCCD shift is not strictly tied to subclonal SCNA events.
- **Method used by the authors**: SPATA2 runCnvAnalysis (infercnv-based) on Visium spots, with spatial data from a normal renal cortex sample as the reference; spots grouped by Seurat expression clusters
- **Difference from the skill's script**: Same inferCNV principle, but rows are grouped by expression (Seurat) clusters rather than by clusters of the CNV profile, the reference is a separate normal-tissue section rather than a normal cell type in the same data, and it is run in R via SPATA2.
- **Source**: Hu et al. Multi-omic profiling of clear cell renal cell carcinoma identifies metabolic reprogramming associated with disease progression. *Nature Genetics* **56**, 442–457 (2024). [doi:10.1038/s41588-024-01662-5](https://doi.org/10.1038/s41588-024-01662-5), Extended Data Fig. 10f-h, CC BY 4.0. Cropped and downscaled, content unchanged.

#### G1-3 · Russell et al., *Nature* 2024, Fig. 4c,d

![Russell et al., Nature 2024 Fig. 4c,d](gallery/published/g_cnv_3_Russell2024_Fig4cd.png)

- **Platform and tissue**: Slide-tags (spatially barcoded single nuclei; snRNA-seq + snATAC-seq multiome); Human melanoma lymph-node metastasis
- **What it shows**: Panel c plots the positions of nuclei from the two tumour expression clusters (tumour 1 and tumour 2) in the tissue section. Panel d is the inferCNV heat map (modified expression, blue 0.85 to red 1.15) along chromosomes 1-22, with rows grouped into non-tumour reference nuclei, tumour 2 and tumour 1.
- **What the authors concluded**: The two transcriptionally distinct tumour populations occupy separate compartments of the section and carry different inferred copy-number profiles (for example on chromosome 6), so they represent genetically distinct clones rather than just expression states.
- **Method used by the authors**: inferCNV v1.3.3 on the transcriptomes of spatially mapped nuclei (cutoff = 0.1, cluster_by_groups, denoise, HMM), with all nuclei not labelled as tumour used as the normal reference
- **Difference from the skill's script**: Single-nucleus resolution rather than spots, R inferCNV with HMM instead of infercnvpy, and rows grouped by expression-defined tumour clusters instead of Leiden clusters of the CNV matrix; the separate technology paper is not a Visium workflow.
- **Source**: Russell et al. Slide-tags enables single-nucleus barcoding for multimodal spatial genomics. *Nature* **625**, 101–109 (2024). [doi:10.1038/s41586-023-06837-4](https://doi.org/10.1038/s41586-023-06837-4), Fig. 4c,d, CC BY 4.0. Cropped and downscaled; panels c and d restacked.

<a id="g_svg"></a>

## G2 · Spatially variable genes (Moran's I)

**Scripts**: [`scripts/G_special/svg_moran.py`](../scripts/G_special/svg_moran.py)

**Pipelines**: P1–P7

**Key code**

```python
for sample in adata.obs["sample"].unique():                                   # 逐样本计算 / per sample
    sq.gr.spatial_neighbors(sub, spatial_key="spatial_um", coord_type="generic", n_neighs=6)
    sq.gr.spatial_autocorr(sub, mode="moran", genes=genes, n_perms=100, show_progress_bar=False)
summary = pd.DataFrame({"mean_I": moran_i.mean(axis=1), "n_samples_significant": significant.sum(axis=1)})
sq.pl.spatial_scatter(adata, color=summary.index[:6].tolist(), library_key="sample", spatial_key="spatial_um", shape=None)
```

**Outputs** (all under `results/`)

- `svg_moran.csv`: mean Moran's I per gene and the number of samples in which it is significant
- `svg_moran_<sample>.csv`
- `svg_top.png`: expression maps of the six top-ranked genes

### Example output (simulated data)

![The six genes with the highest Moran's I (one row per sample)](gallery/example/g_svg_P1_svg_top.png)

*`svg_top.png` (P1_lowres_scrna): The six genes with the highest Moran's I (one row per sample)*

### What the figure answers

Moran's I measures whether a gene's expression is similar at neighbouring positions: near 1 the expression forms patches, near 0 it is scattered at random. The figure draws the genes with the highest I on the section, one small map each. Check whether expression concentrates in a structure; top genes are often markers of an anatomical region or cell type. The value of the analysis is that it needs no clustering or annotation: the data say which genes have spatial structure, which can reveal gradients or small structures that clustering missed. The script computes I per sample and then summarises, so between-sample batch differences are not mistaken for spatial patterns.

### Matching figures in published papers

#### G2-1 · Ninh et al., *Nature* 2024, Fig. 1e,g,i,k,m

![Ninh et al., Nature 2024 Fig. 1e,g,i,k,m](gallery/published/g_svg_1_Ninh2024_Fig1egikm.jpg)

- **Platform and tissue**: Visium; Mouse heart, short-axis sections 3 days after myocardial infarction (wild type)
- **What it shows**: Panels e, g, i and k are tissue maps of two infarcted hearts coloured by expression of the interferon-stimulated genes Ifit1 and Rsad2 and by a summed ISG score, with magnified views of the border zone. Panel m ranks the 2,000 variable genes of each section by Moran's I (y axis) and labels where Ifit3, Rsad2, Ifit1 and Irf7 fall, with their values.
- **What the authors concluded**: Interferon-stimulated genes are among the most spatially autocorrelated genes in wild-type infarcts, forming discrete colonies of interferon-induced cells at the infarct border zone; the same genes lose this ranking and the colonies disappear in Irf3-deficient hearts (panel n of the same figure).
- **Method used by the authors**: Moran's I test statistic computed for the top 2,000 variable features of each section (genes ranked by Moran's I); the software used for Moran's I is not stated in the Methods; Sepal score used as an orthogonal check elsewhere in the paper
- **Difference from the skill's script**: Same statistic (Moran's I ranking followed by spatial maps of top genes), but restricted to 2,000 highly variable genes, shown per section rather than averaged across samples, and used to place a pre-chosen gene set in the ranking rather than to discover genes de novo.
- **Source**: Ninh et al. Spatially clustered type I interferon responses at injury borderzones. *Nature* **633**, 174–181 (2024). [doi:10.1038/s41586-024-07806-1](https://doi.org/10.1038/s41586-024-07806-1), Fig. 1e,g,i,k,m, CC BY 4.0. Cropped and downscaled, content unchanged.

#### G2-2 · Erickson et al., *Nature Genetics* 2026, Extended Data Fig. 5a,b

![Erickson et al., Nature Genetics 2026 Extended Data Fig. 5a,b](gallery/published/g_svg_2_Erickson2026_ExtDataFig5ab.jpg)

- **Platform and tissue**: Stereo-seq; Human embryonic face (post-conception week 6; mid-rostral, caudal and rostral frontal sections)
- **What it shows**: Panel a has one scatterplot per Stereo-seq section in which every gene is a point, x is its Moran's I on the expression (PCA) graph and y is its Moran's I on the spatial graph; genes with high spatial but low transcriptional autocorrelation are in red and listed. Panel b shows expression of six selected spatial genes (MSX1, PITX1, FOXC1, POSTN, CRABP1, FOXD1) on the mid-rostral section at bin 50, darker meaning higher.
- **What the authors concluded**: The comparison picks out 396 genes whose expression is tied to anatomical position rather than to cell type; these are enriched for transcription factors and craniofacial-disease genes and are interpreted as a positional code for facial mesenchyme.
- **Method used by the authors**: Squidpy (v1.2.2) Moran's I computed per section on the spatial neighbour graph and, separately, on the gene-expression (PCA) neighbour graph; the top 100 genes per section by the difference between spatial Moran's I and the square root of expression-graph Moran's I were kept as 'spatial genes'
- **Difference from the skill's script**: Same Squidpy Moran's I on the spatial graph, but the authors additionally compute Moran's I on the expression graph and rank by the contrast between the two, instead of ranking by mean spatial Moran's I across samples.
- **Source**: Erickson et al. Atlas of cell types and regulatory elements underlying human facial diversity. *Nature Genetics* **58**, 2645–2659 (2026). [doi:10.1038/s41588-026-02748-y](https://doi.org/10.1038/s41588-026-02748-y), Extended Data Fig. 5a,b, CC BY 4.0. Cropped and downscaled, content unchanged.

#### G2-3 · Palla et al., *Nature Methods* 2022, Fig. 4a-c

![Palla et al., Nature Methods 2022 Fig. 4a-c](gallery/published/g_svg_3_Palla2022_Fig4abc.jpg)

- **Platform and tissue**: Visium; Mouse brain, coronal section
- **What it shows**: Three tissue maps of the same Visium section, each spot coloured by expression (viridis colour bar) of one gene: Mobp and Nrgn, selected as spatially variable by Moran's I, and Krt18, a top-ranked gene by the Sepal method.
- **What the authors concluded**: The spatially variable genes show sharply localised patterns that coincide with anatomical clusters (fibre tract and hypothalamus for Mobp, hippocampal pyramidal layers for Nrgn, part of the lateral ventricle for Krt18), illustrating that spatial statistics add information beyond cluster marker genes. This is the method's own paper.
- **Method used by the authors**: Squidpy Moran's I spatial autocorrelation (panels a, b) and Squidpy's re-implementation of Sepal (panel c)
- **Difference from the skill's script**: Same approach (this is the Squidpy function the toolkit calls), shown for a single section without averaging Moran's I across samples; panel c uses Sepal rather than Moran's I.
- **Source**: Palla et al. Squidpy: a scalable framework for spatial omics analysis. *Nature Methods* **19**, 171–178 (2022). [doi:10.1038/s41592-021-01358-2](https://doi.org/10.1038/s41592-021-01358-2), Fig. 4a-c, CC BY 4.0. Cropped and downscaled, content unchanged.

<a id="g_hotspot"></a>

## G3 · Hotspots (Getis-Ord Gi*) and distances between hotspots

**Scripts**: [`scripts/G_special/hotspot_getis.py`](../scripts/G_special/hotspot_getis.py)

**Pipelines**: optional in P1–P7 (set `feature_a` and `feature_b` first)

**Key code**

```python
weights = KNN.from_array(adata.obsm["spatial_um"][in_sample], k=10)
gi = G_Local(adata.obs.loc[in_sample, feature].to_numpy(), weights, star=True, permutations=999)
label = np.where(gi.p_sim < 0.05, np.where(gi.Zs > 0, "hot", "cold"), "ns")
sq.pl.spatial_scatter(adata, color=[f"{feature_a}_hotspot", f"{feature_b}_hotspot"], library_key="sample", spatial_key="spatial_um", shape=None)
distance, _ = cKDTree(xy_of_B_hotspots).query(xy_of_A_hot_or_cold)             # A 的热/冷点到最近 B 热点的距离 / distance to nearest B hotspot
distances.boxplot(column=f"distance_to_{feature_b}_hot", by=feature_a)
```

**Outputs** (all under `results/`)

- `hotspot.png`: hotspots, coldspots and non-significant spots for the two features
- `hotspot_distance.png` / `.csv`: distance from A hotspots and coldspots to the nearest B hotspot

### Example output (simulated data)

![Hotspots and coldspots of fibroblast and tumour-cell proportion](gallery/example/g_hotspot_P1_hotspot.png)

*`hotspot.png` (P1_lowres_scrna): Hotspots and coldspots of fibroblast and tumour-cell proportion*

![Distance from fibroblast hotspots and coldspots to the nearest tumour hotspot](gallery/example/g_hotspot_P1_hotspot_distance.png)

*`hotspot_distance.png` (P1_lowres_scrna): Distance from fibroblast hotspots and coldspots to the nearest tumour hotspot*

### What the figure answers

A proportion or score map is a continuous colour scale, and what counts as 'high' is judged by eye. Gi* asks for each point whether its value together with its neighbours is significantly above (hotspot) or below (coldspot) the tissue-wide mean. The first plot marks the significant hotspots and coldspots; the second measures the distance from A hotspots to the nearest B hotspot and compares it with A coldspots. Papers use it for conclusions such as 'EMT hotspots lie closer to hypoxic regions than epithelial hotspots do'. The analysis turns 'are two features spatially related' into distance distributions that can be tested. A feature can be any one-number-per-point quantity: a cell-type proportion, a gene-set score, a CNV score.

### Matching figures in published papers

#### G3-1 · Withnell & Secrier, *Genome Biology* 2024, Fig. 2

![Withnell & Secrier, Genome Biology 2024 Fig. 2](gallery/published/g_hotspot_1_Withnell2024_Fig2.jpg)

- **Platform and tissue**: 10x Visium; Human breast cancer (12 slides)
- **What it shows**: Panel a overlays, on one Visium H&E section, the tumour spots and the significant hotspots of proliferation, epithelial (EPI), EMT, hypoxia and angiogenesis scores, with a zoom showing where EMT, hypoxic and angiogenic hotspots overlap. Panel b gives box plots of the distance from angiogenic (left) and hypoxic (right) hotspots to EMT hotspots, EPI hotspots, proliferation hotspots and the average tumour spot, pooled over 12 slides; c, e and f summarise the same distance comparisons, including distance to the tumour perimeter (d).
- **What the authors concluded**: EMT hotspots sit significantly closer to hypoxic and angiogenic hotspots than epithelial or proliferative hotspots or tumour spots in general do, whereas proliferative hotspots lie nearer epithelial hotspots; EMT hotspots are also closer to the tumour perimeter than epithelial hotspots (panels e, f).
- **Method used by the authors**: SpottedPy: Getis-Ord Gi* (PySAL implementation; 10 neighbouring spots, p < 0.05) on per-spot signature/cell-state scores within tumour spots, then shortest-path distance from each spot of one hotspot to the nearest spot of another hotspot; distance distributions compared statistically across slides.
- **Difference from the skill's script**: Same approach (this is the method the toolkit script follows: Getis-Ord Gi* hotspots per slide, nearest-hotspot distances, box plots).
- **Source**: Withnell & Secrier. SpottedPy quantifies relationships between spatial transcriptomic hotspots and uncovers environmental cues of epithelial-mesenchymal plasticity in breast cancer. *Genome Biology* **25**, 289 (2024). [doi:10.1186/s13059-024-03428-y](https://doi.org/10.1186/s13059-024-03428-y), Fig. 2, CC BY 4.0. Whole figure, downscaled only.

#### G3-2 · Miyoshi et al., *Nature Genetics* 2024, Fig. 7d,e

![Miyoshi et al., Nature Genetics 2024 Fig. 7d,e](gallery/published/g_hotspot_2_Miyoshi2024_Fig7de.png)

- **Platform and tissue**: 10x Visium (with Amylo-Glo and OC amyloid immunofluorescence on the same sections); Human postmortem prefrontal cortex (control, early AD, late AD, Down syndrome AD) and 5xFAD mouse brain (4-12 months)
- **What it shows**: Small-multiple tissue maps of Visium sections in which each spot is coloured by its amyloid hotspot score (Gi*), separately for OC fibrils and Amylo-Glo plaques; grey spots are not hotspots. Rows are diagnostic groups for human cortex (d) and ages 4, 6, 8 and 12 months for 5xFAD mice (e).
- **What the authors concluded**: Amyloid hotspots could be localised directly on the transcriptomic sections in both species (amyloid burden followed plaque stage in humans and age in 5xFAD mice), and the hotspot statistic was then used to define plaque- and fibril-associated gene signatures.
- **Method used by the authors**: Getis-Ord Gi* computed with the R package Voyager (v1.0.10) on per-spot amyloid area scores (Amylo-Glo dense plaques and OC diffuse fibrils) in each Visium sample; genes associated with the hotspot statistic were then found with monocle3 GLMs.
- **Difference from the skill's script**: Same statistic (Getis-Ord Gi*), but run in R with Voyager on an imaging-derived amyloid burden per spot and shown as a continuous hotspot score, with no hotspot-to-hotspot distance step.
- **Source**: Miyoshi et al. Spatial and single-nucleus transcriptomic analysis of genetic and sporadic forms of Alzheimer’s disease. *Nature Genetics* **56**, 2704–2717 (2024). [doi:10.1038/s41588-024-01961-x](https://doi.org/10.1038/s41588-024-01961-x), Fig. 7d,e, CC BY 4.0. Cropped and downscaled, content unchanged.

#### G3-3 · Saarenpää et al., *Nature Biotechnology* 2024, Fig. 3b,c

![Saarenpää et al., Nature Biotechnology 2024 Fig. 3b,c](gallery/published/g_hotspot_3_Saarenpaa2024_Fig3bc.jpg)

- **Platform and tissue**: Spatial metatranscriptomics (SmT) multimodal capture arrays, 55-um spots (16S/18S/ITS/poly-d(T) probes; Visium-style barcoded array); Arabidopsis thaliana leaves grown outdoors
- **What it shows**: Panel b maps the number of unique bacterial or fungal taxa per capture spot on two leaf sections. Panel c shows the matching hotspot maps: grid cells with a significant local G statistic are coloured red (hotspots) or blue (coldspots) by G value, and non-significant cells are grey.
- **What the authors concluded**: Bacteria and fungi are not spread evenly over the leaf but are concentrated in statistically significant hotspots, some of which are shared between the two kingdoms; the proportion of shared hotspots tracks the proportion of inter-kingdom interactions.
- **Method used by the authors**: Getis-Ord G statistic via localG in the R package spdep (v1.1.11) on a 2 x 2 gridded count matrix of summed reads of the 50 most abundant bacterial (16S) or fungal (ITS) genera; p values corrected with p.adjustSP (BH-FDR); maps drawn with tmap.
- **Difference from the skill's script**: Same statistic (local Getis-Ord G), computed in R (spdep::localG) on gridded microbial read counts instead of a cell-type or gene-set score, and followed by hotspot-overlap percentages instead of nearest-hotspot distances.
- **Source**: Saarenpää et al. Spatial metatranscriptomics resolves host–bacteria–fungi interactomes. *Nature Biotechnology* **42**, 1384–1393 (2024). [doi:10.1038/s41587-023-01979-2](https://doi.org/10.1038/s41587-023-01979-2), Fig. 3b,c, CC BY 4.0. Cropped and downscaled, content unchanged.

<a id="g_nmf"></a>

## G4 · NMF expression programs

**Scripts**: [`scripts/G_special/nmf_programs.py`](../scripts/G_special/nmf_programs.py)

**Pipelines**: P1–P4

**Key code**

```python
nmf = NMF(n_components=10, init="nndsvda", max_iter=500, random_state=cfg["seed"]).fit(fit_cells.X)   # log 标准化值，非负 / log-normalised, non-negative
usage = nmf.transform(expr.X); loadings = nmf.components_
top_genes = pd.DataFrame({p: loadings.loc[p].nlargest(20).index for p in programs})
sq.pl.spatial_scatter(adata, color=programs, library_key="sample", spatial_key="spatial_um", shape=None, cmap="magma")
sc.pl.matrixplot(adata, programs, groupby="niche", standard_scale="var", cmap="Reds")
```

**Outputs** (all under `results/`)

- `spatial_nmf.png`: tissue map of each program
- `nmf_top_genes.csv`: the 20 top-weighted genes of each program
- `nmf_by_niche.png`: program usage per niche

### Example output (simulated data)

![Tissue maps of ten NMF programs (two samples)](gallery/example/g_nmf_P1_spatial_nmf.png)

*`spatial_nmf.png` (P1_lowres_scrna): Tissue maps of ten NMF programs (two samples)*

![Program usage per niche](gallery/example/g_nmf_P1_nmf_by_niche.png)

*`nmf_by_niche.png` (P1_lowres_scrna): Program usage per niche*

### What the figure answers

Clustering assigns each spot to one group, but a spot can hold several cell types and states at once. NMF splits the expression matrix into programs: each program is a set of genes that vary together, and each spot has a usage for each program. Read it in two steps: see where each program lights up on the section, then look in `nmf_top_genes.csv` for the genes that drive it and name it accordingly ('fibrosis', 'hypoxia', 'interferon response'). `nmf_by_niche.png` links programs to niches and shows which functional programs are active in each microenvironment. The analysis is suited to finding functional states shared across cell types and continuous gradients.

### Matching figures in published papers

#### G4-1 · Franzén et al., *Nature Genetics* 2024, Fig. 2a,b,d

![Franzén et al., Nature Genetics 2024 Fig. 2a,b,d](gallery/published/g_nmf_1_Franzen2024_Fig2abd.jpg)

- **Platform and tissue**: Visium; Human lung, idiopathic pulmonary fibrosis and healthy control resections
- **What it shows**: Panel a is a heat map of scaled gene weights for the top five genes of each of 11 disease-associated factors, with a stacked bar of how the most factor-active spots split across control and IPF tissue grades. Panel b shows H&E crops next to spot maps coloured by factor activity (F4, F14, F5, F21, F9) in fibrotic, honeycombing and alveolar regions, plus a dot plot of mean activity and percent active spots per annotated histological region; panel d ranks the top 100 genes of factor F14 by gene weight.
- **What the authors concluded**: Eleven NMF factors are over-represented in IPF tissue and map to distinct pathology: F4 and F14 to dense fibrosis, F5 and F21 to honeycomb structures and F9 to alveolar regions of less remodelled tissue. F14, driven by collagens together with keratins such as KRT7 and KRT8, marks the fibroblastic-focus niche that the rest of the paper dissects.
- **Method used by the authors**: NMF of the Visium expression data into 30 factors with STUtility RunNMF (NNLM backend), computed jointly across the human samples
- **Difference from the skill's script**: Same idea (NMF on spot expression, spatial maps of factor activity, top genes, activity per annotated region), implemented in R with STUtility/NNLM on 30 factors instead of sklearn NMF on log-normalised data.
- **Source**: Franzén et al. Mapping spatially resolved transcriptomes in human and mouse pulmonary fibrosis. *Nature Genetics* **56**, 1725–1736 (2024). [doi:10.1038/s41588-024-01819-2](https://doi.org/10.1038/s41588-024-01819-2), Fig. 2a,b,d, CC BY 4.0. Cropped and downscaled; panels e and f and the letter of panel c blanked.

#### G4-2 · Das et al., *Nature* 2025, Extended Data Fig. 2g

![Das et al., Nature 2025 Extended Data Fig. 2g](gallery/published/g_nmf_2_Das2025_ExtDataFig2g.jpg)

- **Platform and tissue**: Visium; Mouse small intestine (Swiss rolls), standard diet versus LXR-agonist GW3965 diet, before injury (0 d.p.i.)
- **What it shows**: Left: H&E images of two Swiss-rolled small intestines and the matching Visium spot maps in which the three NMF programs are overlaid as red, green and blue channels. Right: heat map of gene weights for the top 20 genes of each program, annotated as immune/epithelial, muscle and intestinal epithelial cells.
- **What the authors concluded**: The three programs separate immune-rich patches, muscle and epithelium, and their spatial distribution looks alike in mice on the standard and the LXR-agonist diet, which the authors use to argue that LXR activation does not overtly change tissue composition at steady state.
- **Method used by the authors**: Non-negative matrix factorization with the cNMF Python package on the Visium data (three programs shown)
- **Difference from the skill's script**: Uses consensus NMF (cNMF) and overlays three programs in one RGB composite per section, rather than a single sklearn NMF run with one magma-coloured map per program and a per-niche matrix plot.
- **Source**: Das et al. Liver X receptor unlinks intestinal regeneration and tumorigenesis. *Nature* **637**, 1198–1206 (2025). [doi:10.1038/s41586-024-08247-6](https://doi.org/10.1038/s41586-024-08247-6), Extended Data Fig. 2g, CC BY 4.0. Cropped and downscaled, content unchanged.

#### G4-3 · Townes & Engelhardt, *Nature Methods* 2023, Fig. 6a,b

![Townes & Engelhardt, Nature Methods 2023 Fig. 6a,b](gallery/published/g_nmf_3_Townes2023_Fig6ab.jpg)

- **Platform and tissue**: Visium; Mouse brain, anterior sagittal section
- **What it shows**: Panel a shows ten tissue maps, one per spatial factor, with each spot coloured by the square-root-transformed posterior mean of that factor (blue low, red high). Panel b shows, in the same layout, the expression of the top-loading gene for each factor (Igkc, Cck, Gpr88, Plp1, Gng4, Nptxr, S100a5, Hs3st2, Gad1, Ttr).
- **What the authors concluded**: Most spatial factors correspond to recognisable brain regions such as cerebral cortex, corpus callosum and choroid plexus, and the top gene of each factor reproduces that factor's spatial pattern, supporting the claim that nonnegative factors give an interpretable parts-based description of tissue.
- **Method used by the authors**: NSFH (nonnegative spatial factorization hybrid: Gaussian-process spatial factors plus nonspatial factors, fitted to counts) with 20 components, 10 spatial and 10 nonspatial; this is the method's own paper
- **Difference from the skill's script**: NSF models raw counts with a spatial Gaussian-process prior on the factors, so the factors are spatially smoothed, whereas the toolkit runs plain sklearn NMF on log-normalised expression without using coordinates (the paper's nonspatial PNMF baseline is the closer analogue).
- **Source**: Townes & Engelhardt. Nonnegative spatial factorization applied to spatial genomics. *Nature Methods* **20**, 229–238 (2023). [doi:10.1038/s41592-022-01687-w](https://doi.org/10.1038/s41592-022-01687-w), Fig. 6a,b, CC BY 4.0. Cropped and downscaled, content unchanged.

<a id="g_subtype"></a>

## G5 · Spatial subtypes of one cell type by microenvironment

**Scripts**: [`scripts/G_special/nmf_subtype.py`](../scripts/G_special/nmf_subtype.py)

**Pipelines**: optional in P3–P7 (set `target_cell_type` first)

**Key code**

```python
target = adata[adata.obs["cell_type"] == target_cell_type].copy()
composition = pd.DataFrame(target.obsm["nhood_composition"], index=target.obs_names)       # 来自 niche_composition.py / from niche_composition.py
target.obsm["X_nhood_nmf"] = NMF(n_components=5, init="nndsvda", max_iter=500).fit_transform(composition)
sc.pp.neighbors(target, use_rep="X_nhood_nmf"); sc.tl.leiden(target, resolution=0.3, key_added="spatial_subtype")
composition.groupby(target.obs["spatial_subtype"]).mean().plot(kind="bar", stacked=True)
sc.tl.rank_genes_groups(target, groupby="spatial_subtype", method="wilcoxon")
sq.pl.spatial_scatter(target, color="spatial_subtype", library_key="sample", spatial_key="spatial_um", shape=None)
```

**Outputs** (all under `results/`)

- `subtype_nhood.png`: neighbour composition of each subtype
- `spatial_subtype.png`: subtypes on the tissue
- `subtype_markers.csv`: differential genes between subtypes
- `subtype_by_condition.csv`: subtype share per group

### Example output (simulated data)

![Neighbour composition of each fibroblast spatial subtype. The simulated data are small and the default settings give 15 subtypes; on real data tune `n_components` and `subtype_resolution` from this plot](gallery/example/g_subtype_P5_subtype_nhood.png)

*`subtype_nhood.png` (P5_imaging_scrna): Neighbour composition of each fibroblast spatial subtype. The simulated data are small and the default settings give 15 subtypes; on real data tune `n_components` and `subtype_resolution` from this plot*

![Fibroblast spatial subtypes on the tissue](gallery/example/g_subtype_P5_spatial_subtype.png)

*`spatial_subtype.png` (P5_imaging_scrna): Fibroblast spatial subtypes on the tissue*

### What the figure answers

Cells of one type, fibroblasts for example, have very different neighbours beside a tumour and beside a vessel. This step takes only the target cells, groups them into spatial subtypes by what surrounds them, and then asks whether the subtypes differ in expression. The stacked bars show what the neighbours of each subtype are made of and give it a name ('tumour-adjacent', 'immune-adjacent'); the tissue map shows where each subtype sits; the differential-gene table answers whether a different position comes with a different function. Papers use this kind of analysis to show that cell state is shaped by the microenvironment, for example spatial CAF subtypes. Published implementations vary (clustering on neighbour expression, a two-way split by proximity to one cell type); openly licensed examples that run NMF on neighbour composition are rare, and the three panels below are the closest.

### Matching figures in published papers

#### G5-1 · Fu et al., *Genome Biology* 2024, Fig. 6a-c

![Fu et al., Genome Biology 2024 Fig. 6a-c](gallery/published/g_subtype_1_Fu2024_Fig6abc.png)

- **Platform and tissue**: scRNA-seq placed in space with a 10x Visium reference (scHolography reconstruction); Human foreskin skin (dermal fibroblast-lineage cells)
- **What it shows**: Panel a: 3D reconstruction of the skin with dermal cells shown as one type (left) and split into four spatial neighbourhoods Dermal_1-4 (right). Panel b: stacked bars of the cell-type composition associated with each of the four dermal groups (basal, suprabasal, endothelial, immune, the dermal groups themselves, etc.). Panel c: heat map of the top 10 differentially expressed genes of each group, computed on the summed neighbour expression.
- **What the authors concluded**: Dermal cells that expression-only clustering does not separate this way split into four spatially defined groups with distinct neighbours and transcriptomes, which the authors identify as papillary fibroblasts, reticular fibroblasts, vessel/pericyte-associated dermal cells and pericytes.
- **Method used by the authors**: scHolography findSpatialNeighborhood: for every dermal cell the scRNA-seq counts of its inferred spatial neighbours (stable-matching neighbours, SMNs) are summed, normalised with SCTransform, reduced by PCA and clustered by K-means with the cluster number chosen by silhouette coefficient; marker genes per neighbourhood from Seurat FindAllMarkers.
- **Difference from the skill's script**: Clusters the summed expression of each cell's neighbours with K-means, on positions inferred from scRNA-seq plus Visium, whereas the toolkit runs NMF on measured neighbour cell-type composition; this is also the method's own paper.
- **Source**: Fu et al. scHolography: a computational method for single-cell spatial neighborhood reconstruction and analysis. *Genome Biology* **25**, 164 (2024). [doi:10.1186/s13059-024-03299-3](https://doi.org/10.1186/s13059-024-03299-3), Fig. 6a-c, CC BY 4.0. Cropped and downscaled, content unchanged.

#### G5-2 · McGregor et al., *Nature* 2026, Fig. 4b

![McGregor et al., Nature 2026 Fig. 4b](gallery/published/g_subtype_2_McGregor2026_Fig4b.png)

- **Platform and tissue**: Xenium; Human intestinal tissue with Crohn's disease fistulae (53 sections)
- **What it shows**: Heat map restricted to one cell type, FAS fibroblasts. Rows are the cell type found next to the FAS cells (neurons, epithelium, endothelium, T cells, macrophages, neutrophils, B cells, plasma cells, muscularis and others); columns are 26 genes; colour is the relative expression of the gene in FAS cells with that neighbour.
- **What the authors concluded**: FAS fibroblasts adjust their programme to their immediate neighbours: next to epithelium they raise WNT5A, WNT5B, NRG1 and F3, resembling crypt-supporting telocytes and suggesting support of focal re-epithelialisation of the tract, while those near B cells express more CXCL13 and those near neutrophils more CXCL1 and CXCL2.
- **Method used by the authors**: Per the legend: expression of fistula-associated stromal (FAS) cells aggregated and scaled according to which other cell types are present in each FAS cell's local spatial neighbourhood. The exact grouping procedure for this panel is not stated in the text I could find (the paper's co-localisation analysis uses each cell's 30 nearest spatial neighbours).
- **Difference from the skill's script**: Fibroblasts are grouped one neighbouring cell type at a time and only the gene-expression heat map is shown; there is no NMF on the composition matrix, no discrete subtype label and no subtype map.
- **Source**: McGregor et al. Spatial fibroblast niches define Crohn’s fistulae. *Nature* **649**, 703–712 (2026). [doi:10.1038/s41586-025-09744-y](https://doi.org/10.1038/s41586-025-09744-y), Fig. 4b, CC BY 4.0. Cropped and downscaled, content unchanged.

#### G5-3 · Klughammer et al., *Nature Medicine* 2024, Fig. 6d-f

![Klughammer et al., Nature Medicine 2024 Fig. 6d-f](gallery/published/g_subtype_3_Klughammer2024_Fig6def.png)

- **Platform and tissue**: MERFISH (cell-segmented); Human metastatic breast cancer biopsies
- **What it shows**: Panel d: spatial scatter of malignant cells only, for each biopsy, blue if the cell shares a bin with a T/NK cell and orange if not, biopsies ordered from high to low T/NK content. Panel e: binary heat maps marking, per biopsy, which genes are among the top 10 up-regulated in T/NK-near or T/NK-far malignant cells. Panel f: volcano plot of the pooled comparison. Stray labels from the panel above were blanked out in the crop.
- **What the authors concluded**: T/NK-containing bins form patches whatever the overall infiltration level. Malignant cells near T/NK cells express more MHC class I and II genes and luminal keratins, whereas those away from T/NK cells up-regulate SOX4, so immune-engaged and immune-avoiding malignant cells coexist within one biopsy.
- **Method used by the authors**: Tissue tiled into 100 x 100 micrometre bins; each malignant cell labelled by whether its bin contains at least one T/NK cell; differential expression between the two groups per biopsy and pooled (two-sided Wilcoxon test, Benjamini-Hochberg correction).
- **Difference from the skill's script**: A two-group rule (T/NK cell present or absent in the cell's 100-micrometre bin) replaces NMF on the full neighbour-composition matrix, and no neighbour-composition bars are drawn.
- **Source**: Klughammer et al. A multi-modal single-cell and spatial expression map of metastatic breast cancer biopsies across clinicopathological features. *Nature Medicine* **30**, 3236–3249 (2024). [doi:10.1038/s41591-024-03215-z](https://doi.org/10.1038/s41591-024-03215-z), Fig. 6d-f, CC BY 4.0. Cropped and downscaled; stray labels from panel c blanked.

<a id="g_tendency"></a>

## G6 · Spatial trend: change with distance from a boundary

**Scripts**: [`scripts/G_special/spatial_tendency_soapy.py`](../scripts/G_special/spatial_tendency_soapy.py)

**Pipelines**: optional; one sample at a time; needs a separate `soapy` environment

**Key code**

```python
mask = sp.tl.get_mask_from_domain(adata, clusters="niche_1", KSize=35, cluster_key="niche")   # 中心区域，比如肿瘤核心 / centre region, e.g. tumour core
spearman = sp.tl.spearman_correlation(adata, mask, radius=1000, num=5)                        # 基因表达 ~ 到边界的距离 / expression ~ distance to boundary
sp.tl.spatial_tendency(adata, mask, radius=1000, location="out", frac=5)
sp.tl.gene_cluster(adata=adata, k=8, range_min=0.03, fdr=True, pvalue=0.05)
sp.pl.show_curves_cluster(adata)
```

**Outputs** (all under `results/`)

- `tendency_mask.png`: mask of the centre region
- `tendency_spearman.csv`: Spearman correlation between each gene and distance
- `tendency_gene_clusters.png`: gene trends clustered by curve shape

### Example output (simulated data)

This step needs a separate `soapy` environment and has not been tested in this skill (see Testing in the README), so no example output is shown.

### What the figure answers

Many biological questions are about distance from a structure: how immune cells change outward from the tumour boundary, or which genes rise away from a fibrotic focus. This step outlines a centre region, computes the distance of every spot to its boundary, fits how each gene (or cell proportion) changes with distance, and groups genes with similar curves. The x axis is distance and the y axis expression: genes that fall monotonically characterise the region itself or its immediate surroundings, and genes that peak at a given distance point to a transition band there. Papers use the analysis to define zones such as an 'invasive front' or 'border zone' and to find the genes that mark each zone.

### Matching figures in published papers

#### G6-1 · Wu et al., *Cell Research* 2023, Fig. 3e-g

![Wu et al., Cell Research 2023 Fig. 3e-g](gallery/published/g_tendency_1_Wu2023_Fig3efg.png)

- **Platform and tissue**: Stereo-seq (bin50, 25 um pseudo-spots); Human primary liver cancer (HCC/ICC) tumour margin, 16 patients
- **What it shows**: Line plots with error bars along eight distance bands running from distant tumour through the border to distant paratumour tissue. Panel e shows expression of immune checkpoint genes, f GSVA scores of cancer hallmarks, and g GSVA scores of metabolic pathways; each coloured line is one gene or pathway and asterisks mark significant differences between layers.
- **What the authors concluded**: Checkpoint genes and hypoxia, angiogenesis and EMT signatures peak in the first 250-um layer on the tumour side, and metabolic programmes switch sharply across the border; the authors therefore define a 500-um-wide invasive zone centred on the border as a distinct, locally immunosuppressive compartment.
- **Method used by the authors**: Authors' scanning and digitization model (SDM): the tumour border is traced, parallel 250-um layers are generated on the tumour and paratumour sides (plus a distant zone >= 2 mm away), each layer is split into 100 tiles, and gene expression (CPM) and GSVA hallmark/metabolic scores are averaged per layer; layers compared with Student's t-test.
- **Difference from the skill's script**: Uses fixed 250-um layers on both sides of the border and per-layer means with t-tests, not a continuous spot-to-boundary distance with polynomial/LOESS fits, per-gene Spearman correlation and trend clustering.
- **Source**: Wu et al. An invasive zone in human liver cancer identified by Stereo-seq promotes hepatocyte–tumor cell crosstalk, local immunosuppression and tumor progression. *Cell Research* **33**, 585–603 (2023). [doi:10.1038/s41422-023-00831-1](https://doi.org/10.1038/s41422-023-00831-1), Fig. 3e-g, CC BY 4.0. Cropped and downscaled, content unchanged.

#### G6-2 · Franzén et al., *Nature Genetics* 2024, Fig. 3c,d

![Franzén et al., Nature Genetics 2024 Fig. 3c,d](gallery/published/g_tendency_2_Franzen2024_Fig3cd.png)

- **Platform and tissue**: 10x Visium; Human idiopathic pulmonary fibrosis lung
- **What it shows**: Panel c shows spots of six sections coloured by radial distance from the niche regions and smoothed curves of inferred cell-type density against distance from the niche border (negative distances, shaded, lie inside the niche). Panel d lists the 20 genes most negatively and most positively correlated with distance, each with a colour tile for the correlation coefficient and a small fitted expression-versus-distance curve over 0-500 um.
- **What the authors concluded**: AT2 and transitional AT2 cells are most abundant just outside the aberrant basaloid niche, with transitional AT2 peaking closer to it, which fits a spatial AT2-to-transitional-to-basaloid trajectory; matrix-remodelling and fibrosis genes fall off with distance from the niche while alveolar and immunoglobulin genes rise.
- **Method used by the authors**: Radial distance of every spot from the border of the F14hi C0 (aberrant basaloid niche) region with semla::RadialDistance; Pearson correlation between distance (0-500 um) and expression for the 1,000 most variable genes (BH-adjusted), same for deconvolved cell-type densities; curves smoothed with a GAM (ggplot2 geom_smooth, y ~ s(x, bs = 'cs')).
- **Difference from the skill's script**: Near-identical logic (region mask, spot-to-border distance, smoothed expression-distance fit, per-gene correlation), but done in R with semla, using Pearson instead of Spearman and a GAM instead of polynomial/LOESS, and ranking genes by correlation instead of clustering them by trend.
- **Source**: Franzén et al. Mapping spatially resolved transcriptomes in human and mouse pulmonary fibrosis. *Nature Genetics* **56**, 1725–1736 (2024). [doi:10.1038/s41588-024-01819-2](https://doi.org/10.1038/s41588-024-01819-2), Fig. 3c,d, CC BY 4.0. Cropped and downscaled; a fragment of the neighbouring panel e blanked.

#### G6-3 · McGregor et al., *Nature* 2026, Fig. 1e,f

![McGregor et al., Nature 2026 Fig. 1e,f](gallery/published/g_tendency_3_McGregor2026_Fig1ef.png)

- **Platform and tissue**: 10x Xenium; Human intestinal fistula tissue from a Crohn's disease cohort (13 sections with a clearly identifiable fistula tract)
- **What it shows**: Panel e is a Xenium section with every cell coloured by its distance (um) from the annotated fistula tract edge. Panel f plots the density of five fistula-associated stromal (FAS) cell subtypes against distance to the fistula edge, averaged across 13 fistulae, with shaded bands for the s.e.m. across sections.
- **What the authors concluded**: The FAS subtypes are arranged in consistent concentric zones: lesion-adjacent and cycling cells line the lumen, active-lesion-core cells lie just beneath, and fibrotic-outer-zone cells sit deeper in the stroma, with the gradients reproducible across fistulae.
- **Method used by the authors**: Fistula tract edges annotated manually in Xenium Explorer and converted to sf polygons; distance of each cell centroid to the nearest polygon edge with sf::st_distance; per-donor kernel density of each cell type along distance (R density()), plotted as mean +/- s.e.m.; distance-varying genes tested with negative binomial GAMs (shown in Extended Data Fig. 5h-j).
- **Difference from the skill's script**: Single-cell (Xenium) distances to a manually drawn boundary summarised as kernel-density curves of cell-type abundance (and GAMs for genes), not spot-level polynomial/LOESS fits with Spearman correlation and trend clustering.
- **Source**: McGregor et al. Spatial fibroblast niches define Crohn’s fistulae. *Nature* **649**, 703–712 (2026). [doi:10.1038/s41586-025-09744-y](https://doi.org/10.1038/s41586-025-09744-y), Fig. 1e,f, CC BY 4.0. Cropped and downscaled; a colour bar belonging to panels c and d blanked.
