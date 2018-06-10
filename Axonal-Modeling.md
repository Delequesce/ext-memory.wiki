A compartmental model can be constructed for a section of an axon, where the membrane is modelled by a capacitor and channels are modelled by a resistor. 

Known Values:
* Specific Membrane Resistance:
$\frac{1}{g_m D_{ch} \pi d_a}$  
Membrane resistance normally has units of ohm-cm, which is because it is the reciprocal of conductance per cm. 
* Specific Axoplasmic Resistance: 
$\frac{2\rho_a}{\pi d_a^2}$  
Specific resistance (resistivity) is reported in units of $\Omega cm$. $R = \frac{\rho L}{A}$, so the resistance per length is just the specific resistance divided by $\pi r^2$.  
* Specific Membrane Capacitance  
Specific capacitance is reported in units of F/cm^2. Given the capacitor equation $C = \frac{\epsilon A}{th}$, the capacitance of the membrane is just the specific capacitance multiplied by the area. For a cable, the area is $\Delta x \cdot 2\pi a$. Dividing by $\Delta x$ gives you the capacitance per unit length. 

Calculations:
* Membrane Resistance: 
![](https://latex.codecogs.com/png.latex?R_m&space;=&space;\frac{r_m}{\Delta&space;x})
* Axoplasmic Resistance
![](https://latex.codecogs.com/png.latex?R_m&space;=&space;r_a\Delta&space;x)

Using these values, you can use Kirchoff's current law to produce the passive cable equation:

![Cable Equation]

[Cable Equation]: https://latex.codecogs.com/png.latex?V_m%20&plus;%20%5Ctau_m%5Cfrac%7BdV_m%7D%7Bdt%7D%20-%20%5Clambda%5E2%5Cfrac%7Bd%5E2V_m%7D%7Bdx%5E2%7D%20-%20i_%7Binj%7D%20%3D%20%5Cfrac%7Bd%5E2V_e%7D%7Bdx%5E2%7D

A short length constant will allow the voltage to decay very rapidly across space, whereas a short time constant will allow a rapid decay across time. Both of these will limit the ability of multiple pulses to sum and produce larger responses. Because the axoplasmic resistance varies inversely with the axon diameter squared, the length constant will depend on the size of the axon, whereas the time constant will not. This means that voltage decays more rapidly across space for a smaller axon. This is part of why the squid giant axon is so long: without myelination, the large size prevents massive voltage decay across such a large nervous system. 

For an active channel, the model now includes Nernst Potentials and conductances for many different ions (normally potassium, sodium, and chlorine/leak). The max conductance for a given ion can be written as:  

$\bar{g_{ion}} = g_{ion}D_{ch}A$  

which we write for convenience as:

$\hat{g_{ion}} = \bar{g_{ion}}\Delta x$

Then, the actual conductance is $G_{ion} = \bar{g_{ion}}P(ch = Open)$, where the probability of a channel being open is equal to the gate variables ($n^4$ for Potassium and $m^3h$ for sodium). In these equations, n, m, and h are individual probabilities for a gate being open, and the multiplication of these variables is the probability of all channels being open given that they are independent random events. 

The channel dynamics can be modeled by the differential equation: 

$\frac{dn}{dt} = \alpha_n (n-1) - \beta_n n$, where alpha and beta are just rate variables for this kinetic equation (which takes the same form as any sort of M-M chemical rate kinetics). Both the alpha and beta parameters depend on the membrane voltage, which determines ultimately how the ion conductances change for each channel for a changing membrane voltage. Because the membrane voltage determines the rate kinetics that control the channel conductances that affect the membrane voltage, this system serves as a control loop to regulate the voltage. 

Given that the current through an individual channel can be modeled as $I_{ion} = G_{ion}(V_m-E_{ion})$, we can use Kirchoff's current law to write the equation:

$C\frac{dV_m}{dt} + G_L(V_m-E_L) + G_{Na^+}(V_m-E_{Na^+})+G_{K^+}(V_m-E_{K^+}) = 0$

This whole circuit can then be used to replace the simple single channel circuit from the passive membrane. Additionally, if you wanted to model the effects of an injected current on the node voltage, you could do so easily here to solve for a single node's voltage over time. You only need the fully equation (PDE) to solve for space and time. 

#### Other Parameters
Myelinated axons are comprised of **Nodes of Ranvier** that have length of around 1um and internodal regions of around 100 times the diameter of the axon. This is because larger axons have lower axoplasmic resistance, which increases the length constant independent of myelination, and thus less current will decay between nodes, meaning that they can be placed farther apart. Active ion channels are only found at the nodes, whereas the internodal regions are modeled as a passive cable. The myelination of the internodal regions allows for a higher length constant and time constant (due to a higher membrane resistance), which allows for minimal current loss across longer regions of axon and faster charging of the membrane (lower capacitance due to increased membrane thickness). This results in **saltatory conduction**, which is the sporadic *hopping* of the current along the axon. 
