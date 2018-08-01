
"Index compression factor — The index compression factor is defined as (n-s)/n where n is the number of words in the corpus and s is the number of stems. In other words, the index compression factor is the fractional reduction in index size achieved through stemming*. For example, a corpus with 50,000 words (n) and 40,000 stems (s), would have an index compression factor of 20%. Stronger stemmers will tend to have larger index compression factors." Frakes & Fox [Ref: W1].
 
 
IC = Index Compression Factor
N = Number of unique words before Stemming
S = Number of unique stems after Stemming
 
ICF = (N - S)/N  

>*This does not apply to all text retrieval systems, for example dtSearch does not stem words prior to indexing, therefor there is no reduction in index size due to compression of the index due to stemming. This enables the dtSearch Desktop product to display the words in the index to assist rapid searching; furthermore it enables indexes to be language independant, it is possible to change the language of the stemming rules when searching an index to optimize searching an index that contains text in multiple languages. 

