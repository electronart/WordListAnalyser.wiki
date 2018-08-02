Results Using Moby Common Dictionary combined with UNIX Spelling Dictionary Word List (Frakes & Fox)

Frakes & Fox in their paper "Strength and Similarity of Affix Removal Stemming Algorithms" (Ref W1) compared a number of stemmers using various metrics and recommended the Mean Modified Hamming Distance (Mean MHD) for comparing the relative strengths of stemmers.
 
Their measurements were made with a word list consisting of the Moby Common Dictionary word list of 74,550 words combined with a 20,046 word UNIX spelling dictionary. They then removed all entries not consisting entirely of lower case letters (eliminating proper names, abbreviations, hyphenated terms, etc.) The resulting word list was 49,656 English words with an average length of 8.07 letters, and a standard deviation of 2.53 letters.
 
Their results are show in the following table 
(From Table 2: Modified Hamming Distance Descriptive Statistics in ref W1)
 <table>
  <tr>
    <th>Stemmer</th>
    <th>Mean MHD</th>
    <th>Mean Chars Removed</th>
    <th>Compression Factor</th>
    <th>Mean Conflation Class Size</th>
    <th>Word & Stem Different</th>
  </tr>
  <tr>
    <td>Lovins</td>
    <td>1.72</td>
    <td>1.67</td>
    <td>0.29</td>
    <td>1.42</td>
    <td>34437 (69.4%)</td>
  </tr>
  <tr>
    <td>Paice</td>
    <td>1.98</td>
    <td>1.94</td>
    <td>0.33</td>
    <td>1.49</td>
    <td>34533 (69.5%)</td>
  </tr>
  <tr>
    <td>Porter</td>
    <td>1.16</td>
    <td>1.08</td>
    <td>0.17</td>
    <td>1.20</td>
    <td>27897 (56.2%)</td>
  </tr>
  <tr>
    <td>S Removal</td>
    <td>0.03</td>
    <td>0.03</td>
    <td>0.01</td>
    <td>1.01</td>
    <td>1636 (3.3%)</td>
  </tr>
  <tr>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
</table>

A similar word list was prepared using the Moby COMMON.TXT file [[from Ref W11|References]] and combining it with the original UNIX spelling dictionary [[from Ref W2a|References]], this spelling dictionary has 24,001 words compared with Frakes 20,046 words. The Word List Cleaner in Stemming Tester 1.4 was then used to remove all words containing capital letters, non-letter characters, trailing 's, and duplicates, the resulting word list was 49,373 words (283 less than reported in the Frakes paper [[Ref W1|References]] with an average word length of 8.064.
 
The Word List was then used as input to Stemming Tester 1.4 and stemmed files were obtained using the Porter option and the dtSearch default English stemmer. The 'Word & Stem Different' figure is obtained by setting the Levenshtein distance setting at 1 to 32.  Note that List Analyser displays Inverse mean MHD, so divide that into 1 to obtain the Mean MHD figure used by Frakes and Fox.

It can be seen in the table below that the results for the Porter stemmer are very close to those reported by Frakes and Fox. All these metrics show the dtSearch default English stemmer is a lighter stemmer than the Porter stemmer. However, these crude metrics give no indication of how accurate a stemmer is, the fact that a stemmer removes more characters does not mean that the resulting stem will only match words with the same concept - more likely is that the stemmer will produce more over-stemming errors. 
  <table>
  <tr>
    <th>Stemmer</th>
    <th>Mean MHD</th>
    <th>Mean Chars Removed</th>
    <th>Compression Factor</th>
    <th>Mean Conflation Class Size</th>
    <th>Word & Stem Different</th>
  </tr>
   <tr>
    <td>Porter</td>
    <td>1.1521</td>
    <td>1.071</td>
    <td>0.165</td>
    <td>1.198</td>
    <td>27577(55.854%)</td>
  </tr>
  <tr>
    <td>dtSearch</td>
    <td>0.8045</td>
    <td>0.783</td>
    <td>0.12</td>
    <td>1.136</td>
    <td>21637(43.824%)</td>
  </tr>
  <tr>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
</table>
 
The [[Error Counting method|Error Counting]] of Paice [[Ref W8|References]] gives a more useful measurement of how well a stemmer is optimised for producing higher recall without significant loss of precision.