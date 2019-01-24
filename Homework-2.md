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
