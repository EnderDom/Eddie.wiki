Following is a List of Examples for using Eddie

_Note: All task will output help by using the -opts tag, the -h tag will output the main help_
`java -jar Eddie.jar -task somegenerictask -opts`

### Running UniVec

`java -jar Eddie.jar -task univec -i /home/dominic/PhD_Data/digest_original/durham_cDNA.fasta -q /home/dominic/PhD_Data/digest_original/durham_cDNA.qual -o /home/dominic/Desktop/`

### Alternatively, if you already the xml file

`java -jar Eddie.jar -task univec -i /home/dominic/PhD_Data/digest_original/durham_cDNA.fasta -q /home/dominic/PhD_Data/digest_original/durham_cDNA.qual -o /home/dominic/Desktop/ -x /home/dominic/Desktop/durham_cDNA0.xml`

This will also work with a fastq file, and you can used the -w tag to output a fastq file