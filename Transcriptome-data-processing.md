## All steps described below can be executed by executing a single SnakeMake workflow

1. Go to the folder containing the raw reads.
Then run:
```
scmo_workflow.py cs2
```
This creates the Snakefile containing all the required steps and a config file. 

2. Edit the config file (config.json), make sure to set the right path to a reference Fasta file and optionally pick a different mapper or bin sizes.

3. Execute the workflow locally by running `snakemake` or run on a cluster by using of the commands shown by `scmo_workflow.py`. Important: when running from a conda environment, do not forget to use --use-conda! <p>
Example submission using submission.py and a conda environment: `submission.py "source activate conda;snakemake --use-conda --cluster sge_wrapper.py --jobs 20 --restart-times 3" -y -time 50 -m 2 -N cs2_snakemake`

[The workflow code can be found here](https://github.com/BuysDB/SingleCellMultiOmics/tree/master/singlecellmultiomics/snakemake_workflows)

***

This workflow:
    Starts off from a folder containing all fastq files
    - Detects libraries
    - Demultiplexes per library, automatically detecting the right barcodes
    - Trims using cutadapt
    - Maps using STAR, sorts and indexes the reads per library
    - uses featureCounting
    - Tags and demultiplexes

    - Creates count tables for deduplicated and non-deduplicated counts:
       -> Count table containing rows with gene information and columns with cell information 