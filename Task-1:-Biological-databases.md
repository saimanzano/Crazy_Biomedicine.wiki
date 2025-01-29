You work in a hospital doing epidemiological surveillance of infectious diseases. A colleague of yours in Colorado has sent you a file with some sequences: in the email, he says he's had 4 patients come with flu-like symptoms. They ran PCR-based diagnostics, but they do not resemble the seasonal variants in their region, and with 4 cases in such short time, he is concerned it may be the onset of an outbreak. He's asking for your proffessional opinion.

## Retrieve the patient sequences

The first thing we will do is inspect the file he has sent you. For that, download the `Patientseqs.fasta` file with the following command:

`wget https://raw.githubusercontent.com/saimanzano/Crazy_Biomedicine/refs/heads/master/data/Patientseqs.fasta` 

and then open it with the `head` command. 

**Questions**
1. What does the file look like? Is it a text file?
2. Can you guess the format of the file? (Hint: Look up the kind of [formats to store sequences ](https://www.animalgenome.org/bioinfo/resources/manuals/seqformats) commonly used in bioinformatics)

Now that you have been able to decypher how the information is stored in this format, try:

1. Retrieve the header information of all the sequences
2. Retrieve the header information of the third sequence only
2. Is it a nucleotide or a protein sequence?
2. Is it the whole viral genome? How do you know?


## Search the sequences

We will now use BLAST to query the NCBI-NR database. This database contains a non-redundant set of all known biological sequences stored by the National Center for Biotechnology Information (NCBI) from the United States. 

To do so:

1. Open again [the sequences](https://raw.githubusercontent.com/saimanzano/Crazy_Biomedicine/refs/heads/master/data/Patientseqs.fasta)
2. Go to [NCBI BLAST](https://blast.ncbi.nlm.nih.gov/Blast.cgi)
3. Select 'Protein BLAST' or 'Nucleotide BLAST' depending on the type of biological sequence you think you are working with :)
4. Paste the sequences in the box 


** Questions **

1. What viral species (look under 'Scientific name') is the closest hit for each sequence?
2. What percentage identity do they have to the best hit?


