The Gocargo carriers have got 4 dry storage containers each of different capacities.

Reagan, the prime customer of Gocargo, needs its timely service. Since Gocargo is a busy shipping industry, it issues token numbers to all the incoming cargos. Please help the logistics team to find in which container Reagan's cargo can be packed in, using the capacities of the containers and the token number. Given the capacity of each container, and the customer’s cargo's number, write a program to find the container number in which the cargo is going to be placed.

Print "Not Possible", if the commodity cannot be packed in any of the containers.

Note: The Cargo numbers and token numbers both starts from 0.

**Input Format :**
            Input consists of 5 integers, where the first four integers corresponds to the capacity of the 4 dry storage containers respectively, i.e., number of cargos that can be placed in each of the containers and the 5th integer is Reagan's cargo number that is to be shipped.

**Output Format :**
            Output can either be an integer, the container number, or a string, “Not Possible” when the cargo cannot be shipped. Please refer to sample output for formatting details.

**Sample Input 1:** <BR>
40<BR>
50<BR>
50<BR>
20<BR>
120<BR>
**Sample Output 1:**<BR>
3<BR>

**Sample Input 2:**<BR>
40<BR>
50<BR>
50<BR>
20<BR>
180<BR>
**Sample Output 2:**<BR>
Not Possible<BR>

**Explanation for sample 1:**<BR>
According to the sample input 1, each container has different cargo capacities. 40 is the cargo capacity of container 1, 50 is the cargo capacity of container 2, 50 is the cargo capacity of container 3, 20 is the cargo capacity of container 4.
If customer's cargo number is 120, then already 120 cargos are filled in the containers since the cargo number starts from 0. 0-39 cargos are in container 1; 40-89 cargos in the second container; 90-119 cargos in the third container. Still third container is not full. Therefore the 120th cargo will be filled in 3rd container.

**Explanation for sample 2:**<BR>
According to the sample input 2, each container has different cargo capacities. 40 is the cargo capacity of container 1, 50 is the cargo capacity of container 2, 50 is the cargo capacity of container 3, 20 is the cargo capacity of container 4.
If customer's cargo's number is 180, 0-39 cargos are in container 1; 40-89 cargos in the second container; 90-139 cargos in the third container; 140-159 cargos in the fourth container. All the containers are full. Therefore it is Not Possible to fill the 180th container in the container.

Reference: https://www.chegg.com/homework-help/questions-and-answers/looking-python-code-program-using-decision-making-gocargo-carriers-got-4-dry-storage-conta-q30033486