<html>
<body>
<!--StartFragment--><h1>Test 3 - Option 1: Structural Variants</h1><h2>Overview</h2><p>For Test 3, I chose <strong>Option 1: Structural Variants</strong>. The goal was to repeat the Cherokee Brave structural-variant workflow from the class lab, but this time map the reads against the <strong>complete Appalachian Spring reference genome</strong> rather than chromosome 9 alone.</p><p>In the original lab, the Cherokee Brave HiFi reads were mapped only to chromosome 9. Because the reads came from the whole genome, I wanted to see how giving them the complete reference affected the mapping statistics and the number of structural variants called on chromosome 9.</p><p>I used the already-trimmed Cherokee Brave reads from the lab and did not rerun fastplong.</p><hr><h2>1. Project Setup</h2><p>I created a separate directory for the Test 3 analysis.</p><pre dir="ltr"><code>cd /lustre/isaac24/proj/UTK0505/mabdelmo

mkdir -p test3_sv
cd test3_sv

mkdir -p 01_wholegenome_minimap2
mkdir -p 02_cutesv
mkdir -p 03_comparison</code></pre><p>The directory structure was:</p><pre dir="ltr"><code>test3_sv/
├── 01_wholegenome_minimap2
├── 02_cutesv
└── 03_comparison</code></pre><p>Full project path:</p><pre dir="ltr"><code>/lustre/isaac24/proj/UTK0505/mabdelmo/test3_sv</code></pre><hr><h2>2. Input Data</h2><h3>Cherokee Brave Reads</h3><p>I used the Cherokee Brave HiFi reads that had already been trimmed during the class lab.</p><pre dir="ltr"><code>/lustre/isaac24/proj/UTK0505/module3_data/analyses/01_fastplong/CherBrave3.trimmed.fq.gz</code></pre><p>I did not rerun fastplong.</p><h3>Whole-Genome Reference</h3><p>The complete Appalachian Spring reference supplied for Test 3 was:</p><pre dir="ltr"><code>/lustre/isaac24/proj/UTK0505/test3_option1/genome_assembly/AppSpring_1.0.0_Hap1.Chr.fasta</code></pre><p>A prebuilt minimap2 index for the same reference was available at:</p><pre dir="ltr"><code>/lustre/isaac24/proj/UTK0505/module3_data/reference_genome/AppSpring_1.0.0_Hap1.Chr.mmi</code></pre><p>Because the FASTA and minimap2 index were located in different class directories, I checked that the FASTA used to build the index was identical to the FASTA supplied for the test.</p><pre dir="ltr"><code>md5sum \
/lustre/isaac24/proj/UTK0505/test3_option1/genome_assembly/AppSpring_1.0.0_Hap1.Chr.fasta \
/lustre/isaac24/proj/UTK0505/module3_data/reference_genome/AppSpring_1.0.0_Hap1.Chr.fasta</code></pre><p>Both files produced the same checksum:</p><pre dir="ltr"><code>105a69e482cc65a82d9b4140df7018c1</code></pre><p>This confirmed that the minimap2 index corresponded to the same whole-genome reference supplied for Test 3.</p><hr><h2>3. Software</h2><p>I used the <code dir="ltr">svs</code> conda environment.</p><pre dir="ltr"><code>conda activate svs

which minimap2
which samtools
which cuteSV
which SURVIVOR</code></pre><p>Software versions used included:</p><pre dir="ltr"><code>minimap2 2.31-r1302
samtools 1.24
cuteSV 2.1.4</code></pre><hr><h2>4. Whole-Genome Mapping with minimap2</h2><p>I mapped the already-trimmed Cherokee Brave HiFi reads against the complete Appalachian Spring reference genome using minimap2 with the HiFi preset.</p><p>Working directory:</p><pre dir="ltr"><code>cd /lustre/isaac24/proj/UTK0505/mabdelmo/test3_sv/01_wholegenome_minimap2</code></pre><p>I created the SLURM script <code dir="ltr">minimap2_wholegenome.qsh</code>.</p><pre dir="ltr"><code>#!/bin/bash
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
  &gt; ${PREFIX}.coverage.txt</code></pre><p>I submitted the job with:</p><pre dir="ltr"><code>sbatch minimap2_wholegenome.qsh</code></pre><p>The job ID was:</p><pre dir="ltr"><code>6568240</code></pre><p>I checked the final job status using:</p><pre dir="ltr"><code>sacct -j 6568240 --format=JobID,JobName,State,Elapsed,ExitCode</code></pre><p>The job completed successfully:</p><pre dir="ltr"><code>JobID       JobName       State      Elapsed    ExitCode
