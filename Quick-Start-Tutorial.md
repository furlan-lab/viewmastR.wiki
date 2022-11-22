### Viewmaster for automated cell annotation ###
**1)**
load [Granja et. al](https://www.nature.com/articles/s41587-019-0332-7) healthy bone marrow dataset into monocle3
```{r}
mpal<-readRDS(file ="healthy_bone_marrow_greenleaf.rds")
plot_cells(mpal, color_cells_by = "BioClassification", label_cell_groups = F)+scale_color_manual(values = sfc(n = 26))
```
![](https://github.com/furlan-lab/viewmastR/blob/main/blob/MPAL_annotation.png)

**2)**
load [Setty et. al](https://www.nature.com/articles/s41587-019-0068-4) bone marrow object, convert to monocle3 object using viewmaster's helpful function 
```{r}
hca<-readRDS(file = "palantir_bm_r1.rds")
hca<-seurat_to_monocle3(hca, seu_rd = "tsne")
plot_cells(hca , color_cells_by = "cell_annotation", label_cell_groups = F)+scale_color_manual(values = sfc(10, scramble = F))
```
![](https://github.com/furlan-lab/viewmastR/blob/main/blob/palantir_annotation.png)
**3)**
Detect common variant genes between two cell data sets
```{r}
vg<-common_variant_genes(mpal, hca, top_n = 5000)
```
![](https://github.com/furlan-lab/viewmastR/blob/main/blob/shared_variant_genes.png)
**4)**
Use softmax regression for viewmaster. We will use the Greenleaf lab's healthy bone marrow object as as reference and transfer labels to test object
```{r}
view<-viewmaster(ref_cds  = mpal, query_cds = hca, ref_celldata_col = "BioClassification", selected_genes = vg, verbose=T, FUNC = "softmax_regression", tf_idf = F)

plot_cells(view, color_cells_by = "smr_celltype", label_cell_groups = F)+scale_color_manual(values = sfc(11))
```
![](https://github.com/furlan-lab/viewmastR/blob/main/blob/palantir_mpal_annotated.png)