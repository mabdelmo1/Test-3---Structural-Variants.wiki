# Test 3 - Option 1: Structural Variants

## Overview

For Test 3, I chose **Option 1: Structural Variants**. The goal was to repeat the Cherokee Brave structural-variant workflow from the class lab, but this time map the reads against the **complete Appalachian Spring reference genome** rather than chromosome 9 alone.


---

## 1. Project Setup

I created a directory for the Test 3 analysis.

```bash
cd /lustre/isaac24/proj/UTK0505/mabdelmo

mkdir -p test3_sv
cd test3_sv

mkdir -p 01_wholegenome_minimap2
mkdir -p 02_cutesv
mkdir -p 03_comparison
```

The directory structure was:

```text
test3_sv/
├── 01_wholegenome_minimap2
├── 02_cutesv
└── 03_comparison
```

Full project path:

```text
/lustre/isaac24/proj/UTK0505/mabdelmo/test3_sv
```

---

## 2. Input Data

### Cherokee Brave Reads

I used the Cherokee Brave HiFi reads that had already been trimmed during the class lab.

```text
/lustre/isaac24/proj/UTK0505/module3_data/analyses/01_fastplong/CherBrave3.trimmed.fq.gz
```

I did not rerun fastplong.

### Whole-Genome Reference

The complete Appalachian Spring reference supplied for Test 3 was:

```text
/lustre/isaac24/proj/UTK0505/test3_option1/genome_assembly/AppSpring_1.0.0_Hap1.Chr.fasta
```

A prebuilt minimap2 index for the same reference was available at:

```text
/lustre/isaac24/proj/UTK0505/module3_data/reference_genome/AppSpring_1.0.0_Hap1.Chr.mmi
```

Because the FASTA and minimap2 index were located in different class directories, I checked that the FASTA used to build the index was identical to the FASTA supplied for the test.

```bash
md5sum \
/lustre/isaac24/proj/UTK0505/test3_option1/genome_assembly/AppSpring_1.0.0_Hap1.Chr.fasta \
/lustre/isaac24/proj/UTK0505/module3_data/reference_genome/AppSpring_1.0.0_Hap1.Chr.fasta
```

Both files produced the same checksum:

```text
105a69e482cc65a82d9b4140df7018c
```

This confirmed that the minimap2 index corresponded to the same whole-genome reference supplied for Test 3.

---

## 3. Software

I used the `svs` conda environment for the structural-variant analysis.

```bash
conda activate svs
```

I checked the locations of the main programs used in the workflow:

```bash
which minimap2
which samtools
which cuteSV
which SURVIVOR
which bcftools
```

Software versions used:

```text
minimap2 2.31-r1302
samtools 1.24
cuteSV 2.1.4
bcftools 1.25
```

I also confirmed the bcftools version directly with:

```bash
bcftools --version
```

---

## 4. Whole-Genome Mapping with Minimap2

I mapped the already-trimmed Cherokee Brave HiFi reads against the complete Appalachian Spring reference genome using minimap2 with the HiFi preset.

Working directory:

```bash
cd /lustre/isaac24/proj/UTK0505/mabdelmo/test3_sv/01_wholegenome_minimap2
```

I created the SLURM script `minimap2_wholegenome.qsh`.

```bash
#!/bin/bash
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

minimap2 \
  -a \
  -x map-hifi \
  -t 8 \
  "$REF" \
  "$READS" \
| samtools sort \
  -@ 8 \
  -m 6G \
  -O BAM \
  -o ${PREFIX}.bam

samtools index ${PREFIX}.bam

samtools stats \
  ${PREFIX}.bam \
  > ${PREFIX}.stats.txt

samtools coverage \
  ${PREFIX}.bam \
  > ${PREFIX}.coverage.txt
```

I submitted the job with:

```bash
sbatch minimap2_wholegenome.qsh
```

The job ID was:

```text
6568240
```

I checked the final job status with:

```bash
sacct -j 6568240 --format=JobID,JobName,State,Elapsed,ExitCode
```

The job completed successfully:

```text
JobID       JobName       State      Elapsed    ExitCode
6568240     CB_wholeg+    COMPLETED  06:31:35   0:0
```

---

## 5. Whole-Genome BAM Outputs

The main BAM file was:

```text
/lustre/isaac24/proj/UTK0505/mabdelmo/test3_sv/01_wholegenome_minimap2/CherBrave3.wholegenome.bam
```

BAM index:

