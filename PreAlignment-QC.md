![RNA-seq Flowchart - Module 2](Images/RNA-seq_Flowchart2.png)

#1-vi. Pre-Alignment QC

You can use FastQC to get a sense of your data quality before alignment:
* http://www.bioinformatics.babraham.ac.uk/projects/fastqc/

Video Tutorial here: 
* http://www.youtube.com/watch?v=bz93ReOv87Y

Make an output directory, run FastQC on a fastq file, and view the outputs in Firefox:
```
    cd $RNAWORKING
    mkdir fastqc
    fastqc $RNARAW/HBR_Rep1_ERCC-Mix2_Build37-ErccTranscripts-chr22.read1.fastq.gz -outdir fastqc/
    firefox fastqc/HBR_Rep1_ERCC-Mix2_Build37-ErccTranscripts-chr22.read1_fastqc.html
```
Another useful QC program is SolexaQA++ (which can also do various trimming steps).
* http://solexaqa.sourceforge.net/

Make an output directory, run SolexaQA++ on a fastq file, and view some PDF outputs in a file browser window:
```
    mkdir solexaqa
    SolexaQA++ analysis $RNARAW/HBR_Rep1_ERCC-Mix2_Build37-ErccTranscripts-chr22.read1.fastq.gz -d solexaqa
    gnome-open solexaqa
```
---
##PRACTICAL EXERCISE 3

Assignment: Run FASTQC on one of the additional fastq files you downloaded in the previous practical exercise. 

* Hint: Remember that you stored this data in a separate working directory called ‘practice’.
* Hint: Use the same approach as above to get a copy of the fastq file on your local machine by downloading it from your cloud instance.

Run FASTQC on the file 'hcc1395_normal_1.fastq.gz' and answer these questions by examining the output.

* How many total sequences are there?
* What is the range (x - y) of read lengths observed?
* What is the most common average sequence quality score?
* What is the most common kmer that is observed?

Solution: When you are ready you can check your approach against the [Solutions](https://github.com/griffithlab/rnaseq_tutorial/wiki/Solutions#practical-exercise-3---qc)

---



| [[Previous Section|RNAseq-Data]] | [[This Section|PreAlignment-QC]]    | [[Next Section|Adapter-Trim]] |
|:--------------------------------:|:-----------------------------------:|:--------------------------:|
| [[Data|RNAseq-Data]]             | [[Data QC|PreAlignment-QC]]         | [[Adapter Trim|Adapter-Trim]]    |