6568240     CB_wholeg+    COMPLETED  06:31:35   0:0</code></pre><hr><h2>5. Whole-Genome BAM Outputs</h2><p>The main BAM file was:</p><pre dir="ltr"><code>/lustre/isaac24/proj/UTK0505/mabdelmo/test3_sv/01_wholegenome_minimap2/CherBrave3.wholegenome.bam</code></pre><p>BAM index:</p><pre dir="ltr"><code>/lustre/isaac24/proj/UTK0505/mabdelmo/test3_sv/01_wholegenome_minimap2/CherBrave3.wholegenome.bam.bai</code></pre><h3>Required BAM Statistics File</h3><pre dir="ltr"><code>/lustre/isaac24/proj/UTK0505/mabdelmo/test3_sv/01_wholegenome_minimap2/CherBrave3.wholegenome.stats.txt</code></pre><p>Coverage file:</p><pre dir="ltr"><code>/lustre/isaac24/proj/UTK0505/mabdelmo/test3_sv/01_wholegenome_minimap2/CherBrave3.wholegenome.coverage.txt</code></pre><p>I also checked the BAM for obvious file corruption:</p><pre dir="ltr"><code>conda activate svs
samtools quickcheck -v CherBrave3.wholegenome.bam</code></pre><p>The command returned no output, indicating that <code dir="ltr">samtools quickcheck</code> did not detect a problem with the BAM.</p><hr><h2>6. Whole-Genome Mapping Statistics</h2><p>I extracted the main summary values using:</p><pre dir="ltr"><code>grep '^SN' CherBrave3.wholegenome.stats.txt | head -n 35</code></pre><p>Important results were:</p><pre dir="ltr"><code>raw total sequences:          2,172,689
reads mapped:                 2,170,860
reads unmapped:                   1,829
reads MQ0:                        2,134
non-primary alignments:       1,269,088
supplementary alignments:       615,357
bases mapped:              32,280,341,551
bases mapped (cigar):      31,987,875,963
error rate:                   0.05733621
average read length:              14,866
maximum read length:              52,767</code></pre><hr><h2>7. Comparison with the Chromosome 9 Lab Mapping</h2><p>The chromosome 9 lab mapping statistics came from:</p><pre dir="ltr"><code>/lustre/isaac24/proj/UTK0505/module3_data/analyses/02_minimap2/CherBrave3.stats.txt</code></pre><p>The most informative mapping values were:</p><div><div><div>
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

