<html>
<body>
<!--StartFragment--><h1><span>Test 3 - Option 1: Structural Variants</span></h1><h2><span>Overview</span></h2><p><span>For Test 3, I chose </span><strong><span>Option 1: Structural Variants</span></strong><span>. The goal was to repeat the Cherokee Brave structural-variant workflow from the class lab, but this time map the reads against the </span><strong><span>complete Appalachian Spring reference genome</span></strong><span> rather than chromosome 9 alone.</span></p><p><span>In the original lab, the Cherokee Brave HiFi reads were mapped only to chromosome 9. Because the reads came from the whole genome, I wanted to see how giving them the complete reference affected the mapping statistics and the number of structural variants called on chromosome 9.</span></p><p><span>I used the already-trimmed Cherokee Brave reads from the lab and did not rerun fastplong.</span></p><div><hr></div><h2><span>1. Project Setup</span></h2><p><span>I created a separate directory for the Test 3 analysis.</span></p><pre><code><span>cd /lustre/isaac24/proj/UTK0505/mabdelmo

mkdir -p test3_sv
cd test3_sv

mkdir -p 01_wholegenome_minimap2
mkdir -p 02_cutesv
mkdir -p 03_comparison</span></code></pre><p><span>The directory structure was:</span></p><pre><code><span>test3_sv/
├── 01_wholegenome_minimap2
├── 02_cutesv
└── 03_comparison</span></code></pre><p><span>Full project path:</span></p><pre><code><span>/lustre/isaac24/proj/UTK0505/mabdelmo/test3_sv</span></code></pre><div><hr></div><h2><span>2. Input Data</span></h2><h3><span>Cherokee Brave Reads</span></h3><p><span>I used the Cherokee Brave HiFi reads that had already been trimmed during the class lab.</span></p><pre><code><span>/lustre/isaac24/proj/UTK0505/module3_data/analyses/01_fastplong/CherBrave3.trimmed.fq.gz</span></code></pre><p><span>I did not rerun fastplong.</span></p><h3><span>Whole-Genome Reference</span></h3><p><span>The complete Appalachian Spring reference supplied for Test 3 was:</span></p><pre><code><span>/lustre/isaac24/proj/UTK0505/test3_option1/genome_assembly/AppSpring_1.0.0_Hap1.Chr.fasta</span></code></pre><p><span>A prebuilt minimap2 index for the same reference was available at:</span></p><pre><code><span>/lustre/isaac24/proj/UTK0505/module3_data/reference_genome/AppSpring_1.0.0_Hap1.Chr.mmi</span></code></pre><p><span>Because the FASTA and minimap2 index were located in different class directories, I checked that the FASTA used to build the index was identical to the FASTA supplied for the test.</span></p><pre><code><span>md5sum \
/lustre/isaac24/proj/UTK0505/test3_option1/genome_assembly/AppSpring_1.0.0_Hap1.Chr.fasta \
/lustre/isaac24/proj/UTK0505/module3_data/reference_genome/AppSpring_1.0.0_Hap1.Chr.fasta</span></code></pre><p><span>Both files produced the same checksum:</span></p><pre><code><span>105a69e482cc65a82d9b4140df7018c</span></code></pre><p><span>This confirmed that the minimap2 index corresponded to the same whole-genome reference supplied for Test 3.</span></p><div><hr></div><h2><span>3. Software</span></h2><p><span>I used the </span><code><span>svs</span></code><span> conda environment.</span></p><pre><code><span>conda activate svs

which minimap2
which samtools
which cuteSV
which SURVIVOR</span></code></pre><p><span>Software versions used:</span></p><pre><code><span>minimap2 2.31-r1302
samtools 1.24
cuteSV 2.1.4</span></code></pre><div><hr></div><h2><span>4. Whole-Genome Mapping with Minimap2</span></h2><p><span>I mapped the already-trimmed Cherokee Brave HiFi reads against the complete Appalachian Spring reference genome using minimap2 with the HiFi preset.</span></p><p><span>Working directory:</span></p><pre><code><span>cd /lustre/isaac24/proj/UTK0505/mabdelmo/test3_sv/01_wholegenome_minimap2</span></code></pre><p><span>I created the SLURM script </span><code><span>minimap2_wholegenome.qsh</span></code><span>.</span></p><pre><code><span>#!/bin/bash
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
  &gt; ${PREFIX}.stats.txt

