<html>
<body>
<!--StartFragment--><h1><span>Test 3 - Option 1: Structural Variants</span></h1><h2><span>Overview</span></h2><p><span>For Test 3, I chose </span><strong><span>Option 1: Structural Variants</span></strong><span>. The goal was to repeat the Cherokee Brave structural-variant workflow from the class lab, but this time map the reads against the </span><strong><span>complete Appalachian Spring reference genome</span></strong><span> rather than chromosome 9 alone.</span></p><p><span>In the original lab, the Cherokee Brave HiFi reads were mapped only to chromosome 9. Because the reads came from the whole genome, I wanted to see how giving them the complete reference affected the mapping statistics and the number of structural variants called on chromosome 9.</span></p><p><span>I used the already-trimmed Cherokee Brave reads from the lab and did not rerun fastplong.</span></p><div><hr></div><h2><span>1. Project Setup</span></h2><p><span>I created a separate directory for the Test 3 analysis.</span></p><pre><code><span>cd /lustre/isaac24/proj/UTK0505/mabdelmo
mkdir -p test3_sv
cd test3_sv
mkdir -p 01_wholegenome_minimap2
mkdir -p 02_cutesv
mkdir -p 03_comparison</span></code></pre><p><span>Full project path:</span></p><pre><code><span>/lustre/isaac24/proj/UTK0505/mabdelmo/test3_sv</span></code></pre><div><hr></div><h2><span>2. Input Data</span></h2><h3><span>Cherokee Brave Reads</span></h3><p><span>I used the already-trimmed Cherokee Brave HiFi reads from the class lab:</span></p><pre><code><span>/lustre/isaac24/proj/UTK0505/module3_data/analyses/01_fastplong/CherBrave3.trimmed.fq.gz</span></code></pre><p><span>I did not rerun fastplong.</span></p><h3><span>Whole-Genome Reference</span></h3><p><span>The complete Appalachian Spring reference supplied for Test 3 was:</span></p><pre><code><span>/lustre/isaac24/proj/UTK0505/test3_option1/genome_assembly/AppSpring_1.0.0_Hap1.Chr.fasta</span></code></pre><p><span>The prebuilt minimap2 index used for mapping was:</span></p><pre><code><span>/lustre/isaac24/proj/UTK0505/module3_data/reference_genome/AppSpring_1.0.0_Hap1.Chr.mmi</span></code></pre><p><span>I confirmed that the FASTA corresponding to this index was identical to the Test 3 FASTA using:</span></p><pre><code><span>md5sum \
/lustre/isaac24/proj/UTK0505/test3_option1/genome_assembly/AppSpring_1.0.0_Hap1.Chr.fasta \
/lustre/isaac24/proj/UTK0505/module3_data/reference_genome/AppSpring_1.0.0_Hap1.Chr.fasta</span></code></pre><p><span>Both files produced the same checksum:</span></p><pre><code><span>105a69e482cc65a82d9b4140df7018c1</span></code></pre><p><span>This confirmed that I was using the same whole-genome reference sequence.</span></p><div><hr></div><h2><span>3. Software</span></h2><p><span>I used the </span><code><span>svs</span></code><span> conda environment.</span></p><pre><code><span>conda activate svs
which minimap2
which samtools
which cuteSV
which SURVIVOR</span></code></pre><p><span>Software versions included:</span></p><pre><code><span>minimap2 2.31-r1302
samtools 1.24
cuteSV 2.1.4</span></code></pre><div><hr></div><h2><span>4. Whole-Genome Mapping with minimap2</span></h2><p><span>I moved to the mapping directory:</span></p><pre><code><span>cd /lustre/isaac24/proj/UTK0505/mabdelmo/test3_sv/01_wholegenome_minimap2</span></code></pre><p><span>I created and submitted the following SLURM script, </span><code><span>minimap2_wholegenome.qsh</span></code><span>:</span></p><pre><code><span>#!/bin/bash
#SBATCH --job-name=CB_wholegenome
#SBATCH --nodes=1
#SBATCH --cpus-per-task=16
#SBATCH -A ISAAC-UTK0505
#SBATCH --partition=campus
#SBATCH --qos=campus
#SBATCH --time=12:00:00
#SBATCH --mem=80G
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=mabdelmo@vols.utk.edu
#SBATCH -o minimap2_wholegenome_%j.out
#SBATCH -e minimap2_wholegenome_%j.err

eval "$(conda shell.bash hook)"
conda activate svs

