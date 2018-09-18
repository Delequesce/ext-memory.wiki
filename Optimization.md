## Interior Point Method

[Helpful Video](https://www.youtube.com/watch?v=zm4mfr-QT1E)

#### Slack Variables
An optimization problem must first be converted to standard form via the use of **slack variables**. This can be added to the inequality equations to form standard equality equations. $s \geq 0$ as well. 

Example:     <span style = "font-size: 20px">$x_1 x_2 \geq 25 \rightarrow x_1 x_2 -25 -s = 0$ </span>

#### Barrier Function
A barrier function can be added to the objective function to form $f(x)-\mu \sum_{i=1}^n x_i$ instead of using the condition $x \geq 0$. This has the affect of forming a "boundary" near $x=0$ that jacks up the cost function as x approaches 0. A higher value of $\mu$ will scale the cost increase, but will decrease as the optimal solution is approached. 