samtools coverage \
  ${PREFIX}.bam \
  &gt; ${PREFIX}.coverage.txt</span></code></pre><p><span>I submitted the job with:</span></p><pre><code><span>sbatch minimap2_wholegenome.qsh</span></code></pre><p><span>The job ID was:</span></p><pre><code><span>6568240</span></code></pre><p><span>I checked the final job status with:</span></p><pre><code><span>sacct -j 6568240 --format=JobID,JobName,State,Elapsed,ExitCode</span></code></pre><p><span>The job completed successfully:</span></p><pre><code><span>JobID       JobName       State      Elapsed    ExitCode
6568240     CB_wholeg+    COMPLETED  06:31:35   0:0</span></code></pre><div><hr></div><h2><span>5. Whole-Genome BAM Outputs</span></h2><p><span>The main BAM file was:</span></p><pre><code><span>/lustre/isaac24/proj/UTK0505/mabdelmo/test3_sv/01_wholegenome_minimap2/CherBrave3.wholegenome.bam</span></code></pre><p><span>BAM index:</span></p><pre><code><span>/lustre/isaac24/proj/UTK0505/mabdelmo/test3_sv/01_wholegenome_minimap2/CherBrave3.wholegenome.bam.bai</span></code></pre><h3><span>Required BAM Statistics File</span></h3><pre><code><span>/lustre/isaac24/proj/UTK0505/mabdelmo/test3_sv/01_wholegenome_minimap2/CherBrave3.wholegenome.stats.txt</span></code></pre><p><span>Coverage file:</span></p><pre><code><span>/lustre/isaac24/proj/UTK0505/mabdelmo/test3_sv/01_wholegenome_minimap2/CherBrave3.wholegenome.coverage.txt</span></code></pre><p><span>I also checked the BAM for obvious file corruption:</span></p><pre><code><span>conda activate svs

samtools quickcheck -v CherBrave3.wholegenome.bam</span></code></pre><p><span>The command returned no output, indicating that </span><code><span>samtools quickcheck</span></code><span> did not detect a problem with the BAM.</span></p><div><hr></div><h2><span>6. Whole-Genome Mapping Statistics</span></h2><p><span>I extracted the summary values using:</span></p><pre><code><span>grep '^SN' CherBrave3.wholegenome.stats.txt | head -n 35</span></code></pre><p><span>Important results were:</span></p><pre><code><span>raw total sequences:          2,172,689
reads mapped:                 2,170,860
reads unmapped:                   1,829
reads MQ0:                        2,134
non-primary alignments:       1,269,088
supplementary alignments:       615,357
bases mapped:              32,280,341,551
bases mapped (cigar):      31,987,875,963
error rate:                   0.05733621
average read length:              14,866
maximum read length:              52,767</span></code></pre><div><hr></div><h2><span>7. Comparison with the Chromosome 9 Lab Mapping</span></h2><p><span>The chromosome 9 lab mapping statistics came from:</span></p><pre><code><span>/lustre/isaac24/proj/UTK0505/module3_data/analyses/02_minimap2/CherBrave3.stats.txt</span></code></pre><p><span>The most informative values were:</span></p>
Mapping statistic | Chr9-only lab | Whole-genome run
-- | -- | --
Raw sequences | 2,172,689 | 2,172,689
Reads mapped | 1,947,086 | 2,170,860
Reads unmapped | 225,603 | 1,829
MQ0 reads | 10,973 | 2,134
Non-primary alignments | 6,204,293 | 1,269,088
Supplementary alignments | 4,331,364 | 615,357
Error rate | 0.1235409 | 0.05733621
Average read length | 14,866 | 14,866

<html>
<body>
<!--StartFragment--><h2><span>8. Structural-Variant Calling with cuteSV</span></h2><p><span>After confirming that the whole-genome BAM was produced correctly, I used cuteSV to call structural variants.</span></p><p><span>Working directory:</span></p><pre><code><span>cd /lustre/isaac24/proj/UTK0505/mabdelmo/test3_sv/02_cutesv</span></code></pre><p><span>I created </span><code><span>cutesv_wholegenome.qsh</span></code><span>:</span></p><pre><code><span>#!/bin/bash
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
  --threads 8</span></code></pre><p><span>I submitted the job using:</span></p><pre><code><span>sbatch cutesv_wholegenome.qsh</span></code></pre><p><span>Job ID:</span></p><pre><code><span>6579634</span></code></pre><p><span>I checked the final status with:</span></p><pre><code><span>sacct -j 6579634 --format=JobID,JobName,State,Elapsed,ExitCode</span></code></pre><p><span>The job completed successfully:</span></p><pre><code><span>6579634       CB_cuteSV  COMPLETED   00:03:08   0:0</span></code></pre><div><hr></div><h2><span>9. Whole-Genome VCF</span></h2><p><span>The resulting VCF was:</span></p><pre><code><span>/lustre/isaac24/proj/UTK0505/mabdelmo/test3_sv/02_cutesv/CherBrave3.wholegenome.vcf</span></code></pre><div><hr></div><h2><span>10. VCF Statistics with SURVIVOR</span></h2><p><span>I generated SV statistics with:</span></p><pre><code><span>SURVIVOR stats \
  CherBrave3.wholegenome.vcf \
  -1 -1 -1 \
  CherBrave3.wholegenome.vcf.stats.txt</span></code></pre><h3><span>Required VCF Statistics File</span></h3><pre><code><span>/lustre/isaac24/proj/UTK0505/mabdelmo/test3_sv/02_cutesv/CherBrave3.wholegenome.vcf.stats.txt</span></code></pre><p><span>SURVIVOR reported:</span></p><pre><code><span>Total   DEL     DUP   INS     INV   TRA
