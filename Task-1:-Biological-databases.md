You work in a hospital doing epidemiological surveillance of infectious diseases. A colleague of yours in Colorado has sent you a file with some sequences: in the email, he says he's had 4 patients come with flu-like symptoms. They ran PCR-based diagnostics, but they do not resemble the seasonal variants in their region, and with 4 cases in such short time, he is concerned it may be the onset of an outbreak. He's asking for your proffessional opinion.

## Retrieve the patient sequences

The first thing we will do is inspect the file he has sent you. For that, download the `Patientseqs.fasta` file with the following command:

`wget https://raw.githubusercontent.com/saimanzano/Crazy_Biomedicine/refs/heads/master/data/Patientseqs.fasta` 

and then open it with the `head` command. 

**Questions**
1. Is it a nucleotide or a protein sequence?
2. Is it the whole viral genome? How do you know?
3. How are the sequences called? This is important so we can identify them after


## Search the sequences

We will now use BLAST to see

## Generate our first gene tree

I have pre-generated a sampling of Alpha, Beta and Gammainfluenza viruses. We will now run our first tree inference! Woo!

