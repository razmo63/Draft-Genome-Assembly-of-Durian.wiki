## Quality Check with FastQC

After conducting quality assessment using FastQC on the raw RNA-seq data for sample SRR6040095_scaffold_06, the data underwent trimming with Trimmomatic. Subsequently, a second FastQC analysis was performed to assess the impact of trimming on the data quality.

The improvement in per base sequence quality, indicated by a shift towards higher quality scores, is evident in the FastQC report after trimming. This enhancement is visually represented by a transition of the quality score distribution plot from red (indicating poor quality) to green (indicating good quality) across the majority of bases. This shift towards higher quality scores reflects the successful removal of low-quality regions and adapter sequences during the trimming process, thereby enhancing the overall quality and reliability of the RNA-seq data.

The sequence content across all bases plots show nucleotide positional distributions in reads. It is expected that after trimming and adaptor removal, the four nucleotides occur randomly at equal proportions for any given position, resulting in an almost equal distribution for the four nucleotides across the positions. However, here we observed some positional biases for certain nucleotides either before or after trimming.For example,even after trimming in positions 7 and 67, T is overrepresented, and in positions 30 and 72, C is underrepresented. 

**RNAseq (SRR6040095_scaffold_06)**

<img width="1000" alt="image" src="https://github.com/razmo63/genome_project/assets/80285099/ac9c4354-86e4-4fa6-8800-1c110f902f7a">


## Assembly Quality Assessment 

The Quast analysis provides insights into the quality and characteristics of the genome assembly before and after refinement with Pilon:

**Before Pilon:**

* Total number of contigs: 549
* Total length of all contigs: 34,254,403 bp
* Largest contig size: 1,601,773 bp
* GC content: 31.01%
* N50: 449,885 bp
* N75: 70,891 bp
* Number of contigs longer than 50,000 bp: 76

**After Pilon (refined_assembly):**

* Total number of contigs: 549
* Total length of all contigs: 34,211,308 bp
* Largest contig size: 1,598,448 bp
* GC content: 30.99%
* N50: 448,585 bp
* N75: 70,868 bp
* Number of contigs longer than 50,000 bp: 76

Both before and after Pilon refinement, the assembly exhibits similar characteristics in terms of contig count, size distribution, and GC content. The N50 value, representing the contig length where half of the assembly length is contained in contigs of this size or larger, was reduced by 1300 bp.These results suggest that while Pilon refinement may not drastically alter assembly metrics, it likely contributes to minor improvements in contiguity and overall assembly quality.

<img width="1600" alt="image" src="https://github.com/razmo63/genome_project/assets/80285099/6317a0c6-3270-454f-b1f3-c6dd2ea433fd">


## Differential Expression Analysis

After performing a regularized log transformation, using rlog() on the count data stored in a DESeqDataSet for unbiased comparisons of samples, as the plot below shows, the data are not normally distributed. Therefore, for the correlation plot, the Spearman method was used.

![Rplot04](https://github.com/razmo63/Draft-Genome-Assembly-of-Durian/assets/80285099/4e8da3e7-90ea-4bea-af5a-642d09eef85b)

The heatmap depicted below illustrates the grouping of samples based on Spearman correlation. It showcases the cohesive clustering of samples according to Tissue, Organ, and Cultivar categories. This visualization offers insight into the relationships and associations between these factors within the dataset.
As observed in the plot, Musang_king (MSK) samples from Leaf, Root, and Stem tissues cluster together, forming a distinct group. Conversely, Musang_king (MSK) samples from the Aril tissue are grouped with samples from Monthong (MT), which also originate from the Aril tissue. This clustering pattern highlights the distinct expression profiles of Musang_king samples across different tissue types, with an interestingly similarity between Aril samples of Musang_king and Monthong.

![Rplot03](https://github.com/razmo63/Draft-Genome-Assembly-of-Durian/assets/80285099/c5b4c16b-bfb8-47f2-aa35-c54d0353abf4)

### Heatmap
Heatmap Illustrating how samples cluster based on the transformed values of the top 20 normalized read counts.  

![Rplot01](https://github.com/razmo63/Draft-Genome-Assembly-of-Durian/assets/80285099/cd028299-0b1a-40ee-b539-88455c97fc52)

### PCA plot
In the PCA plot, PC1, which accounts for most of the variance (73%), appears to separate samples based on the tissue of the origion (fruit vs. non-fruit) categories. However, in the case of Musang King, there were two samples from Aril. One of these samples clustered closely with other fruits, while the other sample was positioned closer to the fruits than non-fruits; however, its position can be indicative of an outlier. PC2, which explains only 10% of the variance, mainly shows variation between non-fruit samples.
 
![image](https://github.com/razmo63/Draft-Genome-Assembly-of-Durian/assets/80285099/75381af7-abd0-49d7-8c02-ccd01fecd1d8)

### Heatmap
This heatmap is based on the top 30 log2FC DEGs up-regulated in fruit vs non-fruit. it shows how samples from the two different tissues of origin are separated and form distinct blocks based the selected differentially expressed genes. Upon closer inspection, gene "3062_g" seems to be also cultivar-specific, with very high expression in MSK fruit. This gene is described as "Inositol phosphate kinase with a broad substrate specificity", according to eggnog functional annotation. and this kinase seems to play a vast range of roles in Inositol signalling pathways in plants as well as animals. 

![Rplot07](https://github.com/razmo63/Draft-Genome-Assembly-of-Durian/assets/80285099/b29e5887-8211-4af3-b5d4-8e687197ca4d)

### MA-plot
These figure panels illustrates how log2 fold change varies with the mean of normalized counts. data Points with the adjusted p value < 0.1 are colored blue.
![Rplot05](https://github.com/razmo63/Draft-Genome-Assembly-of-Durian/assets/80285099/7c951fda-0d2e-43af-9dbe-743f4436ebb0)


### volcano plots
This plot illustrates the result of the differential gene expression analysis as a volcano plot for the Cultivar_Monthong vs Musang_King comparison. The up and down regulated genes in the Monthong cultivar are color-coded as red and blue respectively. the labeled genes are those with log2FC > 3 and  adjusted p-value < 1e-3.

![Rplot06](https://github.com/razmo63/Draft-Genome-Assembly-of-Durian/assets/80285099/d3d07968-a87a-4831-bdbb-388b26a0d10b) 

This plot illustrates the result of the differential gene expression analysis as a volcano plot for the Organ_fruit vs non_fruit comparison. The up and down regulated genes in the fruit tissue are color-coded as red and blue respectively. the labeled genes are those with log2FC > 5 and  adjusted p-value <  1e-10.

![Rplot](https://github.com/razmo63/Draft-Genome-Assembly-of-Durian/assets/80285099/9fb4fcc8-b2d7-4098-8510-732bde899bf1)

 
