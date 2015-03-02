## Welcome to the MALLET wiki!
This is the wiki of the MALLET project developed by Josep Arús Pous and Samuel Miravet Verde (equal contribution) for the subject of Advance Genome Bioinformatics of the Master in _Bioinformatics for Health Sciences_ ([Universitat Pompeu Fabra](http://www.upf.edu/bioinformatics/) - [Universitat de Barcelona](http://www.ub.edu/web/ub/ca/)).

## What is MALLET?
MALLET is a fully functional tool able to predict sequence motifs in nucleotide/protein sequences based on Hidden Markov Models (_HMM_) applied using the [Viterbi Algorithm] (http://en.wikipedia.org/wiki/Viterbi_algorithm).

The initial function demanded was the detection of 5' Splice Sites (5'SS) in DNA sequences, consequently, all the examples exposed here are focused in this function. However, the implementation is widely general so can be used in other context with no problems.

## What do I need to run MALLET?
The program is really easy to use and with few steps you can run viterbi algorithms with your own data and models. To start using MALLET, ensure you have:
   * A python 2.7.X interpreter in your computer.
   * The content of this repository all in the same directory.
   * A set of nucleotide/protein sequences in one of the two formats:
       * RAW: just the sequences, one per line.
           * In order to test the program you can find [here](http://regulatorygenomics.upf.edu/courses/Master_AGB/Exercise_HMM/encode_projected_exons.50bp+donor+30bp.txt) a set of context real 5' Splice Site donor sequences.
       * FASTA: a sequence identifier (started with ">") and the sequence in lines with <80 characters per line.
   * A Hidden Markov Model in _tgf_ format file containing three parts:
       * The **STATES** of your _HMM_. Each line should include a number, the name of the state and the symbol you want to have in the path generated. Remember to include always the BEGIN and END states.
       * The **TRANSITIONS** of the _HMM_. The lines of this field include a pair of numbers, being the first number from where we go; and the second one representing to the state we transite. Note that each state have to have a sum of transitions of 1.0.
       * A set of **EMISSIONS** for each state, including the emission probabilities of each symbol of the state. For instance, in DNA we would need four emissions probabilities for each state (A, C, G, and T). Note that the sum of emissions of a state have to be 1.0.
           * An example of [this](https://github.com/undeadpixel/mallet/blob/master/files/images/toy_model.svg) "toy model" _HMM_ in _tgf_ would be:

```
#STATES
1 Begin BEGIN
2 Exon E
3 5SS * 
4 Intron I
5 End END
#TRANSITIONS
1 2 1.0
2 2 0.9
2 3 0.1
3 4 1.0
4 4 0.9
4 5 0.1
#EMISSIONS
2 A 0.25
2 C 0.25
2 G 0.25
2 T 0.25
3 A 0.05
3 G 0.95
4 A 0.4
4 C 0.1
4 G 0.1
4 T 0.4
```

## Which are the results MALLET produce?
The output is presented in "_.mallet_"extension. This format includes:

  * The name of the sequence (if the input is a FASTA file) or the number o sequence in the RAW file.
  * The SCORE given by each sequence in the viterbi algorithm.
  * The alignment including the sequence and the path given by the _HMM_ (80 characters per line).

An example of output:
```
# S1928
# -54.0364

ATGATCTACAGACTACCTCAGGTTCTCCGGCTGCACCTTAAAAGATTCAGGTGAGCTTGCTGTGGGAGTCCCAGCTGGGT
EEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEE234*67890IIIIIIIIIIIIIIIIIIIIIIII

GAGAGC
IIIIII

# S1929
# -55.2356

AGAGACAGAGGCCCTGGAAGGGAGAATCTACGCTTGTGACCAGTGTAACAGTGAGTGCTGTGTGGAGGAGGGGGCGTAGT
EEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEE234*67890IIIIIIIIIIIIIIIIIIIIIIII

GGGGAA
IIIIII

# S1930
# -54.1407

AGGTCTTAAAGGTGGTGAATACCATATTTCATGGGCAGCTGCTCAGTCAGGTATGTGTGTGCCTACCATGACAATGAGAG
EEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEE234*67890IIIIIIIIIIIIIIIIIIIIIIII

GCTTGT
IIIIII

```

 
## How does MALLET work?
MALLET has several interesting functions that you can run following the examples provided here. All of the functions follows the scheme of usage:
> python mallet.py ACTION ARG1 ARG2 ...

For all the functions there exist the possibility to create and output file with the results if you end the command with a file name with the "_.mallet_" extension. If the name ends with "_.gz_" the output will be gzipped. If no name is set, the results will be shown in the terminal. 

**SAMPLING**

The _SAMPLE_ function allows you to generate a possible sequence and its path following the probabilities included in a _HMM_ given. 

To run this function you should type the command action "sample" with the LENGTH of the sequence you want to sample and the _HMM_ to use as arguments.
> mallet.py sample LENGTH HMM_to_use [OUTPUT_MALLET_FILENAME]

Example using the data provided in this repository:
```
python mallet.py sample 10 files/hmms/toy_model.tgf
```
This command will print in the terminal a possible sequence of at most 10 characters given by the "toy model" _HMM_.


**VITERBI**

The _VITERBI_ function runs the viterbi maximization algorithm to the given sequences and returns the scores and alignments.

To run this function you need to define the _HMM_ and the set of sequences to use:
> mallet.py viterbi HMM_TGF_FILE SEQUENCES_FILE [OUTPUT_MALLET_FILE]

An example with the data provided in this repository could be:
```
python mallet.py viterbi files/hmms/toy_model.tgf files/sequences/context_real_donors.raw
```

**SEQUENCE STATS**

The _SEQUENCE STATS_ functions includes several actions to return a TSV with some positional metrics for the given sequences as the [Mutual Information Distance](http://en.wikipedia.org/wiki/Mutual_information) or the [Jensen-Shannon Divergence](http://en.wikipedia.org/wiki/Jensen%E2%80%93Shannon_divergence).

To run this function you need a set of sequences and an ALPHABET (A string with all the emissions symbols (Example: "ACGT"). You can define or not a _tsv_ file output name where the results will be stored:
> mallet.py sequence_stats SEQUENCES_FILE ALPHABET [OUTPUT_TSV_FILE]

Example of usage:
```
python mallet.py sequence_stats files/sequences/real_human_donors.raw "ACGT" 
```

This function is really useful in case you want to know the positions of a sequence including more information and generate states for a more accurate _HMM_.

**FREQUENCIES**

The _FREQUENCIES_ function generates a frequency matrix in _tsv_ including the probability of each emission symbol in each position for the given sequences.

To run this function you need a set of sequences and an ALPHABET (A string with all the emissions symbols (Example: "ACGT"). You can define or not a _tsv_ file output name where the results will be stored and if the function have to use or not pseudocounts:
> mallet.py frequencies SEQUENCES_FILE ALPHABET [OUTPUT_TSV_FILE] [--pseudocounts]

Example of usage:
```
python mallet.py frequencies files/sequences/real_human_donors.raw "ACGT" --pseudocounts
```

## How to test and compare my results?

If you download this repository you will have access to two interesting python scripts that will allow you to test and compare the the results obtained running MALLET. The scripts are located in the "scripts" directory.

**TESTING**

The _sp_and_sn.py_ scripts provides the possibility of computing the [sensitivity and specificity](http://en.wikipedia.org/wiki/Sensitivity_and_specificity) of the results givne by several models for a determined set of sequences. 

To run it, edit the script variables "sequences" (assign the file containing the sequences to test) and "hmms" (a list of your _HMMs_ to test) and just type:
```
python scripts/sp_and_sn.py
```

This will show in the terminal the values of sensitivity, specificity and accuracy of the models given a labeled/known sequences.

**COMPARING**

The script roc_curve.py includes an implementation to generate the data needed to plot the [ROC Curve](http://en.wikipedia.org/wiki/Receiver_operating_characteristic) and the [Precision Curve](http://en.wikipedia.org/wiki/Precision_and_recall), very useful graphs to compare the precision and accuracy of different models. 


> python scripts/roc_curves.py HMM_TG_FILE SEQUENCES_FILE

```
python scripts/roc_curves.py files/hmms/toy_model.tgf files/sequences/context_real_donors.raw
```

To run it you should define the _HMMs_ and the set of testing sequences and the script will return a _tsv_ file ready to use in R, excel, matlab, and so on in order to plot the graphs. 

## Workflow to generate a new model and run it

Let's imagine you want to detect a motif in your sequence using _HMM_, what should you do?

First of all, MALLET provides a complete set of functions to develop a process of motif detection from scratch, so you have already find all the things you need!

Here you have a brief workflow that would give you the opportunity to apply your own _HMM_ to your set of sequences, test the results or compare between possible solutions.

1. We have a set of sequences (or just a sequence) in RAW or FASTA format and we want to find a determined motif (transcription termination hairpins for example) using a _HMM_.

2. We need to create the _HMM_ before running MALLET and we have two possible ways in order to get the probabilities:

   2.1. If you have a very big set of sequences, a good idea would be to run an [N-fold Cross Validation](http://en.wikipedia.org/wiki/Cross-validation_%28statistics%29) in which you iteratively divide your data in a training set, that you use to obtain the model, and a testing test which will be use to test it.

   2.2. If you have only one sequence or a little sample size, try to find a training set on internet or find an experiment using real data of the motif you need.

3. In order to obatin the emission probabilities of the positions you can use the FREQUENCIES function explained in the part of "How does MALLET work?".

4. To define the states you have to consider that, usually, the more states the more accurate but this could imply higher computational cost or overfitting. A good idea to determine how many states you should include is using the SEQUENCE STATS function in order to know which are the states containing more relevant information.

5. To define the transitions a study of the probability of finding the motif would be necessary. This implies a bibliographic search or test all the combinations over your training set and choose the one that maximizes the detection.

6. Once you have the states, their emissions and transitions, write in a file all the information in _tgf_ as we explain in "What do I need to run MALLET?".

7. Run the viterbi algorithm with your new _HMM_ and the testing set of sequences.

8. You can test your results using the _sp_and_sn.py_ script and compare between several _HMM_ thanks to the ROC and Precision recall curves implemented in the _roc_curves.py_ script.  

## Which _HMMs_ are included in this repository?

In the path "files/hmms" you can find several _HMMs_ for the detection of 5'SS and here you can find their main features. In the folder "files/images" you can find the schemes of these _HMMs_ with the same name expose here.

* _toy_model.tgf_ : a trivial toy model to detect 5' SS with a sensitivity of 7.7202 %.

* _u1_complete.tgf_ : a model icluding 9 states corresponding to the motif that binds the [U1 snRNP](http://en.wikipedia.org/wiki/U1_spliceosomal_RNA). This improve the sensitivity to 94.1451 %.

* _u1_2_8.tgf_ : the same philosophy than _u1_complete_ but removing the states 1 and 9 in order to avoid possible overfitting. This model has a sensitivity of 91.6580 %.

* _u1_3_7.tgf_ : if you want to be sure you are not overfitting, use this model which erases the positions 2 and 8 respect the previous model given a sensitivity of 78.6010 %.

* _small_prob_tia1.tgf_ : a first approach of _HMM_ including [TIA1 binding site](http://www.ncbi.nlm.nih.gov/pubmed/10938105) modifying the _u1_2_8.tgf_ model. It gives a sensitivity of 91.1399 %.

* _small_prob_4TIA1.tgf_ : an improvement of the previous model forcing the TIA1 binding site has to be at least four positions. This increase the sensitivity to 91.2453 %.

* _postint_u1_comp_4tia1.tgf_ : the model with more biological sense. It restricts the sequence to have only one TIA1 binding region with at least 4 positions. This model gives a sensitivity of 94.0933 %.

* _u1_comp_4tia1.tgf_ : a strict TIA1 binding model where the TIA1 region have to be immediately after the splice site region (it also have the features of the previous ones). This gives a sensitivity of 94.2487 %.
