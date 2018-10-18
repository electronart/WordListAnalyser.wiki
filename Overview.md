Overview

List Analyser is designed for use with Stemming Tester 1.4 for the purpose of tuning stemming rules. It can be used with plain text word lists where the words are ungrouped or where the words are arranged in concept groups separated by barriers according to the method described by Chris Paice of Lancaster University - [[Ref W8|References]]. it will display Under Stemming Error count, Over Stemming Error count, Stemmer Weight, and Error Rate Relative to Truncation ([[ERRT|ERRT]]).

Stemming characteristics should ideally be optimised for each application and for each document collection to be searched. A common mistake is to see stemming as the solution for finding all variants of a word, even though the stem is quite different (e.g. think, thought; sing, sung), the correct solution using dtSearch in these cases is to add the variant terms to the thesaur.xml file which is edited either by the built-in User Thesaurus editor in dtSearch Desktop or by using the add-on product User Thesaurus Plus. 

List Analyser is designed to compare two words lists of the same length. It was specifically designed to analyse outputs from Stemming Tester, but may also find applications for comparing input and output word lists of other stemmers or word processing algorithms such as translation, encryption, etc. 

List Analyser displays descriptive statistics of stemmer strength and similarity, together with stemming error counts as listed below:

[[Word Counts and Word Lengths|Word Counts and Word Lengths]]  

[[Unique Words|Word Counts and Word Lengths]]  

[[Mean Word Length|Word Counts and Word Lengths]]  

[[Stemmer Strength|Stemmer-Strength---Overview]]

[[ERRT - Error Rate Relative to Truncation|ERRT]]

List Analyser displays the following six metrics as described by Frakes & Fox [[Ref W1|References]] 
 
1 - [[Mean Conflation Class Size| Mean Conflation Class Size]]  

2 - [[Compression Factor|Compression Factor]]

3 - [[Number of Words and Stems that Differ|Number of Words and Stems that Differ]]

4 - [[Mean Characters Removed|Mean Characters Removed]]

5 & 6 The Median and mean modified Hamming distance between words and their stems - 
<https://github.com/electronart/WordListAnalyser/wiki/Median-&-Mean-Modified-Hamming-distance>
## Stemmer Similarity 

[[Inverse mean MHD|Stemmer Similarity Metric (SSM)]]  

[[SSM*|Stemmer Similarity Metric (SSM)]]  

## Stemming Error Counts
[[Under-Stemming Index|Error Counting]]  

[[Over-Stemming Index|Error Counting]]  

[[Stemmer Weight|Error Counting]]   
 

## List View Columns
MHD - <https://github.com/electronart/WordListAnalyser/wiki/Median-&-Mean-Modified-Hamming-distance> 

[[Levenshtein Distance|Levenshtein Distance]]  

[[Relative MHD|Stemmer Similarity Metric (SSM)]]