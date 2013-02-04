Following is a List of Examples for using Eddie

Adding a Run to the database:
`
`eddie4 -task uploadrun -par "Match Score=10,Mismatch Penalty=20,Gap Penalty=30,Max Gap=15,Match Window 50,Maximum coverage=0,Match repeat percent=150,Match Spacing=75,Default Quality=15,Default Template Quality=500,Max usable=25" -pdb 22-01-2013 -prg "Seqman NGen" -ver 4.1.2 -rtp ASSEMBLY

This will add an assembly run, the id of which is needed when uploading contig data. I haven't implementated a very good method for getting the run id. You can work it out by typing

``eddie4 -task uploadrun -list

Obviously, and better would be to look through the list in the database, SELECT * FROM run;