# Metagenomics-based microbiome profiling

Latest benchmarking of metagenomics tools ([https://doi.org/10.1038/nmeth.4458](https://doi.org/10.1038/nmeth.4458))  has shown a lack of bioinformatics methods with a good balance in precision and sensitivity. This is a really important frontier of bioinformatics with the need for improved tools. 

# Methods for RNA-Seq analysis

## RNA Sequencing
Before a sample can be sequenced, the sample must be prepared into a sequencing library.  The library consists of short fragments of DNA that represent the input to be sequenced.  To prepare a library, RNA extracted from a sample is converted into cDNA molecules. This is done because sequencing machines can only accept DNA molecules.   The number of RNA molecules available at the beginning of the experiment is often too small to work with and requires amplification by PCR.   After amplification, the cDNA molecules are fragmented into short fragments called reads.  The machine’s accuracy decreases with increasing lengths of DNA due to the limits of the technology.  The machine then discovers the sequence of base pairs (As, Cs, Gs. and Ts) that are encoded in the RNA samples - one short read at a time.   The sequencer, an NGS machine such as the Illumina, outputs a file called the FASTQ file which contains the bases.  