</div></div></div><p>The chromosome 9 SV count decreased from <strong>30,095 to 6,077</strong>, a reduction of <strong>24,018 calls</strong>, or approximately <strong>80%</strong>.</p><p>I saved this comparison as a tab-separated file:</p><pre dir="ltr"><code>cd /lustre/isaac24/proj/UTK0505/mabdelmo/test3_sv/03_comparison
<html>
<body>
<!--StartFragment--><h2>8. Structural-Variant Calling with cuteSV</h2><p>After confirming that the whole-genome BAM was produced correctly, I used cuteSV to call structural variants.</p><p>Working directory:</p><pre dir="ltr"><code>cd /lustre/isaac24/proj/UTK0505/mabdelmo/test3_sv/02_cutesv</code></pre><p>I created the SLURM script <code dir="ltr">cutesv_wholegenome.qsh</code>.</p><pre dir="ltr"><code>#!/bin/bash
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
  --threads 8</code></pre><p>I submitted the job with:</p><pre dir="ltr"><code>sbatch cutesv_wholegenome.qsh</code></pre><p>The job ID was:</p><pre dir="ltr"><code>6579634</code></pre><p>I checked its final status with:</p><pre dir="ltr"><code>sacct -j 6579634 --format=JobID,JobName,State,Elapsed,ExitCode</code></pre><p>The job completed successfully:</p><pre dir="ltr"><code>6579634       CB_cuteSV  COMPLETED   00:03:08   0:0</code></pre><hr><h2>9. Whole-Genome VCF Output</h2><p>The resulting VCF was:</p><pre dir="ltr"><code>/lustre/isaac24/proj/UTK0505/mabdelmo/test3_sv/02_cutesv/CherBrave3.wholegenome.vcf</code></pre><hr><h2>10. VCF Statistics with SURVIVOR</h2><p>I generated statistics for the whole-genome VCF using:</p><pre dir="ltr"><code>SURVIVOR stats \
  CherBrave3.wholegenome.vcf \
  -1 -1 -1 \
  CherBrave3.wholegenome.vcf.stats.txt</code></pre><h3>Required VCF Statistics File</h3><pre dir="ltr"><code>/lustre/isaac24/proj/UTK0505/mabdelmo/test3_sv/02_cutesv/CherBrave3.wholegenome.vcf.stats.txt</code></pre><p>SURVIVOR reported:</p><pre dir="ltr"><code>Total   DEL     DUP   INS     INV   TRA
77345   41179   145   33360   326   2335</code></pre><p>I also confirmed the SV types directly from the VCF:</p><pre dir="ltr"><code>grep -v '^#' CherBrave3.wholegenome.vcf \
  | grep -o 'SVTYPE=[^;]*' \
  | sort \
  | uniq -c</code></pre><p>Result:</p><pre dir="ltr"><code>2335  SVTYPE=BND
41179 SVTYPE=DEL
145   SVTYPE=DUP
33360 SVTYPE=INS
326   SVTYPE=INV</code></pre><p>The whole-genome analysis therefore contained <strong>77,345 structural-variant calls</strong>.</p><hr><h2>11. Whole-Genome SV Size Distribution</h2><p>The SURVIVOR statistics file gave the following size distribution:</p><div><div><div>
Size | DEL | DUP | INV | INS | TRA
-- | -- | -- | -- | -- | --
0-50 bp | 14,827 | 0 | 0 | 12,820 | 2,335
50-100 bp | 9,141 | 0 | 0 | 8,124 | 0
100-1,000 bp | 9,531 | 3 | 103 | 8,421 | 0
1,000-10,000 bp | 5,832 | 62 | 96 | 3,871 | 0
>10,000 bp | 1,848 | 80 | 127 | 124 | 0

</div></div></div><p>The chromosome 9 SV count decreased from <strong>30,095 to 6,077</strong>, a reduction of <strong>24,018 calls</strong>, or approximately <strong>80%</strong>.</p><p>I saved this comparison as a tab-separated file:</p><pre dir="ltr"><code>cd /lustre/isaac24/proj/UTK0505/mabdelmo/test3_sv/03_comparison

printf "SV_type\tChr9_only\tWhole_genome_Chr9\nDEL\t15608\t3392\nINS\t13754\t2562\nDUP\t529\t10\nINV\t204\t21\nBND_TRA\t0\t92\nTOTAL\t30095\t6077\n" &gt; chr9_sv_comparison.tsv</code></pre><p>Full path:</p><pre dir="ltr"><code>/lustre/isaac24/proj/UTK0505/mabdelmo/test3_sv/03_comparison/chr9_sv_comparison.t</code></pre><!--EndFragment-->
</body>
</html>