```text
/lustre/isaac24/proj/UTK0505/mabdelmo/test3_sv/01_wholegenome_minimap2/CherBrave3.wholegenome.bam.bai
```

### Required BAM Statistics File

```text
/lustre/isaac24/proj/UTK0505/mabdelmo/test3_sv/01_wholegenome_minimap2/CherBrave3.wholegenome.stats.txt
```

Coverage file:

```text
/lustre/isaac24/proj/UTK0505/mabdelmo/test3_sv/01_wholegenome_minimap2/CherBrave3.wholegenome.coverage.txt
```

I also checked the BAM for obvious file corruption:

```bash
conda activate svs
samtools quickcheck -v CherBrave3.wholegenome.bam
```

The command returned no output, indicating that `samtools quickcheck` did not detect a problem with the BAM.

---

## 6. Whole-Genome Mapping Statistics

I extracted the summary values using:

```bash
grep '^SN' CherBrave3.wholegenome.stats.txt | head -n 35
```

Important results were:

```text
raw total sequences:          2,172,689
reads mapped:                 2,170,860
reads unmapped:                   1,829
reads MQ0:                        2,134
non-primary alignments:       1,269,088
supplementary alignments:       615,357
bases mapped:              32,280,341,551
bases mapped (cigar):      31,987,875,963
error rate:                   0.05733621
average read length:              14,866
maximum read length:              52,767
```

---

## 7. Comparison with the Chromosome 9 Lab Mapping

The chromosome 9 lab mapping statistics came from:

```text
/lustre/isaac24/proj/UTK0505/module3_data/analyses/02_minimap2/CherBrave3.stats.txt
```

| Mapping statistic | Chr9-only lab | Whole-genome run |
|---|---:|---:|
| Raw sequences | 2,172,689 | 2,172,689 |
| Reads mapped | 1,947,086 | 2,170,860 |
| Reads unmapped | 225,603 | 1,829 |
| MQ0 reads | 10,973 | 2,134 |
| Non-primary alignments | 6,204,293 | 1,269,088 |
| Supplementary alignments | 4,331,364 | 615,357 |
| Error rate | 0.1235409 | 0.05733621 |
| Average read length | 14,866 | 14,866 |

The number of input reads was identical between the two runs, but the mapping behavior changed substantially when the complete genome was available.

---

## 8. Structural-Variant Calling with cuteSV

After confirming that the whole-genome BAM was produced correctly, I used cuteSV to call structural variants.

Working directory:

```bash
cd /lustre/isaac24/proj/UTK0505/mabdelmo/test3_sv/02_cutesv
```

I created `cutesv_wholegenome.qsh`:

```bash
#!/bin/bash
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

cuteSV \
  ${BAM} \
  ${REF} \
  ${VCF} \
  ${WORKDIR} \
  --max_cluster_bias_INS 1000 \
  --diff_ratio_merging_INS 0.9 \
  --max_cluster_bias_DEL 1000 \
  --diff_ratio_merging_DEL 0.5 \
  --genotype \
  --threads 8
```

I submitted the job using:

```bash
sbatch cutesv_wholegenome.qsh
```

Job ID:

```text
6579634
```

I checked the final status with:

```bash
sacct -j 6579634 --format=JobID,JobName,State,Elapsed,ExitCode
```

The job completed successfully:

```text
6579634       CB_cuteSV  COMPLETED   00:03:08   0:0
```

---

## 9. Whole-Genome VCF

The resulting VCF was:

```text
/lustre/isaac24/proj/UTK0505/mabdelmo/test3_sv/02_cutesv/CherBrave3.wholegenome.vcf
```

---

## 10. VCF Statistics with bcftools and SURVIVOR

Following the updated Test 3 instructions, I generated VCF statistics using both **bcftools** and **SURVIVOR** for three datasets:

1. The whole-genome SV calls.
2. The original chromosome 9 SV calls generated during class.
3. Chromosome 9 SV calls extracted from the whole-genome analysis.

I generated the VCF statistics from the comparison directory:

```bash
cd /lustre/isaac24/proj/UTK0505/mabdelmo/test3_sv/03_comparison
```

### Whole-Genome VCF

The whole-genome VCF was:

```text
/lustre/isaac24/proj/UTK0505/mabdelmo/test3_sv/02_cutesv/CherBrave3.wholegenome.vcf
```

I generated bcftools statistics with:

```bash
bcftools stats \
/lustre/isaac24/proj/UTK0505/mabdelmo/test3_sv/02_cutesv/CherBrave3.wholegenome.vcf \
> wholegenome.bcftools.stats.txt
```

