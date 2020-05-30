The GoCargo Carriers has stepped up in digitizing their logistics. They have planned to locate each cargo inside a container which makes it easier for them to identify the probability of a cargo getting damaged. Cargos in the container are filled level by level, first length-wise, then breadth-wise and the coordinates start from (0,0,0).<BR>

Given the length of the container, the length of the cargo and the cargo’s number in the container, determine the coordinates of the cargo and print if there is a possibility that it would get damaged.<BR>

**Note:** <BR>
1. The cargo and the container are cubical in shape.<BR>
2. A cube has 6 faces.<BR>
3. A Cargo will get damaged if it touches any of the 6 faces in the Container.<BR>

**Input Format :**<BR>
Input consists of 3 integers which corresponds to length of the container, length of the cargo and the cargo’s number, respectively.

**Output Format :**<BR>
The first line of the output consists of three integers separated by commas and enclosed in brackets, which corresponds to the x, y and z co-ordinates of the cargo in the container. The second line of the output consists of a string "Yes", if there is a possibility that it would get damaged, else "No".<BR>

Refer to sample input and output for formatting specifications.<BR>

**Sample Input 1:**<BR>
15<BR>
3<BR>
108<BR>
**Sample Output 1:**<BR>
(2,1,4)<BR>
Yes<BR>

**Sample Input 2:**<BR>
15<BR>
3<BR>
32<BR>
**Sample Output 2:**<BR>
(1,1,1)<BR>
No<BR>

Reference: https://www.chegg.com/homework-help/questions-and-answers/need-python-code-problem-gocargo-carriers-stepped-digitizing-logistics-planned-locate-carg-q29960570