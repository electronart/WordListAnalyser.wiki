Version 1.1 of the List Analyser was updated to include ERRT measurements. For verification we attempted to reproduce the results for the Porter stemmer as documented in a paper produced at Lancaster University by Rob Hooper (2004). A copy of the paper is in the Literature folder of this project.

The Table below shows the results for Word List A reported in Hooper's paper

#### Table 1
<table>
  <tr>   
    <th></th>
    <th>Weak Ignored</th>
    <th>Weak = Strong</th>
   </tr>
  <tr>
    <td>Lovins</td>
    <td>95.64</td>
    <td>90.23</td>
  </tr>
  <tr>
    <td>Porter</td>
    <td>83.59</td>
    <td>67.33</td>
   </tr>
  <tr>
    <td>Paice</td>
    <td>71.27</td>
    <td>54.26</td>
   </tr>

</table>

The Table below shows the results for Word List B reported in Hooper's paper

#### Table 2
<table>
  <tr>   
    <th></th>
    <th>Weak Ignored</th>
    <th>Weak = Strong</th>
   </tr>
  <tr>
    <td>Lovins</td>
    <td>91.79</td>
    <td>91.47</td>
  </tr>
  <tr>
    <td>Porter</td>
    <td>61.66</td>
    <td>55.08</td>
   </tr>
  <tr>
    <td>Paice</td>
    <td>87.97</td>
    <td>83.13</td>
   </tr>

</table>

Table 3 shows the results using Word List B (commonwords.txt)for File A and commonwords_Porter.txt for File B using List Analyser 1.1.6916, with the File> Preferences set to Hooper.
(See _) The results for the Porter stemmer are identical to those obtained by Hooper and because the ERRT is the final calculated value, we believe that the other values must be correct and that this verifies the List Analyser 1.1 which is in C# matches the results from the Lancaster University Java program.

#### Table 3
<table>
  <tr>   
    <th></th>
    <th>Weak Ignored</th>
    <th>Weak = Strong</th>
   </tr>
  <tr>
    <td>Porter</td>
    <td>61.66</td>
    <td>59.81</td>
   </tr>
</table>

Table 4 shows the results using Word List B and List Analyser 1.1 for the Porter stemmer with the File> Preferences set to Normal. We believe that these absolute values, although different from the Hooper results are the correct results that should be obtained.

#### Table 4
<table>
  <tr>   
    <th></th>
    <th>Weak Ignored</th>
    <th>Weak = Strong</th>
   </tr>
    <td>Porter</td>
    <td>61.61</td>
    <td>54.99</td>
   </tr>
  <tr>
</table>