The bcftools summary reported:

```text
number of samples:  1
number of records:  77345
number of SNPs:     0
number of MNPs:     0
number of indels:   74539
number of others:   471
```

I generated whole-genome SURVIVOR statistics with:

```bash
SURVIVOR stats \
/lustre/isaac24/proj/UTK0505/mabdelmo/test3_sv/02_cutesv/CherBrave3.wholegenome.vcf \
-1 -1 -1 \
wholegenome.survivor.stats.txt
```

The SURVIVOR analysis reported:

```text
Total = 77,345
DEL   = 41,179
DUP   = 145
INS   = 33,360
INV   = 326
TRA   = 2,335
```

Whole-genome bcftools statistics:

```text
/lustre/isaac24/proj/UTK0505/mabdelmo/test3_sv/03_comparison/wholegenome.bcftools.stats.txt
```

Whole-genome SURVIVOR statistics:

```text
/lustre/isaac24/proj/UTK0505/mabdelmo/test3_sv/03_comparison/wholegenome.survivor.stats.txt
```

### Original Chromosome 9 Class VCF

The original chromosome 9 VCF from class was:

```text
/lustre/isaac24/proj/UTK0505/module3_data/analyses/03_cutesv/CherBrave3.vcf
```

I generated bcftools statistics with:

```bash
bcftools stats \
/lustre/isaac24/proj/UTK0505/module3_data/analyses/03_cutesv/CherBrave3.vcf \
> chr09_class.bcftools.stats.txt
```

The bcftools summary reported:

```text
number of samples:  1
number of records:  30095
number of SNPs:     0
number of MNPs:     0
number of indels:   29362
number of others:   733
```

I generated SURVIVOR statistics with:

```bash
SURVIVOR stats \
/lustre/isaac24/proj/UTK0505/module3_data/analyses/03_cutesv/CherBrave3.vcf \
-1 -1 -1 \
chr09_class.survivor.stats.txt
```

SURVIVOR reported:

```text
Total = 30,095
DEL   = 15,608
DUP   = 529
INS   = 13,754
INV   = 204
TRA   = 0
```

Original Chr09 bcftools statistics:

```text
/lustre/isaac24/proj/UTK0505/mabdelmo/test3_sv/03_comparison/chr09_class.bcftools.stats.txt
```

Original Chr09 SURVIVOR statistics:

```text
/lustre/isaac24/proj/UTK0505/mabdelmo/test3_sv/03_comparison/chr09_class.survivor.stats.txt
```
---

## 11. Extracting Chromosome 9 from the Whole-Genome VCF

To make a direct comparison with the class chromosome 9 analysis, I extracted chromosome 9 from the whole-genome VCF.

Because region-based extraction with bcftools requires a compressed and indexed VCF, I first compressed and indexed the whole-genome VCF:

```bash
bgzip -c \
/lustre/isaac24/proj/UTK0505/mabdelmo/test3_sv/02_cutesv/CherBrave3.wholegenome.vcf \
> CherBrave3.wholegenome.vcf.gz

tabix -p vcf CherBrave3.wholegenome.vcf.gz
```

I then extracted chromosome 9:

```bash
bcftools view \
-r AppSpring_1.0.0_Hap1_Chr09 \
-Ov \
-o CherBrave3.wholegenome.Chr09.vcf \
CherBrave3.wholegenome.vcf.gz
```

I confirmed the number of records using:

```bash
grep -v '^#' CherBrave3.wholegenome.Chr09.vcf | wc -l
```

Result:

```text
6077
```

The chromosome 9 VCF extracted from the whole-genome analysis was:

```text
/lustre/isaac24/proj/UTK0505/mabdelmo/test3_sv/03_comparison/CherBrave3.wholegenome.Chr09.vcf
```

---

## 12. Statistics for Chromosome 9 Extracted from the Whole-Genome VCF

I generated bcftools statistics with:

```bash
bcftools stats \
CherBrave3.wholegenome.Chr09.vcf \
> chr09_from_wholegenome.bcftools.stats.txt
```

The bcftools summary reported:

```text
number of samples:  1
number of records:  6077
number of SNPs:     0
number of MNPs:     0
number of indels:   5954
number of others:   31
```

I also generated SURVIVOR statistics:

```bash
SURVIVOR stats \
CherBrave3.wholegenome.Chr09.vcf \
-1 -1 -1 \
chr09_from_wholegenome.survivor.stats.txt
```

SURVIVOR reported:

```text
Total = 6,077
DEL   = 3,392
DUP   = 10
INS   = 2,562
INV   = 21
TRA   = 92
```

