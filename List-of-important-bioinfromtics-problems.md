# Metagenomics-based microbiome profiling

Latest benchmarking of metagenomics tools ([https://doi.org/10.1038/nmeth.4458](https://doi.org/10.1038/nmeth.4458))  has shown a lack of bioinformatics methods with a good balance in precision and sensitivity. This is a really important frontier of bioinformatics with the need for improved tools. 

# Methods for RNA-Seq analysis

## RNA Sequencing
Before a sample can be sequenced, the sample must be prepared into a sequencing library.  The library consists of short fragments of DNA that represent the input to be sequenced.  To prepare a library, RNA extracted from a sample is converted into cDNA molecules. This is done because sequencing machines can only accept DNA molecules.   The number of RNA molecules available at the beginning of the experiment is often too small to work with and requires amplification by PCR.   After amplification, the cDNA molecules are fragmented into short fragments called reads.  The machine’s accuracy decreases with increasing lengths of DNA due to the limits of the technology.  The machine then discovers the sequence of base pairs (As, Cs, Gs. and Ts) that are encoded in the RNA samples - one short read at a time.   The sequencer, an NGS machine such as the Illumina, outputs a file called the FASTQ file which contains the bases.  

![](https://github.com/smangul1/online.bioinformatics/blob/master/NGS.png)

Sequencing: RNA-Seq library preparation is the process of creating short sequencing reads.   The steps consist of first converting the RNA into cDNA and then amplifying the cDNA by PCR to detect the sequences and lastly cutting the genetic information into short pieces called reads.  After the sequencing reads are prepared, they are sequenced in a Next Generation Sequencer which outputs a file containing the read sequences.  


## Read alignment
Read Alignment
After obtaining the reads from the NGS machine, often the next step is read alignment, also called read mapping.
In read alignment, the genome is given and the goal is to find the position in the genome with a sequence that matches the read sequence.  Since genomes have repeats, there are often reads which align to multiple parts of the genome equally well.  Software such as BWA and Bowtie assign reads to match regions, also called loci, in a random fashion.

