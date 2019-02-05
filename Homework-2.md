1. Capacitive Sensor
   -For a cylindrical capacitor:  
\begin{align*}
   &C = \frac{2\pi \epsilon_0 L}{\ln(\frac{R_B}{R_A})}
   &R_A = r \quad R_B = r+g \\\\
   &\Delta x = 1/2at^2
   &\frac{\Delta C}{\Delta X} = \frac{-\pi \epsilon_0}{\ln(\frac{R_B}{R_A})}  \\\\
  &\Delta C = \frac{-\pi \epsilon_0 at^2}{\ln(\frac{R_B}{R_A})}  \\\\
\end{align*}
As the mass accelerates, the effective overlap length will decrease, reducing the capacitance. 
2. Various transduction schemes
   * The spring could be replaced or lined with a conductive fabric or stretch sensor. As the spring accelerates in the x direction, it creates a second differential change in the resistance of the sensor that would translate into a change in voltage across either that sensor or a secondary resistor in series. This would be fairly simple and only require a voltage source and another resistor. Since $\frac{\Delta R}{R} \propto \frac{\Delta L}{L}$, $\Delta R \propto \frac{R}{L}at^2$. This could be further integrated into a wheatstone bridge circuit with a differential amplifier to generate a very strong signal for small accelerations of the mass.
   * A magnet could be attached to the mass (or it could be magnetized itself) with a coil of wire running around the central x-axis. When the mass moved through this coil, it would generate a current in the wire coil according to Faraday's law that could then be converted to voltage via a resistor placed in series with the coil. 
   * 

#### Supplement
1. In my previous working of this problem, I neglected to take into account that the mass was attached to a spring, which would mean that the force and acceleration of the mass would be related to the stiffness constant $k$. As such, $F=kx$ and $F=ma$, thus, $x = \frac{ma}{k}$. Additionally, I had used the equation for a cylindrical capacitor with an outer and inner ring forming the "parallel plates," which takes into account the different sizes of the plates and the amount of charge that can be effectively stored on each. While this equation may be correct, it may be unnecessarily complicated for this simple problem. As such, $A=2\pi r (l-x)$, $C = \frac{\epsilon_0 A}{d}$, and $C = \frac{\epsilon_0 2\pi r (l-\frac{ma}{k})}{d}$, which relates the capacitance at a given point to the acceleration of the mass. 

However, while I understand the work that was done to arrive at this conclusion, I don't completely agree with it. In order to find the *change* in capacitance $\Delta C$, you would have to take a differential with respect to some variable, otherwise this change has no meaning. Even if you consider acceleration itself to be a change in the velocity of the mass over time, then we could say $\frac{\Delta C}{\Delta t} = -\frac{\epsilon_0 2\pi r \frac{\Delta x}{\Delta t}}{d}$, which only relates the change in capacitance to velocity, not acceleration. One can also prove that using this logic, the change in capacitance over time can only be related to odd derivatives of x (i.e. velocity, jerk, etc.). Thus, while I understand the methodology to relate capacitance to acceleration, I think that the wording should be changed in the future to prevent this kind of confusion. 

2. No changes to be made.  

