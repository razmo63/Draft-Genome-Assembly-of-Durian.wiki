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

## Visualizing RNA-Seq Alignments: Quality Control in the IGV Browser

The alignment of RNA-seq reads to chromosome 6, guided by the reference obtained from PacBio sequencing output, unveils varying patterns of read mapping across different samples. While some samples exhibit robust read coverage throughout chromosome 6, others reveal regions with no mapped reads. This disparity suggests potential challenges in the sequencing and mapping process, possibly influenced by factors such as RNA quality, library preparation issues, sequencing depth, and biological variability.

<img width="1792" alt="Screenshot 2024-05-10 at 12 52 59" src="https://github.com/razmo63/Draft-Genome-Assembly-of-Durian/assets/80285099/131d2f18-a68e-463e-9031-a453da2bdc27">


<img width="1400" alt="image" src="https://github.com/razmo63/Draft-Genome-Assembly-of-Durian/assets/80285099/95942ecf-df28-4021-a8d5-5df7c58e6cd3">


## Differential Expression Analysis

After performing a regularized log transformation, using rlog() on the count data stored in a DESeqDataSet for unbiased comparisons of samples, as the plot below shows, the data are not normally distributed. Therefore, for the correlation plot, the Spearman method was used.

![Rplot04](https://github.com/razmo63/Draft-Genome-Assembly-of-Durian/assets/80285099/4e8da3e7-90ea-4bea-af5a-642d09eef85b)

The heatmap depicted below illustrates the grouping of samples based on Spearman correlation. It showcases the cohesive clustering of samples according to Tissue, Organ, and Cultivar categories. This visualization offers insight into the relationships and associations between these factors within the dataset.
As observed in the plot, Musang_king (MSK) samples from Leaf, Root, and Stem tissues cluster together, forming a distinct group. Conversely, Musang_king (MSK) samples from the Aril tissue are grouped with samples from Monthong (MT), which also originate from the Aril tissue. This clustering pattern highlights the distinct expression profiles of Musang_king samples across different tissue types, with an interestingly similarity between Aril samples of Musang_king and Monthong.

![Rplot03](https://github.com/razmo63/Draft-Genome-Assembly-of-Durian/assets/80285099/c5b4c16b-bfb8-47f2-aa35-c54d0353abf4)

### Heatmap
Heatmap Illustrating how samples cluster based on the transformed values of the top 20 normalized read counts. Among these genes, the VEFS-box is of interest due to its role as part of the Suz12 protein, which belongs to the Polycomb Repressor Complex 2 and has a major role in chromatin architecture and accessibility. The distinct expression difference of this gene between fruit and non-fruit points out the potential gene regulatory mechanisms at the chromatin accessibility level. 

![image](https://github.com/razmo63/Draft-Genome-Assembly-of-Durian/assets/80285099/55c25413-d066-4716-a26b-1fba2e40880f)

### PCA plot
In the PCA plot, PC1, which accounts for most of the variance (73%), appears to separate samples based on the tissue of the origion (fruit vs. non-fruit) categories. However, in the case of Musang King, there were two samples from Aril. One of these samples clustered closely with other fruits, while the other sample was positioned closer to the fruits than non-fruits; however, its position can be indicative of an outlier. PC2, which explains only 10% of the variance, mainly shows variation between non-fruit samples.
 
![image](https://github.com/razmo63/Draft-Genome-Assembly-of-Durian/assets/80285099/75381af7-abd0-49d7-8c02-ccd01fecd1d8)

### Heatmap
This heatmap is based on the top 30 log2FC DEGs up-regulated in fruit vs non-fruit. it shows how samples from the two different tissues of origin are separated and form distinct blocks based the selected differentially expressed genes. These genes are highly expressed in fruit compared to non-fruit.

#### Gene "IPK" (Inositol Phosphate Kinase):
The gene "IPK" encodes Inositol Phosphate Kinase and appears to be cultivar-specific, with notably high levels of expression in MSK fruit. This kinase exhibits broad substrate specificity and plays a significant role in a variety of Inositol signaling pathways in both plants and animals.

#### APO RNA-binding Domain:
The APO RNA-binding domain functions primarily as an RNA-binding entity, characterized by conserved cysteine and histidine residues. This domain is structurally similar to zinc fingers and has the ability to bind zinc. An example of its function is seen in APO1, which is involved in the splicing of chloroplast group II introns, highlighting its role as a plant-specific, zinc-dependent RNA-binding domain.

#### DUF296.3: Plant and Prokaryote Conserved (PPC/DUF296) Domain:
The DUF296.3 domain is a conserved feature within the AHL plant transcription factor family. This domain is crucial for nuclear localization and facilitates interactions with other transcription factors. It is particularly significant in the context of drought stress response, an area of considerable economic and agricultural importance.

![Rplot03](https://github.com/razmo63/Draft-Genome-Assembly-of-Durian/assets/80285099/5e5465be-4d52-4afe-81da-a7de9d3cd7c5)

### MA-plot
These figure panels illustrates how log2 fold change varies with the mean of normalized counts. data Points with the adjusted p value < 0.1 are colored blue.
![Rplot05](https://github.com/razmo63/Draft-Genome-Assembly-of-Durian/assets/80285099/7c951fda-0d2e-43af-9dbe-743f4436ebb0)


### volcano plots
This plot illustrates the result of the differential gene expression analysis as a volcano plot for the Cultivar_Monthong vs Musang_King comparison. The up and down regulated genes in the Monthong cultivar are color-coded as red and blue respectively. the labeled genes are those with log2FC > 3 and  adjusted p-value < 1e-3.

![Rplot04](https://github.com/razmo63/Draft-Genome-Assembly-of-Durian/assets/80285099/bcd5bea2-fa2b-4848-8e70-1d0aade7c6bd) 

This plot illustrates the result of the differential gene expression analysis as a volcano plot for the Organ_fruit vs non_fruit comparison. The up and down regulated genes in the fruit tissue are color-coded as red and blue respectively. the labeled genes are those with log2FC > 5 and  adjusted p-value <  1e-10.

![Rplot05](https://github.com/razmo63/Draft-Genome-Assembly-of-Durian/assets/80285099/074429a7-a980-4ff0-a4d7-cdea58884a86)


### Discussion

The quality assessment of sample SRR6040095_scaffold_06's raw RNA-seq data revealed significant improvements post-trimming with Trimmomatic, as indicated by the second FastQC analysis. The shift towards higher quality scores, represented by a transition from red to green in the quality score distribution plot, reflects the successful removal of low-quality regions and adapter sequences. However, despite these improvements, some positional biases for certain nucleotides persisted even after trimming, suggesting potential underlying factors influencing sequence content.

Regarding genome assembly, both before and after refinement with Pilon, the assembly exhibited similar characteristics in terms of contig count, size distribution, and GC content. While the N50 value saw a slight reduction post-refinement, suggesting minor improvements in contiguity, the overall impact on assembly metrics was not substantial. These findings indicate that while Pilon refinement contributes to minor enhancements, it may not drastically alter assembly quality.

The absence of mapped reads in certain samples may stem from multiple factors. Poor RNA quality, attributable to degradation during sample handling or storage, may lead to inadequate sequencing success, resulting in regions with no mapped reads. Similarly, errors or inefficiencies during library preparation, such as insufficient RNA input or PCR amplification biases, might contribute to reduced mapping efficiency in some samples. Biological factors, such as tissue-specific gene expression or experimental treatments, can influence transcript abundance and mapping efficiency. Differences in gene expression between samples may result in varying read mapping patterns across the genome.

In the differential expression analysis, despite applying regularized log transformation for unbiased comparisons and utilizing Spearman correlation for non-normally distributed data, distinct clustering patterns emerged based on tissue, organ, and cultivar categories. Particularly noteworthy was the cohesive clustering of Musang_king samples across different tissues, with an intriguing similarity observed between Aril samples of Musang_king and Monthong. This suggests distinct expression profiles across tissue types, emphasizing the need for further investigation into tissue-specific gene expression patterns.

However, it's essential to note limitations encountered during the project. Despite multiple attempts with tools like Braker for gene annotation, pathways related to sulfur, ethylene, and lipids were not identified. This could be attributed to various factors such as the quality of raw data, RNA, and DNA sequences used, or potential challenges during the annotation step. Future efforts may benefit from refining data quality and exploring alternative annotation strategies to address these limitations effectively.