READS=/lustre/isaac24/proj/UTK0505/module3_data/analyses/01_fastplong/CherBrave3.trimmed.fq.gz
REF=/lustre/isaac24/proj/UTK0505/module3_data/reference_genome/AppSpring_1.0.0_Hap1.Chr.mmi
PREFIX=CherBrave3.wholegenome

minimap2 -a -x map-hifi -t 8 "$REF" "$READS" \
| samtools sort -@ 8 -m 6G -O BAM -o ${PREFIX}.bam

samtools index ${PREFIX}.bam
samtools stats ${PREFIX}.bam &gt; ${PREFIX}.stats.txt
samtools coverage ${PREFIX}.bam &gt; ${PREFIX}.coverage.txt</span></code></pre><p><span>I submitted the job using:</span></p><pre><code><span>sbatch minimap2_wholegenome.qsh</span></code></pre><p><span>Job ID:</span></p><pre><code><span>6568240</span></code></pre><p><span>The job completed successfully in 6:31:35 with exit code 0.</span></p><div><hr></div><h2><span>5. BAM Outputs</span></h2><p><span>BAM:</span></p><pre><code><span>/lustre/isaac24/proj/UTK0505/mabdelmo/test3_sv/01_wholegenome_minimap2/CherBrave3.wholegenome.bam</span></code></pre><p><span>BAM index:</span></p><pre><code><span>/lustre/isaac24/proj/UTK0505/mabdelmo/test3_sv/01_wholegenome_minimap2/CherBrave3.wholegenome.bam.bai</span></code></pre><p><span>Required BAM statistics file:</span></p><pre><code><span>/lustre/isaac24/proj/UTK0505/mabdelmo/test3_sv/01_wholegenome_minimap2/CherBrave3.wholegenome.stats.txt</span></code></pre><p><span>Coverage file:</span></p><pre><code><span>/lustre/isaac24/proj/UTK0505/mabdelmo/test3_sv/01_wholegenome_minimap2/CherBrave3.wholegenome.coverage.txt</span></code></pre><p><span>I also checked the BAM using:</span></p><pre><code><span>samtools quickcheck -v CherBrave3.wholegenome.bam</span></code></pre><p><span>The command returned no output, so no obvious BAM corruption was detected.</span></p><div><hr></div><h2><span>6. Whole-Genome Mapping Statistics</span></h2><p><span>Important mapping statistics were:</span></p><pre><code><span>raw total sequences:          2,172,689
reads mapped:                 2,170,860
reads unmapped:                   1,829
reads MQ0:                        2,134
non-primary alignments:       1,269,088
supplementary alignments:       615,357
error rate:                   0.05733621
average read length:              14,866
maximum read length:              52,767</span></code></pre><div><hr></div><h2><span>7. Comparison with the Chromosome 9 Lab Mapping</span></h2><p><span>The original chromosome 9 mapping statistics were from:</span></p><pre><code><span>/lustre/isaac24/proj/UTK0505/module3_data/analyses/02_minimap2/CherBrave3.stats.txt</span></code></pre>
Mapping statistic | Chr9-only lab | Whole-genome run
-- | -- | --
Raw sequences | 2,172,689 | 2,172,689
Reads

<!--EndFragment-->
</body>
</html><html>
<body>
<!--StartFragment--><h2><span>8. Structural-Variant Calling with cuteSV</span></h2><p><span>I moved to the cuteSV directory:</span></p><pre><code><span>cd /lustre/isaac24/proj/UTK0505/mabdelmo/test3_sv/02_cutesv</span></code></pre><p><span>I created and submitted </span><code><span>cutesv_wholegenome.qsh</span></code><span>:</span></p><pre><code><span>#!/bin/bash
#SBATCH --job-name=CB_cuteSV
#SBATCH --nodes=1
#SBATCH --cpus-per-task=8
#SBATCH -A ISAAC-UTK0505
#SBATCH --partition=campus
#SBATCH --qos=campus
#SBATCH --time=12:00:00
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=mabdelmo@vols.utk.edu
#SBATCH -o cutesv_wholegenome_%j.out
#SBATCH -e cutesv_wholegenome_%j.err

eval "$(conda shell.bash hook)"
conda activate svs

BAM=/lustre/isaac24/proj/UTK0505/mabdelmo/test3_sv/01_wholegenome_minimap2/CherBrave3.wholegenome.bam
REF=/lustre/isaac24/proj/UTK0505/test3_option1/genome_assembly/AppSpring_1.0.0_Hap1.Chr.fasta
VCF=CherBrave3.wholegenome.vcf
WORKDIR=CherBrave3.wholegenome_workdir

