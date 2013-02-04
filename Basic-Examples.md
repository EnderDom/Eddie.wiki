Following is a List of Examples for using Eddie

**Note: All task will output help by using the -opts tag, the -h tag will output the main help**

_java -jar Eddie.jar -task somegenerictask -opts_

### Running UniVec
Univec uses blastn which is an external application. The blast suite will need to be installed and the binary directory pointed to in eddie.properties.

_java -jar Eddie.jar -task univec -i /home/dominic/PhD_Data/digest_original/durham_cDNA.fasta
 -q /home/dominic/PhD_Data/digest_original/durham_cDNA.qual -o /home/dominic/Desktop/_

### Alternatively, if you already have the xml file

_java -jar Eddie.jar -task univec -i /home/dominic/PhD_Data/digest_original/durham_cDNA.fasta 
-q /home/dominic/PhD_Data/digest_original/durham_cDNA.qual -o /home/dominic/Desktop/ -x /home/dominic/Desktop/durham_cDNA0.xml_

This will also work with a fastq file, and you can used the -w tag to output a fastq file