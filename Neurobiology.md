## Sensory System
There are five main classes of sensory receptors:
1. Mechanoreceptors
2. Thermoreceptors
3. Electromagnetic Receptors
4. Nociceptors
5. Chemoreceptors

The largest and fastest fibers ($A\alpha /\beta$) are generally for things such as motor function (skeletal muscle) and proprioception (GTO, muscle spindle). The slowest fibers (small myelinated and unmyelinated C fibers), generally conduct sensations such as pain, temperature, and sympathetic activity (autonomic). 

### Visual System

#### Main Cells:

1. Cones: There are 3 types of cones that sense different portions of this spectrum, S, M, and L cones for short, medium, and long wavelengths.  Our eyes are only attuned to waves within the visible EM spectrum, which ranges from around 400-700nm. The highest density of cones is found in the fovea, which is where visual acuity (sharpness) is highest. They have very fast integration speeds, meaning they can respond very quickly to changes in incoming photons. 
2. Rods: Highly sensitive to light due to the higher amount of photopigment (rhodopsin) in its discs. They have a high amplification and a high integration speed, meaning that they are slow to respond to changes in light intensity. There are many more rods than cones. The individual discs contain the transmembrane G-protein receptor (rhodopsin), which is just the opsin protein with retinal attached. When light hits this protein, the retinal changes from a cis to a trans isomer, which triggers a second messenger cascade. 

In the dark, sodium channels on the rod outer membrane are open, allowing sodium to flow in and depolarize the cell. (This is important for setting the cell at a more moderate level for greater range). When light hits the rhodopsin protein, it triggers a second messenger cascade whereby the rate of conversion of cGMP to GMP is increased. Since cGMP is crucial for keeping the sodium channels open, this conversion causes less sodium to flow into the rod, which reduces glutamate output at the end terminus. Additionally, calcium can flow through the sodium channel, which in the dark, acts to increase the sensitivity of rhodopsin and elements of the cascade to respond more strongly to small amounts of incoming light. When the channel is closed in bright light, this calcium flow is stopped and the sensitivity goes down. 

