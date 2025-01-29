Now we know we are likely dealing with Influenza A. It is also very likely that the strain is H5N1. 

We will now compare our sequences to the canonical Influenza H5N1 hemagglutinin.

## Pairwise sequence alignment

### Nucleotide sequence alignment 

1. Access the reference sequence for [Influenza A H5N1 Hemagglutinin](https://www.ncbi.nlm.nih.gov/gene/3654620)
2. Download the reference assembly in FASTA format, both for the nucleotides and the protein sequence.

Since our patient sequences are very similar to each other, and to speed things up, we will only compare the first patient sequence. Re-open the sequences file and copy the first sequence into a new text file. (Hint: This can also be done with the terminal! Try to find out how!)

3. Open the [MAFFT online server](https://mafft.cbrc.jp/alignment/server/index.html) and paste the patient sequence and the sequence from the reference.

4. Click "view" > "view this MSA in new window".

> **Questions**
> - Are the sequences the same length? How do you know?
> - What do the colors represent?
> - Can you identify any mutation(s)?
> - Does this have any effect in the protein sequence? What would you do to find out?

### Protein sequence alignment

Now we will translate the patient sequence to amino acids to see if these mutations have any impact on the sequence at protein level. The reference sequence is already downloaded in protein format :)

1. Look at the length of the reference sequence in nucleotide format and in protein format. 

> **Questions**
> -  Is the one in protein format longer or shorter? Why?

2. Translate the patient sequence into protein format using a [translate tool](https://web.expasy.org/translate/)

> **Questions**
> - Why are there different versions of the protein sequence? 
> - What is an open reading frame? Which one is the longest open reading frame (ORF)?

3. Copy the highlighted ORF into a text file (hint it should be the same as [this sequence]( https://www.ncbi.nlm.nih.gov/protein/XDJ26643.1?report=fasta))
3. Re-do the MAFFT alignment using the protein sequences this time. Visualize it in a new window

**Questions**
- Now are there more or less mutations than before? Why? 
- Are now the sequences the same length? Did the sequence length disparity have any impact?
- Do you think this affected the structure of the protein? What would you do to find out?
