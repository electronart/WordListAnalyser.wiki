<table width="100%" border="1" cellpadding="2" cellspacing="2" style="background-color: #ffffff;">
<tr valign="top">
<td style="border-width : 0px;">Test File Name<br />
</td>
<td style="border-width : 0px;">Related To<br />
</td>
<td style="border-width : 0px;">Usage<br />
</td>
</tr>
<tr valign="top">
<td style="border-width : 0px;">alpha2.txt 
alpha2_trunc1.txt<br />
</td>
<td style="border-width : 0px;">Compression&nbsp;Factor.  
<br />
<p>Mean Conflation Class Size</p>
</td>
<td style="border-width : 0px;">Use alpha2.txt for File A and alpha2_trunc1.txt for file B for the strongest possible results; alpha2.txt contains 52 words, two of each starting with a different letter of the alphabet, thus compression factor using alpha2_trunc1.txt will be (52-26)/52 = 1/2 = 50% and the Mean Conflation Class Size will be 52/26 = 2.
 
Use alpha2.txt for File A and File B for the weakest possible results. The results will be 
Mean Conflation Class Size = 1, Compression Factor, number of words and stems that differ, mean characters removed, and mean and median modified Hamming distance between word and stem will all be 0.<br />
</td>
</tr>
<tr valign="top">
<td style="border-width : 0px;">SS1.txt
SS1_trunc8.txt<br />
</td>
<td style="border-width : 0px;">Mean Characters Removed<br />
</td>
<td style="border-width : 0px;">Use SS1.txt for File A and SS1_trunc8.txt for File B,  the result should be 1.5; see Mean Characters Removed<br />
</td>
</tr>
<tr valign="top">
<td style="border-width : 0px;">SS2.txt
SS2_stem3.txt<br />
</td>
<td style="border-width : 0px;">Mean Modified Hamming distance (Mean MHD)<br />
</td>
<td style="border-width : 0px;">The Mean Modified Hamming distance (Mean MHD) between the original words and the stem is (1+2+4)/3 = 2.33 characters, giving an inverse MHD of 0.429 and the median is 2. See Median and Mean Modified Hamming Distance<br />
</td>
</tr>
<tr valign="top">
<td style="border-width : 0px;">SSM1A.txt 
SSM2.txt<br />
</td>
<td style="border-width : 0px;">Inverse mean MHD<br />
</td>
<td style="border-width : 0px;">Use SSM1A.txt for File A and SSM2.txt for File B,  the result should be 0.75; see Stemmer Similarity Metric<br />
</td>
</tr>
<tr valign="top">
<td style="border-width : 0px;">English2Grouped.txt English2Grouped_trunc5.txt<br />
</td>
<td style="border-width : 0px;">Over Stemming Index
Under Stemming Index
Stemmer Weight<br />
</td>
<td style="border-width : 0px;">Use English2Grouped.txt as File A and English2Grouped_Trunc5.txt as File B.
Set the Levenshtein Range at 0 to 32 and click on the Calculate button.
The results shown in the Error Count group box should be UI = 0.545 and OI = 0.
See Error Counting.<br />
</td>
</tr>
<tr valign="top">
<td style="border-width : 0px;">react.txt
react_trunc5.txt<br />
</td>
<td style="border-width : 0px;">Mean Conflation Class
Compression Factor
Mean Characters Removed 
Mean MHD<br />
</td>
<td style="border-width : 0px;">Mean Conflation Class size = 9/1 = 9
Compression Factor = (9 - 1)/9 = 0.889 rounded to 3 decimal places.
Mean Characters Removed  (0 + 1 + 3 + 2 + 3 + 4 + 3 + 5 + 7) /9 = 3.111
MHD = HD(1,P) + (Q-P) where HD(1,P) is the Hamming Distance for the first P characters of both strings.
Mean MHD = the average MHD value for every word in the original sample = 3.111<br />
</td>
</tr>
<tr valign="top">
<td style="border-width : 0px;">SSM3.txt
SSM4.txt<br />
</td>
<td style="border-width : 0px;">Inverse mean MHD

Improved SSM<br />
</td>
<td style="border-width : 0px;">Use SSM3.txt for File A and SSM4.txt for File B,  the Inverse mean MHD should be 1.0. 
  [[See Stemmer Similarity Metric (SSM)|Stemmer Similarity Metric (SSM)]]

</td>
</tr>
</table>
