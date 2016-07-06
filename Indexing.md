![RNA-seq Flowchart - Module 2](Images/RNA-seq_Flowchart2.png)

#1-iv. Indexing

###Create a bowtie2 index

Create a bowtie index for chr22 and the ERCC spike-in sequences and write it to a 'bwt' sub-directory:

	cd $RNAWORKING
        mkdir fasta
        tar -xzvf $RNARAW/chr22_ERCC92.tar.gz --directory fasta
        ls fasta
        mkdir index
        bowtie2-build fasta/chr22_ERCC92.fa index/chr22_ERCC92
        ls index

To create an index for the full hg19 genome instead of just chr22 you would do the following:
```

#bowtie2-build fasta/hg19.fa index/hg19

```

---
###OPTIONAL ALTERNATIVE - STAR indexes
Create index files for use with STAR

	cd $RNA_HOME/refs/hg19/
	mkdir -p star/chr22_ERCC92
	STAR --runMode genomeGenerate --genomeDir $RNA_HOME/refs/hg19/star/chr22_ERCC92 --genomeFastaFiles $RNA_HOME/refs/hg19/fasta/chr22_ERCC92/chr22_ERCC92.fa --runThreadN 8 --sjdbGTFfile $RNA_HOME/refs/hg19/genes/genes_chr22_ERCC92.gtf --sjdbOverhang 100

####END OF OPTIONAL ALTERNATIVE - STAR indexes
---
####OPTIONAL ALTERNATIVE - HISAT2 indexes
Create reference and splice site index files for use with HISAT2

	cd $RNA_HOME/refs/hg19/
	mkdir -p hisat2/chr22_ERCC92
	hisat2-build $RNA_HOME/refs/hg19/fasta/chr22_ERCC92/chr22_ERCC92.fa $RNA_HOME/refs/hg19/hisat2/chr22_ERCC92/chr22_ERCC92

	extract_splice_sites.py $RNA_HOME/refs/hg19/genes/genes_chr22_ERCC92.gtf > $RNA_HOME/refs/hg19/hisat2/chr22_ERCC92/splicesites.txt

####END OF OPTIONAL ALTERNATIVE - HISAT2 indexes
---

| [[Previous Section|Annotation]] | [[This Section|Indexing]]   | [[Next Section|RNAseq-Data]] |
|:-------------------------------:|:---------------------------:|:----------------------------:|
| [[Annotations|Annotation]]       | [[Indexing|Indexing]]       | [[Data|RNAseq-Data]]         |
