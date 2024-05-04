## Quality Check with FastQC

After conducting quality assessment using FastQC on the raw RNA-seq data for sample SRR6040095_scaffold_06, the data underwent trimming with Trimmomatic. Subsequently, a second FastQC analysis was performed to assess the impact of trimming on the data quality.

The improvement in per base sequence quality, indicated by a shift towards higher quality scores, is evident in the FastQC report after trimming. This enhancement is visually represented by a transition of the quality score distribution plot from red (indicating poor quality) to green (indicating good quality) across the majority of bases. This shift towards higher quality scores reflects the successful removal of low-quality regions and adapter sequences during the trimming process, thereby enhancing the overall quality and reliability of the RNA-seq data.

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

Both before and after Pilon refinement, the assembly exhibits similar characteristics in terms of contig count, size distribution, and GC content. The N50 value, representing the contig length where half of the assembly length is contained in contigs of this size or larger, remained consistent before and after refinement. These results suggest that while Pilon refinement may not drastically alter assembly metrics, it likely contributes to minor improvements in contiguity and overall assembly quality.

<img width="1400" alt="image" src="https://github.com/razmo63/genome_project/assets/80285099/6317a0c6-3270-454f-b1f3-c6dd2ea433fd">


## Differential Expression Analysis

After performing a variance-stabilizing transformation on the count data stored in a DESeqDataSet for unbiased comparisons of samples, as the plot below shows, the data are not normally distributed. Therefore, for the correlation plot, the Spearman method was used.

![Rplot04](https://github.com/razmo63/Draft-Genome-Assembly-of-Durian/assets/80285099/4e8da3e7-90ea-4bea-af5a-642d09eef85b)

### The heatmap depicted below illustrates the grouping of samples based on Spearman correlation. It showcases the cohesive clustering of samples according to Tissue, Organ, and Cultivar categories. This visualization offers insight into the relationships and associations between these factors within the dataset.
As observed in the plot, Musang_king (MSK) samples from Leaf, Root, and Stem tissues cluster together, forming a distinct group. Conversely, Musang_king (MSK) samples from the Aril tissue are grouped with samples from Monthong (MT), which also originate from the Aril tissue. This clustering pattern highlights the distinct expression profiles of Musang_king samples across different tissue types, with an unexpected similarity between Aril samples of Musang_king and Monthong.

![Rplot03](https://github.com/razmo63/Draft-Genome-Assembly-of-Durian/assets/80285099/c5b4c16b-bfb8-47f2-aa35-c54d0353abf4)

### Heatmap
Heatmap Illustrating Differential Gene Expression Patterns Between Fruit and Non-Fruit and Cultivar and 

![Rplot01](https://github.com/razmo63/Draft-Genome-Assembly-of-Durian/assets/80285099/cd028299-0b1a-40ee-b539-88455c97fc52)

### PCA plot
In the PCA plot, PC1, which accounts for most of the variance (73%), appears to separate samples based on fruit vs. non-fruit categories. However, in the case of Musang King, there were two samples from Aril. One of these samples clustered closely with other fruits, while the other sample was positioned closer to the fruits but notably different. The difference lies in the positioning; the rest of the fruits or clusters together on the right side (bottom) of the plot, whereas the other sample is plotted almost in the middle to the right and above the plot. PC2, which explains only 10% of the variance, mainly shows variation between non-fruit samples, particularly those sampled from the Musang King species.
 
![Rplot02](https://github.com/razmo63/Draft-Genome-Assembly-of-Durian/assets/80285099/80effd65-0342-4611-8fc1-2d1ea1d62eb0)

### volcano plots
![Rplot06](https://github.com/razmo63/Draft-Genome-Assembly-of-Durian/assets/80285099/d3d07968-a87a-4831-bdbb-388b26a0d10b) 

![Rplot](https://github.com/razmo63/Draft-Genome-Assembly-of-Durian/assets/80285099/9fb4fcc8-b2d7-4098-8510-732bde899bf1)

 