bcftools statistics:

```text
/lustre/isaac24/proj/UTK0505/mabdelmo/test3_sv/03_comparison/chr09_from_wholegenome.bcftools.stats.txt
```

SURVIVOR statistics:

```text
/lustre/isaac24/proj/UTK0505/mabdelmo/test3_sv/03_comparison/chr09_from_wholegenome.survivor.stats.txt
```

---

## 13. Comparison of Whole-Genome and Chromosome 9 SV Statistics

The three analyses produced the following total numbers of SV records:

| Analysis | Number of SV records |
|---|---:|
| Whole-genome mapping | 77,345 |
| Chr09-only class mapping | 30,095 |
| Chr09 from whole-genome mapping | 6,077 |

For the direct chromosome 9 comparison:

| SV type | Chr09-only class mapping | Chr09 after whole-genome mapping |
|---|---:|---:|
| DEL | 15,608 | 3,392 |
| INS | 13,754 | 2,562 |
| DUP | 529 | 10 |
| INV | 204 | 21 |
| BND/TRA | 0 | 92 |
| **TOTAL** | **30,095** | **6,077** |

The chromosome 9 SV count decreased from **30,095 to 6,077**, a difference of **24,018 calls**, or approximately an **80% reduction**.

### Whole-Genome SURVIVOR Size Distribution

The whole-genome SURVIVOR statistics showed the following SV size classes:

```text
Size            DEL     DUP   INV   INS      TRA
0-50 bp         14827     0     0   12820    2335
50-100 bp        9141     0     0    8124       0
100-1000 bp      9531     3   103    8421       0
1000-10000 bp    5832    62    96    3871       0
10000+ bp        1848    80   127     124       0
```

The whole-genome analysis was dominated by **deletions and insertions**, especially in the smaller size classes. Deletions were more common than insertions overall, and most duplications and inversions were found in the larger size categories. SURVIVOR also reported **2,335 TRA/BND records** in the 0-50 bp row. These are breakend or translocation-type records rather than ordinary short insertions or deletions, so I did not interpret that size category as meaning that all of these events were simple 0-50 bp sequence changes.

### Original Chr09 Class SURVIVOR Size Distribution

The chromosome 9-only class analysis produced:

```text
Size            DEL    DUP   INV   INS    TRA
0-50 bp         3892     0     3   3836     0
50-100 bp       3110     0     4   3030     0
100-1000 bp     5529   104    57   4115     0
1000-10000 bp   2411   338    73   2712     0
10000+ bp        666    87    67     61     0
```

The chromosome 9-only analysis contained large numbers of deletions and insertions across nearly every size class. The **100-1000 bp** category contained the largest number of deletions, while insertions were also common across the smaller and intermediate size classes.

### Chr09 Extracted from Whole-Genome SURVIVOR Size Distribution

After whole-genome mapping, chromosome 9 produced:

```text
Size            DEL   DUP   INV   INS   TRA
0-50 bp         1217     0     0   996    92
50-100 bp        706     0     0   614     0
100-1000 bp      792     0     5   633     0
1000-10000 bp    512     4     7   307     0
10000+ bp        165     6     9    12     0
```

What stood out most was that the number of chromosome 9 SVs decreased across almost every size class after the reads were mapped to the complete genome. This was especially noticeable for deletions and insertions. For example, the **100-1000 bp deletion count decreased from 5,529 to 792**, and the corresponding insertion count decreased from **4,115 to 633**. The larger duplication and inversion counts also decreased substantially.

Together with the improved mapping statistics, this pattern supports the idea that restricting the reference to chromosome 9 caused many reads from other genomic regions to map incorrectly or ambiguously to chromosome 9, which likely inflated the apparent number of SVs in the original class analysis. However, I would not assume that every SV that disappeared was necessarily a false positive.

I saved the chromosome 9 comparison table at:

```text
/lustre/isaac24/proj/UTK0505/mabdelmo/test3_sv/03_comparison/chr9_sv_comparison.tsv
```
---

## 14. Reflection

The biggest difference I noticed between the chromosome 9-only mapping and the whole-genome mapping was how much the mapping quality improved when the complete reference genome was available. The same 2,172,689 reads were used in both analyses, but the number of mapped reads increased from 1,947,086 to 2,170,860, while the number of unmapped reads dropped dramatically from 225,603 to only 1,829. The chromosome 9-only run also had many more non-primary alignments and supplementary alignments. Non-primary alignments decreased from 6,204,293 to 1,269,088, and supplementary alignments decreased from 4,331,364 to 615,357 when the complete genome was used. The alignment error rate also decreased from 0.1235 to 0.0573. To me, these are clear warning signs that chromosome 9 alone was not an appropriate reference for reads that originated from the entire genome. When the other chromosomes were absent, many reads either had nowhere suitable to map or could align imperfectly or ambiguously to similar regions on chromosome 9.