77345   41179   145   33360   326   2335</span></code></pre><p><span>I also confirmed the SV types directly from the VCF:</span></p><pre><code><span>grep -v '^#' CherBrave3.wholegenome.vcf \
  | grep -o 'SVTYPE=[^;]*' \
  | sort \
  | uniq -c</span></code></pre><p><span>Result:</span></p><pre><code><span>2335  SVTYPE=BND
41179 SVTYPE=DEL
145   SVTYPE=DUP
33360 SVTYPE=INS
326   SVTYPE=INV</span></code></pre><p><span>The complete genome therefore contained </span><strong><span>77,345 SV calls</span></strong><span>.</span></p><div><hr></div><h2><span>## 11. Whole-Genome SV Size Distribution

The SURVIVOR statistics file contained:

```text
Size                 DEL      DUP    INV    INS      TRA
0-50 bp              14,827   0      0      12,820   2,335
50-100 bp             9,141   0      0       8,124       0
100-1,000 bp           9,531   3    103       8,421       0
1,000-10,000 bp        5,832  62     96       3,871       0
Greater than 10,000 bp 1,848  80    127         124       0
```

<html>
<body>
<!--StartFragment--><h2><span>12. Extracting Chromosome 9 from the Whole-Genome VCF</span></h2><p><span>Because the original lab used chromosome 9 only, I compared the chromosome 9 calls from the whole-genome analysis with the chromosome 9-only lab run.</span></p><p><span>First, I confirmed the chromosome names in the whole-genome VCF:</span></p><pre><code><span>grep -v '^#' CherBrave3.wholegenome.vcf | cut -f1 | sort -u</span></code></pre><p><span>The VCF contained chromosomes 1 through 11, including:</span></p><pre><code><span>AppSpring_1.0.0_Hap1_Chr09</span></code></pre><p><span>I then counted the SV types specifically on chromosome 9:</span></p><pre><code><span>awk '$1=="AppSpring_1.0.0_Hap1_Chr09"' CherBrave3.wholegenome.vcf \
  | grep -o 'SVTYPE=[^;]*' \
  | sort \
  | uniq -c</span></code></pre><p><span>Result:</span></p><pre><code><span>92   SVTYPE=BND
3392 SVTYPE=DEL
10   SVTYPE=DUP
2562 SVTYPE=INS
21   SVTYPE=INV</span></code></pre><p><span>I counted the total number of chromosome 9 SV records with:</span></p><pre><code><span>awk '$1=="AppSpring_1.0.0_Hap1_Chr09"' \
  CherBrave3.wholegenome.vcf | wc -l</span></code></pre><p><span>Result:</span></p><pre><code><span>6077</span></code></pre><div><hr></div><h2><span>13. Chromosome 9 SV Comparison</span></h2><p><span>The original chromosome 9 lab VCF was:</span></p><pre><code><span>/lustre/isaac24/proj/UTK0505/module3_data/analyses/03_cutesv/CherBrave3.vcf</span></code></pre><p><span>I counted the original lab SV types using:</span></p><pre><code><span>grep -v '^#' \
/lustre/isaac24/proj/UTK0505/module3_data/analyses/03_cutesv/CherBrave3.vcf \
  | grep -o 'SVTYPE=[^;]*' \
  | sort \
  | uniq -c</span></code></pre><p><span>The original chromosome 9 run contained:</span></p><pre><code><span>DEL = 15,608
DUP = 529
INS = 13,754
INV = 204</span></code></pre><p><span>The total was:</span></p><pre><code><span>30,095</span></code></pre><h3><span>Chromosome 9 Comparison

SV type    Chr9-only mapping    Chr9 after whole-genome mapping
DEL        15,608               3,392
INS        13,754               2,562
DUP           529                  10
INV           204                  21
BND/TRA         0                  92
TOTAL      30,095               6,077

