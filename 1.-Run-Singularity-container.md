We highly recommend using this tool via the provided Singularity container. This container has exactly the same functionality as the original scripts in GitHub.
This tool takes as input a BAM or CRAM file containing PAIRED-end reads, or a fastq file. BAM/CRAM files with single-end reads are NOT supported.

### when you use your BAM file as an input
```
singularity exec int_HHV6_recon_[version].sif recon \
-alignmentin \
-b your_file.bam \
-p 4
```

### when you use your CRAM file as an input
```
singularity exec int_HHV6_recon_[version].sif recon \
-alignmentin \
-c your_file.cram \
-fa /path/to/reference_genome_of_cram.fa \
-p 4
```

### when you use your fastq files as inputs
```
singularity exec int_HHV6_recon_[version].sif recon \
-fastqin \
-fq1 your_file_1.fastq \
-fq2 your_file_2.fastq \
-p 4
```