mkdir -p ${WORKDIR}

cuteSV ${BAM} ${REF} ${VCF} ${WORKDIR} \
  --max_cluster_bias_INS 1000 \
  --diff_ratio_merging_INS 0.9 \
  --max_cluster_bias_DEL 1000 \
  --diff_ratio_merging_DEL 0.5 \
  --genotype \
  --threads 8</span></code></pre><p><span>I submitted the job using:</span></p><pre><code><span>sbatch cutesv_wholegenome.qsh</span></code></pre><p><span>Job ID:</span></p><pre><code><span>6579634</span></code></pre><p><span>The job completed successfully in 00:03:08 with exit code 0.</span></p><div><hr></div><h2><span>9. Whole-Genome VCF Output</span></h2><p><span>The resulting VCF was:</span></p><pre><code><span>/lustre/isaac24/proj/UTK0505/mabdelmo/test3_sv/02_cutesv/CherBrave3.wholegenome.vcf</span></code></pre><div><hr></div><h2><span>10. VCF Statistics with SURVIVOR</span></h2><p><span>I generated VCF statistics using:</span></p><pre><code><span>SURVIVOR stats \
  CherBrave3.wholegenome.vcf \
  -1 -1 -1 \
  CherBrave3.wholegenome.vcf.stats.txt</span></code></pre><p><span>Required VCF statistics file:</span></p><pre><code><span>/lustre/isaac24/proj/UTK0505/mabdelmo/test3_sv/02_cutesv/CherBrave3.wholegenome.vcf.stats.txt</span></code></pre><p><span>SURVIVOR reported:</span></p><pre><code><span>Total = 77,345
DEL   = 41,179
DUP   = 145
INS   = 33,360
INV   = 326
TRA   = 2,335</span></code></pre><p><span>I also confirmed the SV types directly from the VCF:</span></p><pre><code><span>grep -v '^#' CherBrave3.wholegenome.vcf \
| grep -o 'SVTYPE=[^;]*' \
| sort \
| uniq -c</span></code></pre><p><span>Result:</span></p><pre><code><span>2335  SVTYPE=BND
41179 SVTYPE=DEL
145   SVTYPE=DUP
33360 SVTYPE=INS
326   SVTYPE=INV</span></code></pre><div><hr></div><h2><span>11. Extracting Chromosome 9 from the Whole-Genome VCF</span></h2><p><span>Because the original lab used chromosome 9 only, I extracted chromosome 9 calls from the whole-genome VCF for a fair comparison.</span></p><p><span>Chromosome 9 was named:</span></p><pre><code><span>AppSpring_1.0.0_Hap1_Chr09</span></code></pre><p><span>I counted SV types on chromosome 9 using:</span></p><pre><code><span>awk '$1=="AppSpring_1.0.0_Hap1_Chr09"' CherBrave3.wholegenome.vcf \
| grep -o 'SVTYPE=[^;]*' \
| sort \
| uniq -c</span></code></pre><p><span>Result:</span></p><pre><code><span>92   SVTYPE=BND
3392 SVTYPE=DEL
10   SVTYPE=DUP
2562 SVTYPE=INS
21   SVTYPE=INV</span></code></pre><p><span>I counted the total chromosome 9 SV records using:</span></p><pre><code><span>awk '$1=="AppSpring_1.0.0_Hap1_Chr09"' CherBrave3.wholegenome.vcf | wc -l</span></code></pre><p><span>Result:</span></p><pre><code><span>6077</span></code></pre><div><hr></div><h2><span>12. Chromosome 9 Structural-Variant Comparison</span></h2><p><span>The original chromosome 9 lab VCF was:</span></p><pre><code><span>/lustre/isaac24/proj/UTK0505/module3_data/analyses/03_cutesv/CherBrave3.vcf</span></code></pre><p><span>The original chromosome 9 analysis contained:</span></p><pre><code><span>DEL = 15,608
INS = 13,754
DUP = 529
INV = 204
TOTAL = 30,095</span></code></pre><h3><span>Comparison Table</span></h3>
SV type | Chr9-only mapping | Chr9 after whole-genome mapping
-- | -- | --
DEL | 15,608 | 3,392
INS | 13,754 | 2,562
DUP | 529 | 10
INV | 204 | 21
BND/TRA | 0 | 92
TOTAL | 30,095 | 6,077