The chromosome 9 SV count decreased from 30,095 to 6,077, a reduction of 24,018 calls, or approximately 80%.
<p><span>The chromosome 9 SV count decreased from </span><strong><span>30,095 to 6,077</span></strong><span>, a reduction of </span><strong><span>24,018 calls</span></strong><span>, or approximately </span><strong><span>80%</span></strong><span>.</span></p><p><span>I saved this comparison as a tab-separated file:</span></p><pre><code><span>cd /lustre/isaac24/proj/UTK0505/mabdelmo/test3_sv/03_comparison

printf "SV_type\tChr9_only\tWhole_genome_Chr9\nDEL\t15608\t3392\nINS\t13754\t2562\nDUP\t529\t10\nINV\t204\t21\nBND_TRA\t0\t92\nTOTAL\t30095\t6077\n" &gt; chr9_sv_comparison.tsv</span></code></pre><p><span>Full path:</span></p><pre><code><span>/lustre/isaac24/proj/UTK0505/mabdelmo/test3_sv/03_comparison/chr9_sv_comparison.tsv</span></code></pre><div><hr></div><h2><span>14. Reflection</span></h2><p><span>The chromosome 9-only mapping now looks very different after comparing it with the whole-genome run. The same 2,172,689 reads were used in both analyses, but only 1,947,086 mapped when chromosome 9 was the only reference, compared with 2,170,860 when the complete genome was available. The number of unmapped reads dropped from 225,603 to only 1,829. The chromosome 9-only run also had 6,204,293 non-primary alignments and 4,331,364 supplementary alignments, compared with 1,269,088 and 615,357, respectively, in the whole-genome run. The alignment error rate also dropped from 0.1235 to 0.0573. These values are red flags because they suggest that many reads did not have an appropriate place to map when chromosome 9 was the only reference.</span></p><p><span>The SV calls show the same pattern. In the original lab, chromosome 9 had 30,095 SV calls: 15,608 deletions, 13,754 insertions, 529 duplications, and 204 inversions. After mapping the reads to the complete genome, chromosome 9 had only 6,077 calls: 3,392 deletions, 2,562 insertions, 10 duplications, 21 inversions, and 92 breakends. This is about an 80% reduction. My interpretation is that many of the original chromosome 9 calls were likely caused by reads from other chromosomes mapping to similar regions on chromosome 9 because their true genomic locations were missing from the reference. Those unusual or split alignments could then be interpreted by cuteSV as structural variation.</span></p><p><span>There are situations where only a partial reference may be available. For example, a poorly studied organism may only have a draft assembly, some chromosomes may still be missing, or a project may only have a targeted genomic region available. Based on these results, I would be cautious about interpreting structural variants from that type of reference. In this experiment, using only chromosome 9 increased the apparent number of chromosome 9 SVs from 6,077 to 30,095. If I did not know the reference was incomplete, I could incorrectly conclude that chromosome 9 was extremely structurally different between Cherokee Brave and Appalachian Spring. This comparison shows that the completeness of the reference genome can strongly affect both read mapping and the biological conclusions made from structural-variant calling.</span></p><div><hr></div><h2><span>15. Main Output Files</span></h2><h3><span>BAM</span></h3><pre><code><span>/lustre/isaac24/proj/UTK0505/mabdelmo/test3_sv/01_wholegenome_minimap2/CherBrave3.wholegenome.bam</span></code></pre><h3><span>BAM Statistics</span></h3><pre><code><span>/lustre/isaac24/proj/UTK0505/mabdelmo/test3_sv/01_wholegenome_minimap2/CherBrave3.wholegenome.stats.txt</span></code></pre><h3><span>BAM Coverage</span></h3><pre><code><span>/lustre/isaac24/proj/UTK0505/mabdelmo/test3_sv/01_wholegenome_minimap2/CherBrave3.wholegenome.coverage.txt</span></code></pre><h3><span>Whole-Genome VCF</span></h3><pre><code><span>/lustre/isaac24/proj/UTK0505/mabdelmo/test3_sv/02_cutesv/CherBrave3.wholegenome.vcf</span></code></pre><h3><span>VCF Statistics</span></h3><pre><code><span>/lustre/isaac24/proj/UTK0505/mabdelmo/test3_sv/02_cutesv/CherBrave3.wholegenome.vcf.stats.txt</span></code></pre><h3><span>Chromosome 9 Comparison Table</span></h3><pre><code><span>/lustre/isaac24/proj/UTK0505/mabdelmo/test3_sv/03_comparison/chr9_sv_comparison.tsv</span></code></pre><!--EndFragment-->
</body>
</html>