printf "SV_type\tChr9_only\tWhole_genome_Chr9\nDEL\t15608\t3392\nINS\t13754\t2562\nDUP\t529\t10\nINV\t204\t21\nBND_TRA\t0\t92\nTOTAL\t30095\t6077\n" &gt; chr9_sv_comparison.tsv</code></pre><p>Full path:</p><pre dir="ltr"><code>/lustre/isaac24/proj/UTK0505/mabdelmo/test3_sv/03_comparison/chr9_sv_comparison.tsv</code></pre><hr><h2>14. Reflection</h2><p>The chromosome 9-only mapping looks very different after comparing it with the whole-genome run. The same <strong>2,172,689 reads</strong> were used in both analyses, but only <strong>1,947,086 reads mapped</strong> when chromosome 9 was the only reference, compared with <strong>2,170,860 reads</strong> when the complete genome was available. The number of unmapped reads dropped from <strong>225,603 to only 1,829</strong>. The chromosome 9-only run also had <strong>6,204,293 non-primary alignments</strong> and <strong>4,331,364 supplementary alignments</strong>, compared with <strong>1,269,088 non-primary alignments</strong> and <strong>615,357 supplementary alignments</strong> in the whole-genome run. The alignment error rate also dropped from <strong>0.1235 to 0.0573</strong>. These values are red flags because they suggest that many reads did not have an appropriate place to map when chromosome 9 was the only available reference. Reads originating elsewhere in the genome could either remain unmapped or align imperfectly to similar sequences on chromosome 9.</p><p>The structural-variant calls show the same pattern. In the original lab, chromosome 9 had <strong>30,095 SV calls</strong>, including <strong>15,608 deletions, 13,754 insertions, 529 duplications, and 204 inversions</strong>. After mapping the same reads against the complete genome, chromosome 9 had only <strong>6,077 calls</strong>, including <strong>3,392 deletions, 2,562 insertions, 10 duplications, 21 inversions, and 92 breakends</strong>. This is approximately an <strong>80% reduction</strong> in chromosome 9 SV calls. My interpretation is that many of the original chromosome 9 calls were likely related to mismapping. When only chromosome 9 was available, reads originating from other chromosomes could align to similar or repetitive chromosome 9 regions. Those abnormal, split, or ambiguous alignments could then contribute to apparent SV signals. Providing the complete reference allowed many of those reads to map to more appropriate genomic locations.</p><p>There are realistic situations where only a partial reference may be available. For example, a poorly studied organism may have only a fragmented draft assembly, certain chromosomes or repetitive regions may be missing from an assembly, or a project may only have a targeted genomic region available. Based on these results, I would be cautious about interpreting structural variants from an incomplete reference. In this analysis, using only chromosome 9 increased the apparent chromosome 9 SV count from <strong>6,077 to 30,095</strong>. If I did not know that the reference was incomplete, I could incorrectly conclude that chromosome 9 was extremely structurally different between Cherokee Brave and Appalachian Spring. This result demonstrates that reference completeness can strongly influence read mapping, SV calling, and ultimately the biological conclusions drawn from the analysis.</p><hr><h2>15. Main Output Files</h2><h3>BAM</h3><pre dir="ltr"><code>/lustre/isaac24/proj/UTK0505/mabdelmo/test3_sv/01_wholegenome_minimap2/CherBrave3.wholegenome.bam</code></pre><h3>BAM Index</h3><pre dir="ltr"><code>/lustre/isaac24/proj/UTK0505/mabdelmo/test3_sv/01_wholegenome_minimap2/CherBrave3.wholegenome.bam.bai</code></pre><h3>BAM Statistics</h3><pre dir="ltr"><code>/lustre/isaac24/proj/UTK0505/mabdelmo/test3_sv/01_wholegenome_minimap2/CherBrave3.wholegenome.stats.txt</code></pre><h3>BAM Coverage</h3><pre dir="ltr"><code>/lustre/isaac24/proj/UTK0505/mabdelmo/test3_sv/01_wholegenome_minimap2/CherBrave3.wholegenome.coverage.txt</code></pre><h3>Whole-Genome VCF</h3><pre dir="ltr"><code>/lustre/isaac24/proj/UTK0505/mabdelmo/test3_sv/02_cutesv/CherBrave3.wholegenome.vcf</code></pre><h3>VCF Statistics</h3><pre dir="ltr"><code>/lustre/isaac24/proj/UTK0505/mabdelmo/test3_sv/02_cutesv/CherBrave3.wholegenome.vcf.stats.txt</code></pre><h3>Chromosome 9 Comparison Table</h3><pre dir="ltr"><code>/lustre/isaac24/proj/UTK0505/mabdelmo/test3_sv/03_comparison/chr9_sv_comparison.t</code></pre><!--EndFragment-->
</body>
</html>