#Icing

## The name
The MinION (Oxford Nanopore) systems are relatively simple to use, and _icing_ is HLA typing workflow based on long-range amplicon PCR that is using long reads from this sequencing platform. Hence the name: MinION rhymes with mignon that is a sort of cake in Hungary ([minyon](https://www.google.com/search?q=minyon+sutemeny)); there is usually some icing on it.

## The workflow
Is written in [nextflow](http://www.nextflow.io/) that is a DSL to make a framework around other tools used in the pipeline. To run icing you will need not only nextflow, but other tools included like BWA and canu. Once they are installed and configured correctly, the workflow should run by reading raw FASTQ files and printing out HLA genotypes.