The structural-variant results supported the same conclusion. In the original chromosome 9-only analysis, there were 30,095 SV calls, including 15,608 deletions, 13,754 insertions, 529 duplications, and 204 inversions. After mapping the same reads to the complete genome, chromosome 9 contained only 6,077 SV calls, including 3,392 deletions, 2,562 insertions, 10 duplications, 21 inversions, and 92 breakends. This is a reduction of 24,018 calls, or approximately 80%. I would not assume that every call that disappeared was definitely a false positive, but the size of this reduction, together with the improved mapping statistics, strongly suggests that many of the chromosome 9-only calls were associated with mismapping or ambiguous alignments caused by the incomplete reference.

This comparison also shows why reference completeness is important when interpreting structural variants. In some studies, a complete genome may not be available. For example, a poorly studied organism may only have a fragmented draft assembly, some chromosomes or repetitive regions may still be missing, or a project may only have access to a targeted genomic region. In those situations, structural-variant calls should be interpreted carefully because reads from missing regions may map to similar sequences elsewhere in the available reference. In this analysis, using only chromosome 9 increased the apparent number of chromosome 9 SVs from 6,077 to 30,095. If I had only seen the chromosome 9-only result, I might have incorrectly concluded that Cherokee Brave was extremely structurally different from Appalachian Spring on chromosome 9. This experiment made it clear to me that the choice and completeness of the reference genome can directly affect read mapping, SV calling, and ultimately the biological conclusions drawn from the data.

---

## 15. Main Output Files

### BAM

```text
/lustre/isaac24/proj/UTK0505/mabdelmo/test3_sv/01_wholegenome_minimap2/CherBrave3.wholegenome.bam
```

### BAM Index

```text
/lustre/isaac24/proj/UTK0505/mabdelmo/test3_sv/01_wholegenome_minimap2/CherBrave3.wholegenome.bam.bai
```

### BAM Statistics

```text
/lustre/isaac24/proj/UTK0505/mabdelmo/test3_sv/01_wholegenome_minimap2/CherBrave3.wholegenome.stats.txt
```

### BAM Coverage

```text
/lustre/isaac24/proj/UTK0505/mabdelmo/test3_sv/01_wholegenome_minimap2/CherBrave3.wholegenome.coverage.txt
```

### Whole-Genome VCF

```text
/lustre/isaac24/proj/UTK0505/mabdelmo/test3_sv/02_cutesv/CherBrave3.wholegenome.vcf
```

### Whole-Genome bcftools Statistics

```text
/lustre/isaac24/proj/UTK0505/mabdelmo/test3_sv/03_comparison/wholegenome.bcftools.stats.txt
```

### Whole-Genome SURVIVOR Statistics

```text
/lustre/isaac24/proj/UTK0505/mabdelmo/test3_sv/03_comparison/wholegenome.survivor.stats.txt
```

### Original Chr09 bcftools Statistics

```text
/lustre/isaac24/proj/UTK0505/mabdelmo/test3_sv/03_comparison/chr09_class.bcftools.stats.txt
```

### Original Chr09 SURVIVOR Statistics

```text
/lustre/isaac24/proj/UTK0505/mabdelmo/test3_sv/03_comparison/chr09_class.survivor.stats.txt
```

### Chr09 Extracted from Whole-Genome VCF

```text
/lustre/isaac24/proj/UTK0505/mabdelmo/test3_sv/03_comparison/CherBrave3.wholegenome.Chr09.vcf
```

### Chr09-from-Whole-Genome bcftools Statistics

```text
/lustre/isaac24/proj/UTK0505/mabdelmo/test3_sv/03_comparison/chr09_from_wholegenome.bcftools.stats.txt
```

### Chr09-from-Whole-Genome SURVIVOR Statistics

```text
/lustre/isaac24/proj/UTK0505/mabdelmo/test3_sv/03_comparison/chr09_from_wholegenome.survivor.stats.txt
```

### Chromosome 9 Comparison Table

```text
/lustre/isaac24/proj/UTK0505/mabdelmo/test3_sv/03_comparison/chr9_sv_comparison.tsv
```