<p><span>The chromosome 9 SV count decreased from </span><strong><span>30,095 to 6,077</span></strong><span>, a reduction of </span><strong><span>24,018 calls</span></strong><span>, or approximately </span><strong><span>80%</span></strong><span>.</span></p><p><span>I saved the comparison table using:</span></p><pre><code><span>cd /lustre/isaac24/proj/UTK0505/mabdelmo/test3_sv/03_comparison

printf "SV_type\tChr9_only\tWhole_genome_Chr9\nDEL\t15608\t3392\nINS\t13754\t2562\nDUP\t529\t10\nINV\t204\t21\nBND_TRA\t0\t92\nTOTAL\t30095\t6077\n" &gt; chr9_sv_comparison.tsv</span></code></pre><p><span>Full path:</span></p><pre><code><span>/lustre/isaac24/proj/UTK0505/mabdelmo/test3_sv/03_comparison/chr9_sv_comparison.tsv</span></code></pre><div><hr></div><p></p><!--EndFragment-->
</body>
</html>## 13. Reflection

The chromosome 9-only mapping looks very different after comparing it with the whole-genome run. The same **2,172,689 reads** were used in both analyses, but only **1,947,086 reads mapped** when chromosome 9 was the only reference, compared with **2,170,860 reads** when the complete genome was available. The number of unmapped reads dropped from **225,603 to only 1,829**. The chromosome 9-only run also had **6,204,293 non-primary alignments** and **4,331,364 supplementary alignments**, compared with **1,269,088 non-primary alignments** and **615,357 supplementary alignments** in the whole-genome run. The alignment error rate also dropped from **0.1235 to 0.0573**. These values are red flags because they suggest that many reads did not have an appropriate place to map when chromosome 9 was the only available reference. Reads originating elsewhere in the genome could either remain unmapped or align imperfectly to similar sequences on chromosome 9.

The structural-variant calls show the same pattern. In the original lab, chromosome 9 had **30,095 SV calls**, including **15,608 deletions, 13,754 insertions, 529 duplications, and 204 inversions**. After mapping the same reads against the complete genome, chromosome 9 had only **6,077 calls**, including **3,392 deletions, 2,562 insertions, 10 duplications, 21 inversions, and 92 breakends**. This is approximately an **80% reduction** in chromosome 9 SV calls. My interpretation is that many of the original chromosome 9 calls were likely related to mismapping. When only chromosome 9 was available, reads originating from other chromosomes could align to similar or repetitive chromosome 9 regions. Those abnormal, split, or ambiguous alignments could then contribute to apparent SV signals. Providing the complete reference allowed many of those reads to map to more appropriate genomic locations.

There are realistic situations where only a partial reference may be available. For example, a poorly studied organism may have only a fragmented draft assembly, certain chromosomes or repetitive regions may be missing from an assembly, or a project may only have a targeted genomic region available. Based on these results, I would be cautious about interpreting structural variants from an incomplete reference. In this analysis, using only chromosome 9 increased the apparent chromosome 9 SV count from **6,077 to 30,095**. If I did not know that the reference was incomplete, I could incorrectly conclude that chromosome 9 was extremely structurally different between Cherokee Brave and Appalachian Spring. This result demonstrates that reference completeness can strongly influence read mapping, SV calling, and ultimately the biological conclusions drawn from the analysis.

---

## 14. Main Output Files

**BAM**

```text
/lustre/isaac24/proj/UTK0505/mabdelmo/test3_sv/01_wholegenome_minimap2/CherBrave3.wholegenome.bam
```

**BAM Index**

```text
/lustre/isaac24/proj/UTK0505/mabdelmo/test3_sv/01_wholegenome_minimap2/CherBrave3.wholegenome.bam.bai
```

**BAM Statistics**

```text
/lustre/isaac24/proj/UTK0505/mabdelmo/test3_sv/01_wholegenome_minimap2/CherBrave3.wholegenome.stats.txt
```

**BAM Coverage**

```text
/lustre/isaac24/proj/UTK0505/mabdelmo/test3_sv/01_wholegenome_minimap2/CherBrave3.wholegenome.coverage.txt
```

**Whole-Genome VCF**

```text
/lustre/isaac24/proj/UTK0505/mabdelmo/test3_sv/02_cutesv/CherBrave3.wholegenome.vcf
```

**VCF Statistics**

```text
/lustre/isaac24/proj/UTK0505/mabdelmo/test3_sv/02_cutesv/CherBrave3.wholegenome.vcf.stats.txt
```

**Chromosome 9 Comparison Table**

```text
/lustre/isaac24/proj/UTK0505/mabdelmo/test3_sv/03_comparison/chr9_sv_comparison.tsv
```