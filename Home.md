(HELLO, I was hoping to clean up some of this code and revisit my questions, I have had so many assignments, so if you are seeing this, I have still been playing with it on my own)


Welcome to the test-3 wiki!

-----------------------------

#!/bin/bash
#SBATCH --job-name minimap2
#SBATCH --nodes=1
#SBATCH --cpus-per-task=8
#SBATCH -A ISAAC-UTK0505
#SBATCH --partition=campus
#SBATCH --qos=campus
#SBATCH --time=08:00:00
#SBATCH --mem=60G
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=jpadill4@utk.edu

# Activate the conda environment
eval "$(conda shell.bash hook)"
conda activate svs

# Run minimap2 on two sequence sets
for FASTQ in /lustre/isaac24/proj/UTK0505/jpadill4/module3/01_fastplong/*trimmed.fq.gz
do

  # The */ matches any text ending with a forward slash.
  SAMPLE="${FASTQ##*/}"
  # second, remove trimmed.fq.gz from the file name
  SAMPLE="${SAMPLE%.trimmed.fq.gz}"

  # minimap2 memory is based on index size; samtools is memory per thread

  minimap2 \
  -a -x map-hifi \
  -t 7 \
  /lustre/isaac24/proj/UTK0505/module3_data/AppSpring_Hap1_Chr9.fasta \
  $FASTQ \
  | samtools sort -@ 7 -m 6G -O BAM \
  -o $SAMPLE.bam

  samtools index $SAMPLE.bam
  samtools stats $SAMPLE.bam > $SAMPLE.stats.txt
  samtools coverage $SAMPLE.bam > $SAMPLE.coverage.txt
done

mkdir -p ~/wg_run
nano ~/wg_run/fastplong_cb3.sh

#!/bin/bash
#SBATCH --job-name fastplong_cb3
#SBATCH --nodes=1
#SBATCH --cpus-per-task=10
#SBATCH -A ISAAC-UTK0505
#SBATCH --partition=short
#SBATCH --qos=short
#SBATCH --time=2:00:00
#SBATCH --mem=32G
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=jpadill4@utk.edu

set -euo pipefail

eval "$(conda shell.bash hook)"
conda activate svs

IN=/lustre/isaac24/proj/UTK0505/jpadill4/module3/module3_data/CherBrave3.fq.gz
OUTDIR=/lustre/isaac24/proj/UTK0505/jpadill4/module3/01_fastplong

[ -s "$IN" ] || { echo "Missing input: $IN"; exit 1; }
mkdir -p "$OUTDIR"
cd "$OUTDIR"

fastplong \
  --in "$IN" \
  --out CherBrave3.trimmed.fq.gz \
  --html CherBrave3.trimmed.html \
  --thread 10




  ls -lh /lustre/isaac24/proj/UTK0505/jpadill4/module3/01_fastplong/CherBrave3.trimmed.fq.gz







bcftools stats CherBrave3_wg.vcf > CherBrave3_wg.bcftools_stats.txt
SURVIVOR stats CherBrave3_wg.vcf -1 -1 -1 CherBrave3_wg.survivor_stats

bcftools stats ~/module3/CherBrave3.vcf > CherBrave3_lab.bcftools_stats.txt
SURVIVOR stats ~/module3/CherBrave3.vcf -1 -1 -1 CherBrave3_lab.survivor_stats

realpath CherBrave3_wg.stats.txt CherBrave3_wg.bcftools_stats.txt CherBrave3_wg.survivor_stats
  

  bcftools stats CherBrave3_wg.vcf > CherBrave3_wg.bcftools_stats.txt
SURVIVOR stats CherBrave3_wg.vcf -1 -1 -1 CherBrave3_wg.survivor_stats

bcftools stats $LAB/CherBrave3.vcf > CherBrave3_lab.bcftools_stats.txt
SURVIVOR stats $LAB/CherBrave3.vcf -1 -1 -1 CherBrave3_lab.survivor_stats

ls -lh CherBrave3_wg.* CherBrave3_lab.*







conda activate svs
cd /nfs/home/jpadill4/wg_run
LAB=/lustre/isaac24/proj/UTK0505/jpadill4/module3
FAI=$LAB/module3_data/reference_genome/AppSpring_1.0.0_Hap1.Chr.fasta.fai
CHR9=$(awk '$2==96476405 {print $1}' $FAI)
echo "chr9 name: $CHR9"

echo "--- WHOLE GENOME, chr9 calls by type ---"
bcftools view -H CherBrave3_wg.vcf | awk -v c="$CHR9" '$1==c' | grep -o 'SVTYPE=[A-Z]*' | sort | uniq -c

echo -n "reads on chr9, whole genome: "; samtools view -c -F 2308 CherBrave3_wg.bam "$CHR9"
echo -n "reads on chr9, lab:          "; samtools view -c -F 2308 $LAB/CherBrave3.bam

samtools flagstat $LAB/CherBrave3.bam > CherBrave3_lab.flagstat.txt
cat CherBrave3_lab.flagstat.txt
cat CherBrave3_wg.flagstat.txt



echo "=== LAB (chr 9 reference) ==="
awk 'NR==1 || NR==2' /lustre/isaac24/proj/UTK0505/jpadill4/module3/CherBrave3.coverage.txt

echo "=== WHOLE GENOME (chr 9 row) ==="
awk 'NR==1 || /Chr09/' /nfs/home/jpadill4/wg_run/CherBrave3_wg.coverage.txt

echo "=== LAB (chr 9 reference) ==="
awk 'NR==1 || NR==2' /lustre/isaac24/proj/UTK0505/jpadill4/module3/CherBrave3.coverage.txt

echo "=== WHOLE GENOME (chr 9 row) ==="
awk 'NR==1 || /Chr09/' /nfs/home/jpadill4/wg_run/CherBrave3_wg.coverage.txt



# Questions Response

In the lab, only 89.62% of primary reads mapped, while 99.91% mapped against the whole genome. The 1,947,083 reads landed on chromosome 9 in the lab, while the whole genome had 169,262 (7.8%). Chromosome 9's mean depth was 182× versus 25.6×, with mean MAPQ being 36.4 versus 52.7, so the lab's 98.22% mapped headline hid some mismapping. But I remember there being an error in the lab, which I thought I accounted for but upon rewatching the videos, I'm not entirely sure I did in my code? On another note, Chromosome 9 had 30,095 calls in lab versus 6,038 whole-genome in my code, breaking it down as, DEL 15,608 : 3,349, INS 13,754 : 2,573, DUP 529 : 13, INV 204 : 19, BND 0 : 84. So about 80% of the lab calls may have likely come from foreign reads forced onto chromosome 9, and BND can only appear once other chromosomes exist (I asked AI [claude] about this last sentence but don't fully understand). I imagine that we would be mapping long reads to partial references in the cases of either super rare non-model organisms in general, or extinct animals who may have had some DNA degradation? I definitely think this level of mismapping could lead me to the wrong conclusions especially in the cases where we do not have reliable long references. I would try to mitigate this not only methodologically by filtering but also by theoretically not jumping to conclusions to quickly and being transparent about the potential limitations of my study!

