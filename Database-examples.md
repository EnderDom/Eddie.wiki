Following is a List of Examples for using Eddie

### Creating the BioSQL database
This is supposed to be relatively straight forward, but i've not tested what happens if you already have a partial database, probably best to start from scratch and then copy data over.

_java -jar Eddie.jar -task sqladmin -setup_

This will even try to upload but if you haven't already made a database then it will try and create one. Note this database is set in eddie.properties, default is biosql_eddie... I think...

### Uploading a fasta file of sequence reads to the database:

_java -jar Eddie.jar -task sqluploader -u -i /home/dominic/PhD_Data/digest_trimmed/durham_cDNA_trimmed.fasta_

**This will take a long time. On my desktop, is around 25,000 reads an hour, on the university server it was about 250,000 an hour, plan accordingly.**

### Adding a Run to the database:

_java -jar Eddie.jar -task uploadrun -par "Match Score=10,Mismatch Penalty=20,Gap Penalty=30,Max Gap=15,Match Window 50,Maximum coverage=0,Match repeat percent=150,Match Spacing=75,Default Quality=15,Default Template Quality=500,Max usable=25" -pdb 22-01-2013 -prg "Seqman NGen" -ver 4.1.2 -rtp ASSEMBLY_

This will add an assembly run, the id of which is needed when uploading contig data. I haven't implementated a very good method for getting the run id. You can work it out by typing

_java -jar Eddie.jar eddie4 -task uploadrun -list_

Obviously, and better would be to look through the list in the database, SELECT * FROM run;