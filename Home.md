"Finals Symposium" on May 2. Lets aim to have this done at most 5 days prior. 


4/8/2016: 
So I will push a chapter in a book that we will source in our report. It goes over the mathematics of using a gaussian wave packet in the Stern-Gerlach experiment. What is confusing to me is how to implement the quantum definition of what is actually occurring. What seems to be happening is that the wave packet goes in, and splits into two wave packets (one spin up and one spin down). We don't know which is the real one until we actually take a measurement. I think we may be able to get around this by using a random number generator for each wave packet. If even it can be spin up or spin down? In classical physics, the spin is predetermined, but we know that this is not true. It is both 'spin up' and 'spin down' in the form of a superposition and by taking a measurement we force it to pick one. Any ideas of how we can implement this? 
-Andrew Durkiewicz

See this paper: http://www.scielo.br/scielo.php?script=sci_arttext&pid=S0103-97332001000300023
See this paper 2: http://www.physics.buffalo.edu/phy410-505-2010/topic3/app2/topic-3-2.pdf
Quantum Hamiltonian:

![](http://mathurl.com/zwzt59e.png)

Time dependent Schrodinger Eqn:

![](http://mathurl.com/jmcz2kw.png)

inserting into the time dependent Schrodinger equation:

![](http://mathurl.com/j8e5o2l.png)

but note that: 
![](http://mathurl.com/hl6dewm.png)

so by multiplying hbar on both sides we end up with this:

![](http://mathurl.com/zkebu5r.png)
So here is where we are right now. 
The hamiltonian matrix is defined for the regions: 

![](http://mathurl.com/jovcach.png)

from which the corresponding energy eigenstates are as follows:

![](http://mathurl.com/zdbl83j.png)

which, gives us the state:

![](http://mathurl.com/z68djk9.png)

this represents the gaussian wave packet in the magnetic field during times t = 0 to t= T if we want to know how the wave packet is prior to that, we just plug in t = 0 as the wave packet is a free particle before it enters the magnetic field. Same thing for as it leaves. We can simply plug in T to understand its state after the wave packet leaves the magnetic field (and for all time after that).