![Rod Second Messenger Cascade](https://github.com/Delequesce/ext-memory/blob/master/Images/RodSMCascade.png)

These structures are located at the very back of the retina, which keeps them close to the blood supply. There is also a darkly pigmented layer right behind them to prevent back-scattering. 

![Rods Cones Chart](https://github.com/Delequesce/ext-memory/blob/master/Images/RodsvConesChart.png)

![Rods and Cones](https://github.com/Delequesce/ext-memory/blob/master/Images/RodsCones.png)

3. Bipolar Cells: These have either an on or an off pathway. The on cells are activated when the cone/rod does not release glutamate (in the presence of light), whereas the off cells are activated by the glutamate release of a dark cone. Rods however only connect to a single bipolar cell, which is fed into an amacrine cell before being fed back into the dual bipolar pathway shared by the cones. These cells also have specific on and off regions, which respond to light focuses on one region or another. Light that hits (after being processed by the rods and cones) the on area will produce an excitation, whereas light hitting the off area will produce inhibition. 

4. Horizontal Cells: Act to sharpen an image by inhibiting neighboring cones when a cone is activated. 

5. Amacrine Cells: Provide lateral processing of incoming bipolar cell information that helps sharpen the image, increase the gain, and integrate information before sending it to the ganglion cells. They also help to process information from the single bipolar pathway of rods before feeding it back into the cone bipolar pathways. The result is that incoming light acts to amplify the difference between the on and off bipolar cells (excites on cell and inhibits off cell) for increasing the magnitude of the response. 

6. Ganglion Cells: Last processing layer that has many fewer cells (due to integration of upper layers) and feeds into the optic nerve. 

The full structure of the retina is shown below. Note that light enters the retina from the bottom, passing through all of the latter processing layers before actually reaching the rods and cones.

![Retinal Structure](https://github.com/Delequesce/ext-memory/blob/master/Images/Retina.png)

#### Other important regions: 

1. Foveola: Where acuity is the sharpest in the very center of the eye.
2. Optic disc: Where the optic nerve leaves the retina, no rods or cones are present. This hole in the visual field is filtered out by the processing layers. 
3. Optic Chiasm: Because light from the left will hit the right side of the retina (and vice versa), information from the right eye must cross over to the left half of the brain (along with the information from the left eye). This results in a crossing of information from right to left at the Optic Chiasm.  

## Axonal Modelling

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

This whole circuit can then be used to replace the simple single channel circuit from the passive membrane. 

#### Other Parameters
Myelinated axons are comprised of **Nodes of Ranvier** that have length of around 1um and internodal regions of around 100 times the diameter of the axon. This is because larger axons have lower axoplasmic resistance, which increases the length constant independent of myelination, and thus less current will decay between nodes, meaning that they can be placed farther apart. Active ion channels are only found at the nodes, whereas the internodal regions are modeled as a passive cable. The myelination of the internodal regions allows for a higher length constant and time constant (due to a higher membrane resistance), which allows for minimal current loss across longer regions of axon and faster charging of the membrane (lower capacitance due to increased membrane thickness). This results in **saltatory conduction**, which is the sporadic *hopping* of the current along the axon. 

## Action Potentials

#### Nernst Equation and GHK

Nernst:  

![Nernst Equation](https://latex.codecogs.com/png.latex?E_{ion}&space;=&space;\frac{RT}{zF}ln\bigg(\frac{[ion_{out}]}{[ion_{in}]}\bigg))

GHK:  

![GHK](https://latex.codecogs.com/png.latex?V_m&space;=&space;\frac{RT}{F}ln\bigg(\frac{\sum&space;P_{ion}[ion_{out}]}{\sum&space;P_{ion}[ion_{in}]}\bigg))

* The RT/F term is generally simplified to 61.5mV. 
* If there are negative ions, the position of the inside and outside concentrations are simply flipped. 

#### Resting Potential 
At rest, the membrane potential exists due to the concentration gradient of multiple ions across the membrane. To take potassium as an example, as it tries to move from inside to out, the flow of positive ions to the outside of the cell causes a charge separation across the membrane. This electric field grows in magnitude to resist the further flow of the positive ions until there is no net flow and a dynamic equilibrium has formed (at the Nernst Potential). At rest, the membrane is highly permeable to potassium and chloride, which sets the membrane potential in between the Nernst Potentials for these two ions according to the [GHK](#nernst-equation-and-ghk). 

![Ionic Potentials](https://github.com/Delequesce/ext-memory/blob/master/Images/IonicPotentials.PNG)

#### Other Conductances

Fast Potassium: has a single activation gate (opens due to hyperpolarization) and a single inactivation gate (closes due to depolarization). Thus, this channel being open in a hyperpolarized cell will act against depolarizing current, meaning that it will take much more time for the membrane to charge up and for threshold to be reached. Once an action potential does eventually fire, then the rate of fire gradually speeds up due to the inactivation gate turning off. This is useful for modulating stimuli that are okay over short time periods, but after a while need to be responded to. Being open at rest, these channels also contribute to the resting membrane potential. It helps to filter out weak, transient stimuli in favor of stronger or more prolonged stimuli, while also allowing for more dynamic control for firing speed. 


### Potentiation

When the presynaptic neuron is fired, it causes the release of glutamate from its synaptic terminal. This then binds to AMPA and NMDA channels, which act to depolarize the postsynaptic neuron. However, binding of glutamate to NMDA channels is very limited due to the presence of extracellular magnesium, which blocks the channel from passing calcium. When the postsynaptic neuron is excited, the depolarization leads to a relief of the magnesium block, which then allows for calcium flow into the postsynaptic cell. This leads to a buildup of calcium which then helps recruit more AMPA channels to the postsynaptic membrane surface, thereby increasing the conductance of the synapse. This allows for later presynaptic firing to more strongly depolarize the postsynaptic neuron and induce reciprocal firing. This means that the two neurons must be fired within a certain time period of one another in order for the magnesium block to be removed and allow for calcium build-up and channel up-regulation. 

## Bioelectric Cells
#### Glia
1. Oligodendrocytes: CNS Neuron that wraps around axons, producing myelination. Due to the color of these cells, these myelinated axons are called "white matter". Oligodendrocytes send out projections that wrap around axon sections, meaning that a single cell can myelinate multiple axons. Each sheath is roughly 1um thick.  
![Oligodendrocyte](https://github.com/Delequesce/ext-memory/blob/master/Images/Oligodendrocyte.svg)   
2. Schwann Cells: PNS Neuron that wraps multiple times around an axon, producing multiple layers of myelin. There are separate cells for each internode of the axon, and the nucleus of each cell is found within the outermost myelin layer.   
![Schwann Cell](https://github.com/Delequesce/ext-memory/blob/master/Images/SchwannCell.jpg)  
3. Astrocytes: CNS Neuron that helps support and regulate the extracellular space of the neuron. They help maintain ion balances, provide nutrients, are important in the inflammatory and repair processes, and also help to maintain the blood-brain barrier. They have many projections that can synapse and connect to many axons, cell bodies, capillaries, etc. Their ability to regulate ionic balance is due to their permeability to potassium, which helps clear the increased extracellular potassium released following an action potential. If this is impaired, this concentration will rise and interfere with the normal electrochemical gradient, which can lead to epileptic activity (due to a depolarization of the cell at rest and a reduction in the rectifying current at the peak of the action potential).

Glia outnumber neurons around 2-10:1. 

#### Types of Neural Cells
1. Unipolar: Invertebrates, cell body at one end and dendrites at the other (a basic neuron without the dendrites)
2. Bipolar: Cell body lies directly along the axon path (retinal cells). 
3. Pseudo-unipolar: Similar to bipolar, but the cell body lies off the axon rather than right along it (Sensory Neuron).
4. Motor Neuron: Lots of dendrites (input) surrounding a cell body (integrate), which sends signals along an axon (conductive) to the end terminus (output). These neurons can synapse with multiple muscle cells to produce contractive force. 
5. Pyramidal Cell: Has apical and basal dendrites that allow for thousands of connections, all of this information passes through the cell body and then through multiple axons to other cells. 
6. Purkinje Cells: Has a huge dendritic tree that all feeds into the cell body to be integrated and distributed through multiple axons. 
#### Cell Transport
1. Fast transport (400mm/day) goes in both directions and transports components (like neurotransmitters) between the cell body/nucleus and the synaptic terminal.
2. Slow transport goes is only anterograde and transports components relevant to cytoskeletal structure (e.g. actin).

If the cell body is cut, a cell dies. If the axon is cut, the point unconnected to the cell body dies away (**Wallerian Degeneration**), and the remaining section will extend pseudopodia (1mm/day) until some kind of barrier is reached (e.g scar tissue, muscle, other neurons). These projections can also grow back onto the host neuron, producing a **neuroma**. These neuromas are partially responsible for phantom pain. 

#### Synapses
1. Gap Junctions: Very fast electrical transmission between cells for coordinating activity (cardiac cells). These are bidirectional, but unmodulated, meaning there is less flexibility or amplification. 
2. Chemical Synapses: Slower chemical transmission using neurotransmitters that allows for modulation and amplification, as well as sending a wide variety of signals throughout the body. Information across these is unidirectional.

Chemical synaptic transmission occurs when depolarizing wave reaches the end terminus, causing the opening of calcium ion channels. This calcium causes vesicles to fuse to the cell membrane and exocytose, releasing their stored neurotransmitters. These transmitters then generally bind to sodium or other ionic channels on the post-synaptic cell surface, which then allows for ligand-gated opening of these channels to produce current flow into the post-synaptic cell.  

##### Requirements for Being a Neurotransmitter
1. Must be produced presynaptically
2. Must have excitatory action on the post-synaptic cell
3. Must function if applied exogneously
4. Must have a mechanism for clearance from the synaptic cleft

## Channels 

#### Receptor Types

1. Ligand-Gated: Ionotropic. 

2. G-Protein Coupled: Metabotropic. 
   1. cAMP Pathway:
   2. Phosphotidylinositol: 

#### Regulation

Antagonist molecules may impede normal channel function either through **competitive** or **non-competitive** binding.
* Competitive: Antagonist binds to same site as agonist, blocking binding and normal function.
* Non-competitive: Antagosist binds to an alternate site and regulates through **allosteric regulation**. Non-competitive antagonists can also technically bind to the active site, but act to reduce the maximum response of the channel rather than just inhibit it (meaning no amount of agonist can counter the effect of a non-competitive antagonist). 





[Cable Equation]: https://latex.codecogs.com/png.latex?V_m%20&plus;%20%5Ctau_m%5Cfrac%7BdV_m%7D%7Bdt%7D%20-%20%5Clambda%5E2%5Cfrac%7Bd%5E2V_m%7D%7Bdx%5E2%7D%20-%20i_%7Binj%7D%20%3D%20%5Cfrac%7Bd%5E2V_e%7D%7Bdx%5E2%7D

