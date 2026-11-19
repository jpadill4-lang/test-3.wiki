Welcome to the test-3 wiki!

-----------------------------

mkdir -p ~/wg_run
nano ~/wg_run/map_wg.sh

#!/bin/bash
#SBATCH --job-name wg_minimap2_cutesv
#SBATCH --nodes=1
#SBATCH --cpus-per-task=8
#SBATCH -A ISAAC-UTK0505
#SBATCH --partition=campus
#SBATCH --qos=campus
#SBATCH --time=12:00:00
#SBATCH --mem=60G
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=jpadill4@utk.edu

set -euo pipefail

eval "$(conda shell.bash hook)"
conda activate svs

mkdir -p /nfs/home/jpadill4/wg_run
cd /nfs/home/jpadill4/wg_run

REF=/lustre/isaac24/proj/UTK0505/jpadill4/module3/module3_data/reference_genome/AppSpring_1.0.0_Hap1.Chr.fasta
READS=/nfs/home/jpadill4/module3/01_fastplong/CherBrave3.trimmed.fq.gz
SAMPLE=CherBrave3_wg

[ -s "$REF" ]   || { echo "Missing reference: $REF"; exit 1; }
[ -s "$READS" ] || { echo "Missing reads: $READS"; exit 1; }

# 1. Map to the WHOLE genome
minimap2 -a -x map-hifi -t 8 "$REF" "$READS" \
  | samtools sort -@ 4 -m 6G -O BAM -o "${SAMPLE}.bam"

samtools index "${SAMPLE}.bam"
samtools stats "${SAMPLE}.bam" > "${SAMPLE}.stats.txt"
samtools flagstat "${SAMPLE}.bam" > "${SAMPLE}.flagstat.txt"
samtools coverage "${SAMPLE}.bam" > "${SAMPLE}.coverage.txt"

# 2. Call SVs (same settings as the lab)
mkdir -p "${SAMPLE}_workdir"

cuteSV \
  "${SAMPLE}.bam" \
  "$REF" \
  "${SAMPLE}.vcf" \
  "${SAMPLE}_workdir" \
  --max_cluster_bias_INS 1000 \
  --diff_ratio_merging_INS 0.9 \
  --max_cluster_bias_DEL 1000 \
  --diff_ratio_merging_DEL 0.5 \
  --genotype \
  --threads 8