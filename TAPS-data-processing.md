# TAPS 

Add paper and protocol information


# Data processing

To obtain a count table the following steps have to be performed:
- Demultiplexing 
- Adapter trimming
- Mapping
- Molecule assignment
- Count table generation

## Install package
As described on the main page, install singlecellmultiomics package.
```{bash}
git clone https://github.com/BuysDB/SingleCellMultiOmics
pip install ./SingleCellMultiOmics
```


## Demultiplexing
Demultiplexing adds UMI, cell, sample, and sequencing index information to the header of the FastQ file.  

The demultiplexer uses barcodes available in the [barcodes folder](https://github.com/BuysDB/SingleCellMultiOmics/tree/master/singlecellmultiomics/modularDemultiplexer/barcodes). The right set of barcodes is automatically detected if -use is not supplied.

Assume you are located in a directory with fastq files:
```
example_HYLVHBGX5_S7_L001_R1_001.fastq.gz
example_HYLVHBGX5_S7_L001_R2_001.fastq.gz
example_HYLVHBGX5_S7_L002_R1_001.fastq.gz
example_HYLVHBGX5_S7_L002_R2_001.fastq.gz
example_HYLVHBGX5_S7_L003_R1_001.fastq.gz
example_HYLVHBGX5_S7_L003_R2_001.fastq.gz
example_HYLVHBGX5_S7_L004_R1_001.fastq.gz
```

To then autodetect the right barcodes and demultiplex run:
```
demux.py *.gz --y -merge _
```
It can be useful to additionally supply ```-hd 1```, which will assign fragments with a single differing base to the closest cell barcode. This gains 5~20% of demultiplexed reads. The effect can be assessed by running with ```-hd 1``` but not supplying the ```--y```, this will perform a dry run on a small subset of reads.

This will create a folder ./raw_demultiplexed
Inside the folder there will be 4 files:
```
demultiplexedR1.fastq.gz # accepted and demultiplexed R1 reads
demultiplexedR2.fastq.gz # accepted and demultiplexed R2 reads
rejectsR1.fastq.gz # rejected R1 reads
rejectsR2.fastq.gz # rejected R2 reads
```

## Adapter trimming
removes residual primers, this improves mapping performance:
```
cutadapt -o trimmed.R1.fastq.gz -p trimmed.R2.fastq.gz demultiplexedR1.fastq.gz demultiplexedR2.fastq.gz -m 3 -a "IlluminaSmallAdapterConcatBait=GGAACTCCAGTCACNNNNNNATCTCGTATGCCGTCTTCTGCTT" -a "IlluminaIndexAdapter=GGAATTCTCGGGTGCCAAGGAACTCCAGTCACN{6}ATCTCGTATGCCGTCTTCTGCTTG"  -A "IlluminaPairedEndPCRPrimer2.0=AGATCGGAAGAGCGN{6}CAGGAATGCCGAGACCGATCTCGTATGCCGTCTTCTGCTTG;min_overlap=5" -A "universalPrimer=GATCGTCGGACTGTAGAACTCTGAACGTGTAGATCTCGGTGGTCGCCGTATCATT;min_overlap=5" -a  "IlluminaGEX=TTTTTAATGATACGGCGACCACCGAGATCTACACGTTCAGAGTTCTACAGTCCGACGATC;min_overlap=5" -a "IlluminaMultiplexingPCRPrimer=GGAACTCCAGTCACN{6}TCTCGTATGCCGTCTTCTGCTTG;min_overlap=5" -A "Aseq=TGGCACCCGAGAATTCCA" -a "Aseq=TGGCACCCGAGAATTCCA"  -a "illuminaSmallRNAAdapter=TCGTATGCCGTCTTCTGCTTGT"
```

## Mapping
Use your mapper of preference to map the reads.

## Molecule assignment, consensus calling, methylation calling

All these steps are performed by `bamtagmultiome.py`.

In the most simple approach the reads are assigned to molecules and the molecule consensus is determined by majority voting. Then the methylation calls are recorded following the Bismark specifications.
```
bamtagmultiome.py sorted.bam -ref [reference_fasta_path] -method nla_taps -o tagged.bam --multiprocess --consensus
```

For haplotype aware calls a vcf with haplotype specific SNPs can be supplied using the -alleles flag.
```
bamtagmultiome.py sorted.bam -ref [reference_fasta_path] -method nla_taps -o tagged.bam -alleles [alleles.vcf.gz]  --multiprocess --consensus
```
The assigned haplotype is stored in the `DA` tag and the evidence for the assignment is stored in the `ap` tag.

