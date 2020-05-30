Every cargo in Gocargo carriers takes a route through ports toreach the destination. This route is given by a sequence of portsp0, p1, …, pn where p0 is the source port (where thecargo is dispatched from) and pn is the destinationport.

Freighters are scheduled to run between every two consecutive portspi-1 and pi. Such a schedule is specified bythree integers xi, li, and fi. Thefirst freight on this line starts operating at time xi.The time it takes this freighter to travel from pi-1 topi is exactly li units. A freighter departsfrom port pi-1 every fi minutes following theprevious freighter. That is, a freighter departs at timexi, xi+fi,xi+2fi, and so on.

The time it takes to transfer the cargos between freighter at agiven port is zero. Thus, if a freighter arrives at a port, saypi, the moment that the freighter from pi topi+1 is scheduled to depart. The cargos are skillfullyshifted to the next freighter. However, if a freighter arrives atpi when no freighter to pi+1 is scheduled to depart,then the cargos remain in the same freighter until the scheduleddeparture time.

Help Gocargo to find out how long it will take for the cargos totravel from port p0 to port pn. The cargos are ready atport p0 at time 0.

**Input format:**
The first line of the input contains a single integer n indicatingthe number of ports, the cargos must traverse (so there are n+1ports p0, p1, …, pn).


The next n lines describe the freighter schedules between ports,one per line. The i’th such line gives the values xi, li, and fifor the freighter that travels between ports pi-1 andpi.


The xi values will be between 0 and 1000 and the li and fi valueswill be between 1 and 1000. Assume that the maximum value of n is100.

**Output format:**
Output consists of a single integer denoting the minimum time t inwhich the cargos can reach port pn using the given route. Remember,The cargos starts at p at time 0.

**Sample Input 1:**

2

0 6 5

0 4 7

**Sample Output 1:**

11

**Sample Input 2:**

2

0 1 2

6 2 10

**Sample Output 2:**

8

Explanation for Sample 1:
Cargo must travel 2 ports. Starts at 0th minute from port 0, and reaches port 1 at 6th minute, since the first freighter has departed from port 1, the cargo has to wait for the 2nd freighter.The 2nd freighter departs at 7th minute and reaches the 2nd port(final port) at 11th minute.

Reference: https://www.coursehelp.org/solved-need-python-program-problem-lists-every-cargo-gocargo-carriers-takes-route-ports-reach-des-q30001610-6/