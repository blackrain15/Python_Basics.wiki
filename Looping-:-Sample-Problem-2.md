The Gocargo carriers has planned to automate the filling of cargos in the container. They have installed a weight detection sensor in the conveyor belt where cargos will be taken to the container. The sensor needs to be programmed in a way that it stops the conveyor sending the cargos, when the maximum capacity of the container is reached or exceeded.<BR>

Please write a code to enable the sensor to automate this task of finding the number of cargos that can be accommodated in the container.<BR>
 
**Input Format :**<BR>
            Input consists of integers, where the first line corresponds to the maximum weight of the container in tonnes.
            The next lines corresponds to the weight of the cargos in tonnes.<BR>

**Note:** Get the inputs till the maximum weight is reached.<BR>

**Output Format :**<BR>
Output consists of an integer which corresponds to the number of cargos that can be accommodated in the container.
Refer to sample input and output for formatting specifications.<BR>
 
**Sample Input:**<BR>
* 100<BR>
* 25<BR>
* 35<BR>
* 30<BR>
* 40<BR>

**Sample Output:**<BR>
3<BR>

**Explanation for sample:** <BR>
Total weight of the container = 100.<BR>
Weight of 1st cargo = 25. Remaining weight = 75.<BR>
Weight of 2nd cargo = 35. Remaining weight = 40.<BR>
Weight of 3rd cargo = 30. Remaining weight = 10.<BR>
Weight of 4th cargo = 40. 4th cargo cannot be accommodated in the container.<BR>
Therefore, total cargos accommodated = 3.<BR>

Reference: https://www.chegg.com/homework-help/questions-and-answers/gocargo-carriers-planned-automate-filling-cargos-container-installed-weight-detection-sens-q26103015