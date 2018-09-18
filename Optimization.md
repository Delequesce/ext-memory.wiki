## Interior Point Method

[Helpful Video](https://www.youtube.com/watch?v=zm4mfr-QT1E)  
[Primal Dual Lecture](https://www.youtube.com/watch?v=rSN5UvP0weE)

#### Slack Variables
An optimization problem must first be converted to standard form via the use of **slack variables**. This can be added to the inequality equations to form standard equality equations. $s \geq 0$ as well. 

Example:     <span style = "font-size: 20px">$x_1 x_2 \geq 25 \rightarrow x_1 x_2 -25 -s = 0$ </span>

#### Barrier Function
A barrier function can be added to the objective function to form $f(x)-\mu \sum_{i=1}^n x_i$ instead of using the condition $x \geq 0$. This has the affect of forming a "boundary" near $x=0$ that jacks up the cost function as x approaches 0. A higher value of $\mu$ will scale the cost increase, but will decrease as the optimal solution is approached. 


#### KKT Conditions
KKT conditions are written out for any kind of primal-dual method as follows:

1. Primal Feasbility: $Ax = b$
2. Dual Feasibilty: $A^Ty + s = c$
3. Complementary Slackness: $x_is_i = 0$
4. Non-negativity: $x_i, s_i \geq 0$

The two main methods for solving these kinds of problems violate/solve for one of the conditions. The **simplex** method holds true the first 3 and solves the 4th, whereas the interior point method holds 1, 2, 4 and solves 3.  
 
The simplex method has $2^n$ worst case operations, whereas the interior point method can be solved in polynomial time. 

For the interior point method, $x_is_i = \tau$ and $\tau$ is slowly decreased at each iteration to move the current $x^*$ estimator towards the edges of the feasible set. In reality, an N2 norm neighborhood describes how close to the central path the different x and s values must be (i.e., how close their product is to $\tau$). 

#### ALgorithms
1. Short Path Following
   * Generates a point in the N2 neighborhood and then uses a short newton step to try to hit a point on the central path (with a decreased $\mu (s, x) = \frac{s^Tx}{n}$)
2. Long Step Algorithm
   * Same as short step, but allows for $N_{-\infty}$ points and uses an optimal line search to pick a point. It is theoretically slower, but in practice works better than the short step.  