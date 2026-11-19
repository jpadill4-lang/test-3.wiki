Welcome to the test-3 wiki!

!/bin/bash
SBATCH --job-name fastplong
SBATCH --nodes=1
SBATCH --cpus-per-task=10
SBATCH -A ISAAC-UTK0505
SBATCH --partition=short
SBATCH --qos=short
SBATCH --time=02:00:00
SBATCH --mail-type=BEGIN,END,FAIL
SBATCH --mail-user=jpadill4@utk.edu

# Activate the conda environment
eval "$(conda shell.bash hook)"
conda activate svs

# Run fastplong on each of two sequence sets
fastplong \
  --in /lustre/isaac24/proj/UTK0505/jpadill4/module3_data/AppSpring2.fq.gz \
  --out AppSpring2.trimmed.fq.gz \
  --html AppSpring2.trimmed.html \
  --thread 10
fastplong \
  --in /lustre/isaac24/proj/UTK0505/module3_data/CherBrave3.fq.gz \
  --out CherBrave3.trimmed.fq.gz \
  --html CherBrave3.trimmed.html \
  --thread 10


  sbatch fastplong.qah

  squeue -u jpadill4

realpath CherBrave3.trimmed.fq.gz

ln -s /lustre/isaac24/proj/UTK0505/module3_data

mkdir -p ~/wg_run/ref
cp /lustre/isaac24/proj/UTK0505/module3_data/CherBrave3.fq.gz ~/wg_run/ref/
cd ~/wg_run/ref

eval "$(conda shell.bash hook)"
conda activate svs

REF=/nfs/home/jpadill4/wg_run/ref/CherBrave3.fq.gz
READS=/nfs/home/jpadill4/module3/01_fastplong/CherBrave3.trimmed.fq.gz

minimap2 -ax map-ont -t 10 $REF $READS \
  | samtools sort -@ 10 -o /nfs/home/jpadill4/wg_run/cher_wg.sorted.bam

samtools index /nfs/home/jpadill4/wg_run/cher_wg.sorted.bam
------------------------------------------------

#!/bin/bash
#SBATCH --job-name minimap2
#SBATCH --nodes=1
#SBATCH --cpus-per-task=8
#SBATCH -A ISAAC-UTK0505
#SBATCH --partition=campus
#SBATCH --qos=campus
#SBATCH --time=12:00:00
#SBATCH --mem=60G
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=jpadill4@utk.edu

# Activate the conda environment
eval "$(conda shell.bash hook)"
conda activate svs

# Run cutesv on two sequence sets
for BAM in /lustre/isaac24/proj/UTK0505/jpadill4/module
/*bam
do
# The */ matches any text ending with a forward slash.
SAMPLE="${BAM##*/}"
# second, remove .bam from the file name
SAMPLE="${SAMPLE%.bam}"

# We need a working directory, separate for each sample, for cutesv
mkdir -p ${SAMPLE}_workdir

cuteSV \
$BAM \
/lustre/isaac24/proj/UTK0505/module3_data/CherBrave3.fq.gz |
$SAMPLE.vcf \
${SAMPLE}_workdir \
-- max_cluster_bias_INS 1000 \
-- diff_ratio_merging_INS 0.9 \
-- max_cluster_bias_DEL 1000 \
-- diff_ratio_merging_DEL 0.5 \
-- genotype \
-- threads 8

done

