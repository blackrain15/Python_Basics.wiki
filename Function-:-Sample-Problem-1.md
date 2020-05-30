The Gocargo are automating their testing works of the logistics wing too. They have planned to test if the container loading works correctly or not. Given the process involved in loading, in the form of expression, evaluate if the container loader has worked correct or not.

**Conventions:** <BR>
'{' for cargos, '[' for containers and '(' for boxes.

**Rules:**<BR>
* cargo cannot be inside another cargo or container or box.
* container cannot be inside another container or box.
* box can be inside another box.
<BR>
Please check whether the container loader has worked correctly.

**Sample Input 1 :**<BR>
{[2+3+4+(2+1)+4+(2+4)]+[3+4]}+{[2+4+5]}<BR>

**Sample Output 1:**<BR>
Valid

**Sample Input 2 :**<BR>
{[2+3+4+(2+1)+4+(2+4)]+3+4]}+{[2+4+5]}}<BR>
**Sample Output 2:**<BR>
Invalid

**Explanation for sample 1:**<BR>
There are two cargos.
In the first cargo, there are two containers.<BR>
          The first container contains two boxes, plus some other items.<BR>
          The second container contains no boxes, but two items.<BR>
In the second cargo, there is one container with 3 items.<BR>
It follows the rules. Therefore, the container loader has worked correctly.<BR>

**Explanation for sample 2:**<BR>
The unbalanced brackets shows that the container loader has not worked correctly.  

Reference: https://www.chegg.com/homework-help/questions-and-answers/python-code-gocargo-automating-testing-works-logistics-wing--planned-test-container-loadin-q26111654