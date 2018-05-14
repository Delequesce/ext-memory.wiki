### Thermocouples

Thermocouples are created when two pieces of metal with different electron affinities are joined together. As electrons move to the metal with higher affinity, this creates a charge separation that balances further charge flow, similar to the electrochemical equilibrium discussed for cell membranes. This electrical field that develops is constant for a given metal, but dependent on temperature. Thermocouples also don't need electrical power or current flow. 

![](https://latex.codecogs.com/gif.latex?E_{Tx}&space;-&space;E_{r}&space;=&space;bT_x&space;-&space;const)

Thermocouples are disadvantaged by a low sensitivity where b is typically less than 1mV/C. These can be improved by using a thermopile. These work by adding a bunch of junctions in series to add the voltage changes together. 

![](https://github.com/Delequesce/ext-memory/blob/master/Images/Thermopile.jpg)

### Thermistors

Thermistors rely on actual power and current flow to detect temperature changes with a higher sensitivity than a thermopile. At higher temperatures, more electrons in the semiconductor can move from the valence band to the free conduction band, which decreases the overall resistance and allows a greater current flow across the thermistor. 

![](https://github.com/Delequesce/ext-memory/blob/master/Images/ThermistorEqs.png)

Thermistors pass current, and thus generate heat while measuring temperature at the same time. If it is small, it's not a problem, but if it is large, the thermistor should be driven with a current source. Under this schema, an increase in temperature will decrease the resistance, which will decrease the overall power, decreasing the heat dissapated and stabilizing the output. Under a voltage driven scheme, power increases, leading to a positive feedback loop and overheating (thermal runaway). 
