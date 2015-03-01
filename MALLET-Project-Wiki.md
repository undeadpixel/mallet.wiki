## Welcome to the MALLET wiki!
This is the wiki of the MALLET project developed by Josep Arús Pous and Samuel Miravet Verde for the subject of Advance Genome Bioinformatics of the Master in _Bioinformatics for Health Sciences_.

## What is MALLET?
MALLET is a fully functional tool able to predict sequence motifs in nucleotide/protein sequences based on Hidden Markov Models applied using the [Viterbi Algorithm] (http://en.wikipedia.org/wiki/Viterbi_algorithm).

## What do I need to run MALLET?
The program is really easy to use and with few steps you can run viterbi algorithms with your own data and models. To start using MALLET, ensure you have:
   * A python 2.7.X interpreter in your computer.
   * The mallet.py content of this repository all in the same directory.
   * A set of nucleotide/protein sequences in one of the two formats:
       * RAW: just the sequences, one per line.
       * FASTA: a sequence identifier (started with ">") and the sequence in lines with <80 characters per line.
   * A Hidden Markov Model in _tgf_ format consisted in:


 

## How does it works?
The initial function demanded was the detection of 5' Splice Sites in DNA sequences and the examples 
