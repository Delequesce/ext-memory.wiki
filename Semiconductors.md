[[Power Amplifiers| Power Amplifiers]]

## Electron conduction
Semiconductors are materials that have a conductivity that lies somewhere within that of metals (high) and insulators (low). Materials such as Silicon, which have a valence shell of 4, have a wide separation between their valence band and conduction band that straddle the **Fermi level**. The Fermi level is the energy state at which the chance of an electron filling that state is 50%. Being near or above this level allows for high conductivity of a material. Intrinsic silicon can conduct electricity despite the wide **band gap** because thermal excitation can elevate electrons across the gap to the conduction band where they can freely move (current flow). By doping silicon with elements that have different valence shells however, the semiconductors can become more conductive. **N-type semiconductors** are made of silicon doped with an element like phosphorus, which has a valence shell of 5. This extra electron is more loosely associated with the silicon-phosphorus lattice and is therefore free to move through the conduction band. In fact, the doping creates energy levels near the top of the band gap, which allows for easier excitation into the conduction band. In a **P-type semiconductor**, the silicon is doped with something like boron, which has a valence shell of 3. This creates a **hole** in the valence band, which can then become filled by neighboring electrons. The shifting of electrons into the hole (which creates new holes) acts as if the hole is a positive charge moving opposite electron flow. Therefore, we talk about holes conducting positive charge through the valence band. In intrinsic silicon, both holes and electrons are the major carriers of charge. In n and p type, the **majority carriers** are electrons and holes respectively. P-type semiconductors also have extra energy bands, but they are filled with holes (empty) and right above the valence band, which allows electrons in the valence band to be excited into it, leaving more holes to flow in the valence band. 

[P and N type semiconductors](http://hyperphysics.phy-astr.gsu.edu/hbase/Solids/dope.html)

## Diodes

#### PN Diodes
When p and n type semiconductors are placed next to one another, a large gradient is formed at the junction of the two materials. Free electrons on the n side will move across the junction to the p side to fill the available holes. When they do, they form negative ions on the p-side, and the flow of electrons away from the n side leaves positive ions over there. This buildup of an ionic gradient (**built-in potential**) across the junction acts to oppose further hole or electron flow, and forms a **depletion layer**. 

When an extrinsic electric field is applied across the junction to oppose the built in potential, this is known as putting the material in **forward bias** This means that the positive terminal would be connected to the p side and the negative terminal would be connected to the n side. This allows holes and electrons to continue to flow, as they are energized and neutralize the ionic field due to **ionic screening**, which is simply the reduction of an electric field due to the movement of charge carriers within it. This means the depletion region gets thinner. If the junction is **reverse-biased**, the built-in potential is reinforced and current doesn't flow. This means that the depletion region gets thicker. This forms a basic diode that only allows current in one direction. 

##### Equations
* $N_A$ and $N_D$: Hole and Electron carrier concentrations, on the order of $10^{22} electrons/m^3$
* $n_i$: Intrinsic silicon carrier concentration,  
* Built in potential: $\Phi_0 = V_T ln(\frac{N_A N_D}{n_i^2})$
* Depletion Region Width: $x_n = [\frac{2K_s\epsilon_0 (\Phi_0 + V_R)}{q} \frac{N_A}{N_D(N_A+N_D)}]^{\small{1/2}}$, if doping is not the same between sides, the depletion region will extend into the more lightly doped side. If there is a huge difference, $\frac{x_n}{x_p} \cong \frac{N_A}{N_D}$.
* Small-signal depletion capacitance: $C_j = \frac{C_{j0}}{\sqrt{1+\frac{V_R}{\Phi_0}}}$, where $C_{j0} = \sqrt{\frac{qK_s\epsilon_0 N_D}{2\Phi_0}\frac{N_AN_D}{N_A+N_D}}$. Note that this is found by taking the depletion region area and multiplying by $qN_D$ to find the total stored charge. Then, it is differentiated with respect to the reverse bias voltage $V_R$. Immobile charge can then be found by $Q = 2C_{j0}\Phi_{0}\sqrt{1+\frac{V_R}{\Phi_0}}$.
* For a graded junction, the depletion capacitance is $C_j = \frac{C_{j0}}{(1+\frac{V_R}{\Phi_0})^m}$, with $C_{j0} = (1-m)[2qK_s\epsilon_0\frac{N_AN_D}{N_A+N_D}]^{1-m}\frac{1}{\Phi_0^m}$. The stored charge is just the integral of the capacitance with respect to $V_R$. 
* For large voltage changes in reverse bias, the average capacitance can be calculated as $C_{j-av} = 2C_{j0}\Phi_0\frac{\sqrt{1+\frac{V_2}{\Phi_0}}-\sqrt{1+\frac{V_1}{\Phi_0}}}{V_2-V_1}$, which for a 0 to 5V change is about $0.56C_{j0}$. This is useful for finding the charge time of a circuit, as the diode can then be just replaced with an equivalent capacitor. 

In a forward-biased diode, majority carriers will diffuse across the junction, which will increase minority carriers on the other side. As these carriers diffuse, the concentration will decrease linearly as the distance from the junction increases. The majority carriers that recombine are supplied by the metal contacts which are repelled from the applied forward-biased field. This effect is called **drift**, and is responsible for current flow. This current voltage relationship is $I_D = I_Se^{V_D/V_T}$, where the scale current $I_S \propto A_D(\frac{1}{N_A} + \frac{1}{N_D})$ is proportional to the area of the diode junction and inversely proportional to doping concentrations. 

The capacitance of a forward-biased diode has two components $C_T = C_d + C_j$. $C_j$ is the depletion capacitance as seen before, which is smaller now due to the reduced size of the depletion region (roughly $2C_{j0}$ and much smaller than $C_d$). $C_d$ is the **diffusion capacitance** and represents the minority carrier charge storage increases near the junction due to current flow. $C_d = \tau_T\frac{I_D}{V_T}$ For small signals, the diode can be modeled by a resistance (**incremental resistance**) in parallel with the capacitance $C_T$. Since $C_d$ is often the dominating capacitance, the transit time can be found simply as $\tau_T = r_dC_d$ and is equal to the diode's charge time. For smaller diode currents, $C_j$ becomes important and the charge time is larger than $\tau_T$. *Note: When a diode in forward bias is turned off, a negative current will flow for a short time due to the minority leakage current flowing back across the junction. This does not occur for [Schottky Diodes](#schottky-diode).*

<img src = "https://github.com/Delequesce/ext-memory/blob/master/Images/SmallSignalDiode.png" width = "400">

#### Schottky Diode
A Schottky Diode is formed from a lightly doped n-type semiconductor and a metal contact like aluminum or platinum. Free electrons in the metal travel across the fairly thin depletion region in forward bias to create a current. This diode has a lower forward voltage (due to thin depletion region) and a faster switching time (due to electrons being the majority carrier on both sides, hence no leakage current after the device is turned off. 

#### PIN Diode
A pn diode with an intrinsic region in between the p and n sides. This creates a much larger depletion region between the two sides across the intrinsic layer. In forward bias, holes and electrons will move from the p and n regions to the i region. Not all of them will recombine however, and there will be a finite amount of stored charge. This charge is proportional to the forward bias current: $Q =I_f\tau$, where $\tau$ is the recombination time. The resistance of the region is inversely proportional to charge and thus bias current, meaning that RF attenuation can be controlled via changing the DC bias. At low frequencies, it acts similar to a PN diode, except at frequencies below the transit time frequency $f_\tau = \frac{1300}{W^2}$. 

In reverse bias, the PIN diode acts as a parallel plate capacitor described by $C = \frac{\epsilon A}{W}$. This is because reverse bias depletes the i region of carriers, and the recombined areas of charge on the p and n sides are sufficiently far away due to the large i region. PIN diodes are often used for microwave or RF switching circuits, which switch much faster than RF relays.

 [PIN Diode Fundamentals](https://www.microsemi.com/document-portal/doc_view/134814-micronote-701-pin-diode-fundamentals)

#### Step Recovery Diode
This is a modification of the PIN diode where the doping level is decreased as the junction is approached, forming a more gradual intrinsic layer. This is done to reduce switching time due to the reduced amount of stored charge in forward bias. 

## Transistors
[Tranistor Basics](http://hyperphysics.phy-astr.gsu.edu/hbase/Solids/trans.html#c1)
#### Bipolar Junction Transistor (BJT)
This is composed of either an npn or pnp structure, with a small base current in the middle region that affects the current moving from one side to the other (emitter to collector). The emitter current $I_E = I_C + I_B = I_B+\beta I_B$, where $\beta$ is the current gain and is typically between 50 and 200. When the gate voltage surpasses 0.6V, electrons will flow across the depletion region into the base p region and back around to the n region. However, the lightly doped p region does not conduct much current. When the collector-emitter voltage is increased, electrons will then flow across the base through the collector, and the extra electrons provided by the collector will amplify the voltage by a large amount. The collector region generally has a very high positive voltage, which facilitates current flow when on and no current flow when off. It's value does not generally affect the actual current flow. 

[Electron Flow Video](https://www.youtube.com/watch?v=jVyyHfsAfyA)

<img src = "https://github.com/Delequesce/ext-memory/blob/master/Images/BJT.png" width = "600">

Carrier concentration in the base decreases linearly from emitter to collector. The collector current is produced by the minority carrier (electrons) in the base being swept across the depletion region due to the electric field there. Since the minority carrier concentration in the base $n_p(0) = n_{p0}e^{\frac{V_{BE}}{V_T}}$ and $I_C = qAD_n\frac{n_p(0)}{W_B}$, the amplitude of the collector current is exponentially determined by the base-emitter voltage, which is generally around 0.6V or 0.7V. $I_C = I_Se^{\frac{V_{BE}}{V_T}}$ lumps the area, charge, and other parameters into the **scale current** $I_S$. In reality, an increase in $V_{CE}$ does increase the collector current fairly linearly, can can be modeled in the **saturation region** ($V_{CE} > 0.3V$) by $I_C = I_Se^{\frac{V_{BE}}{V_T}}(1+\frac{V_{BE}}{V_A})$, where $V_A$ is the **early voltage** where the curve intersects the x-axis on the negative end. 

The base current is composed of two components, the movement of holes from the base to the emitter, and the movement of electrons from the emitter to the base. Since the base is lightly doped relative to the emitter, the emitter electron current dominates. Electrons move from emitter to base, and a small amount recombine with holes in the base, which are then replenished by holes from the base lead (base current). The rest of the electrons move through the collector (collector current). This is because in the base, they are minority carriers, and if they get too close to the base-collector junction, they will be whisked across it because it is in reverse bias. This is part of why the base region is kept so thin. 

There are 3 regions of activity in a BJT. These regions are **cutoff**, **forward-active**, and **saturation**. In the cutoff region, $V_{BE}$ is too low to forward-bias the pn junction, resulting in zero base current and the collector emitter region becomes an open circuit, driving the output voltage to the supply voltage. In the forward active region, the base-emitter junction is forward biased, which allows a base current to flow. Assuming the open circuit voltage between the collector and emitter is large enough to reverse bias the base-collector junction, current will flow from the supply, through the collector, and out of the emitter to ground (common emitter). In this region, the transistor acts as a linear current amplifier dependent on the base current. Finally, the saturation region is where the base current is high enough to saturate the collector current, which flows from collector to emitter across what has basically become a short due to the very low resistance of the junction. At this point, most of the voltage drops across the supply resistor, so $V_CE$ is almost zero, around 0.2-0.3V. This forward biases the base-collector junction, causing holes to flow from the base to the collector and opposes the collector current. At this point, the current is relatively fixed (although see early voltage note above). 

<img src = "https://github.com/Delequesce/ext-memory/blob/master/Images/BJTCircuit.png" width = "500">

Charge storage in the active region can be modeled by the [diffusion capacitance](#pn-diodes), where $C_d = \tau_b\frac{I_C}{V_T}$. In saturation, charge storage is $Q_s = \tau_s(I_B - \frac{I_C}{\beta})$, which can be simplified to $Q_s = \tau_sI_B$ because the **overdrive current** $I_B - \frac{I_C}{\beta}$ is basically just equal to the flow of holes from the base to the collector. $\tau_s$ is essentially equal to the **epitaxial region** transit time, which is the lightly doped $n^-$ region between the base and the collector. The time it takes for the majority charge to be removed and current across the BJT to shut off is $t_s = \tau_s\frac{I_B}{I_{BR}}$, where $I_{BR}$ is the reverse base current as the transistor is removing charge, and it is generally much higher than the forward base current. *Because of the drastic increase in stored charge in saturation mode, a BJT should never be used in saturation for high switching applications.* 

##### Small Signal Modelling
[Small Signal Models](https://www.allaboutcircuits.com/technical-articles/bjts-after-biasing-the-small-signal-model/)

* Pi-model:
  * The transconductance $g_m = \frac{I_C}{V_T}$, where $V_T = \frac{kT}{q}$ and is usually around 26mV at room temperature (300K). 
  * $r_\pi = \frac{V_T}{I_B}$ and accounts for the base-emitter voltage change as a function of the base current.
  * $r_o = \frac{V_A}{I_C}$ models the influence of collector voltage on collector current.
  * $g_mr_o$ is generally constant within the 2,000 to 8,000 range and sets the upper limit on voltage gain for the transistor. 
* T-model:
  * $r_e = \frac{\alpha}{g_m}$

*BJT's can have a gain that is orders of magnitude higher than a MOSFET.*

The speed at which a BJT's current gain drops to unity when the small signal collector is grounded is the **speed** of the transistor $f_t$. This frequency is given by $f_t = \frac{g_m}{2\pi C_{be} + C_{cb}}$ and indicates the upper limit on transistor frequency usage. This is normally specified for a given resistor at a particular bias current. 

#### CMOS Transistors
A **Complementary Metal Oxide Semiconductor** transistor is distinguished by having a separation between the gate and the base region by way of a thick band of silicon dioxide. This creates a capacitance between the gate and the source. When the gate-source voltage $V_{GS}$ is above a certain level called the **threshold voltage** $V_{Th}$, electrons begin to collect underneath the dioxide layer. This forms a conducting channel called the **inversion channel** which will allow current to flow from the drain to the source when $V_{DS}$ is positive. The amount of stored charge is proportional to $V_{eff} = V_GS - V_{Th}$ such that the current in the **triode** or linear region is $I_D = \mu_nC_{ox}(\frac{W}{L})[(V_{eff}V_{DS}-\frac{V_{DS}^2}{2}]$ and in the saturation region is equal to $I_D = \mu_nC_{ox}(\frac{W}{L})V_{eff}^2[1+\lambda (V_{DS} - V_{eff})]$, where the $\lambda$ models the increase in channel conductance as the channel gets shortened by an increase in $V_{DS}$ beyond the saturation or **pinch-off point** and is known as **channel-length modulation**. 

## Fabrication

### CMOS

#### Wafer Construction
Metallurgic-grade silicon is created in an electrode arc furnace, but is too impure for electronics use. A silicon gas is reduced and precipitated onto singe-crystal silicon to increase the purity. Unfortunately, the resulting structure is poly-crystalline, so it has to be melted and cooled while a single-crystalline ingot is slowly extruded. To form the lightly doped substrate, heavily doped silicon is added to the melt before extraction of the ingot, which allows diffusion through the ingot, forming a lightly doped resultant ingots. These ingots are then sliced into wafers, and often **epitaxial** layers will be grown on top. Standard doping might be around $ 2 x 10^{21}$ and the resistivity would be $10\text{ - }20\Omega \cdot cm$. 

#### Photolithography
**Photolithography** involves creating a glass mask that defines where the wells will go. These regions are blocked out through exposure to an electron beam. This mask is then overlayed a layer of **photoresist** that is placed above the silicon wafer. A thin layer of silicon dioxide is also placed in between the photoresist and the silicon to protect the surface. Negative photoresists polymerize and become insoluble when exposed to UV light, and thus when the mask is applied, only those regions outside of the well become hardened. After removing the non-hardened photoresist with a solvent, the remaining structure is baked to harden it, and the silicon dioxide is removed via an acid etch. Doping of these well regions is then performed. 

#### Doping
There are two common methods: 
1. **Diffusion**: A gas containing the dopant which s then diffused into the well regions in a high temperature furnace. Doping concentrations diffuse in a gaussian profile, with higher concentrations near the surface. 
2. **Ion Impantation**: Dopants in ion formed are generated by bombarding a gas with an electron beam and sending the result through a mass separator to purify it. This is then sent into the wells, with the depth and dosage independently controlled by the beam parameters. Unfortunately, this technique can cause **lattice damage** and a narrow doping profile. The solution to this involves **annealing**, the process of heating and slowly cooling the silicon, which allows the dopants to spread out more within the well. This technique is preferred nowadays due to its precision in making smaller and smaller integrated circuits. 

#### Field Oxides and CVD
**Chemical Vapor Deposition (CVD)** is a process of depositing silicon nitride on the surface using thermal energy. This is usually done before applying a positive photoresist and mask than covers all regions where the field-oxide will not go. The silicon nitride in the unprotected regions is then removed to allow for the placement of **field implants**. These implants are normally Boron ions for an n-channel transistor, which prevents inversion channels from forming when high voltage sources come near the semiconductor surface. This would allow for conduction of leakage currents between neighboring transistors, which is undesirable. This does not have to be done in the well region for a p-channel transistor because these well regions are far more heavily doped than the substrate, which reduces the likelihood that the region under the field oxide will invert.

The **field oxide** ($SiO_2$) is grown in either a wet or a dry process. 
1. Wet process: Water vapor is spread over the surface which diffuses into and reacts with the silicon to form the oxide. Faster. 
2. Dry process: Oxygen is introduced over the surface at a higher temperature, which reacts to form the oxide. Denser and less porous. 

The photoresist is usually removed before the field oxide growth, but the silicon nitride remains. The field oxide usually expands to be much thicker. 

#### Gate-oxide and Gate Formation
The silicon nitride and thin layers of silicon dioxide in non-implant regions is removed and the gate oxide is grown in a dry-process. Donors are then implanted to adjust the transistor threshold voltages. To form the polysilicon gate, the wafer is heated and silane ($SiH_4$) gas is flowed over it. At high temperatures, this deposits single-crystal silicon, but at lower temperatures ($650 \text{ } ^{\circ}C)$, a non-crystalline **polysilicon** will be deposited. It is often then implanted with arsenic ions to increase conductivity. Finally, a positive photoresist masking and etching procedure will be used to remove the polysilicon in regions other than the gate. 

#### Junction Implantation and Final Connection Steps
Photoresist is used to protect areas other than the junctions, and the junctions of high doping are ion implanted. Because of the thick silicon dioxide on one side and the protected gate region on the other (**self-aligned**), the two junctions bounded, and very little overlaps with the gate (reducing parasitic capacitance). 

A **substrate tie** is a region of high density doping that forms a junction with the substrate, allowing it to be grounded in the external circuit. For a CMOS, the above steps have created a p-channel transistor in the well, so now the n+ implants are placed in the substrate between the field implants to form the n-channel portion. Now mostly completed, the whole thing is covered in a thin layer of protective silicon dioxide glass through CVD, through which contact holes can be opened.

At this stage is when the aforementioned annealing process takes place, which broadens concentration profiles, heals the lattice damage caused by ion-implantation, and thickens the silicon dioxide. Metal such as aluminum is now deposited on the wafer, and a low-temperature (so you don't melt the aluminum) annealing might occur to strengthen the metal-silicon bonds. At this point, successive layers of silicon dioxide and metal are layered to interconnect contacts and distribute power-supply voltages. The final step is then deposition of an **overglass** for protection and the etching of pads for wire bonding.  

#### Variations
* Occasionally, two wells (one for p and one for n channel transistors) are used to optimally dope each one. This is called a **twin-tub process**. 

### BJT

The BJT is produced through similar steps to the CMOS. 
1. A $p^-$ substrate is implanted with $n^+$ regions where the transistors will be located. 
2. An $n^-$ epitaxial layer is then grown on top. 
3. The surface is etched to allow the field oxide to extend deeper into the epitaxial region for isolation.
4. The $n^+$ collector region is implanted, which extends into the $n^+$ region underneath the epitaxial layer. 
5. Heavily doped polysilicon is placed over the emitter, base, and collector regions. The base poly is highly doped to allow for high temperature diffusion of ions into the base to form the $p^+$ base region. 
6. Silicon dioxide is overlayed, which forms a spacer between the base and emitter poly, allowing them to be very close for minimal base resistance. 
7. The base is $p^-$ implanted and then the $n^+$ emitter polysilicon is implanted. The subsequent annealing process allows for diffusion of this into the base region to form the $n^+$ true emitter region. 

This process is also self-aligned, allowing the production of very small, high frequency BJTs.

## CMOS Layout and Design Rules

Many dimensions in a layout mask are defined in terms of $\lambda$, which is equal to half of the gate length L. For example, to prevent shorting of the source contact and gate poly junctions (which would short the gate and source to produce an always off transistor), the two masks must be placed at least $2\lambda$ away from one another. This is due to the worst-case alignment of two masks being $1.5\lambda$, which is basically the tolerance of error when designing and producing masks and physical CMOS devices. Another failure is when the gate poly doesn't fully cross the active region, which results in a short circuit between the drain and source due to the implant of junctions in all non-masked regions. Additionally, a non-catastrophic failure can occur when the contacts due not fully overlap the active region. This can be avoided by making the active region envelop the contacts by at least $1\lambda$ on each side. 

When determining the areas and perimeters of junctions, you don't count the gate side. Thus for shared junctions, the  perimeter is usually much smaller for a given area, which lowers the capacitance. Additionally, you divide the area and perimeter between the two transistors, meaning that the junction effectively has half of the normal capacitance (kind of). 

To find the threshold voltage of a given mosfet, you can simple step the gate source voltage while keeping the drain source voltage at a low level. The point at which the current passes 100nA is a good approximation of the threshold. 

## Uses

#### Class A amplifier
In this configuration, the output current flows for the entire input cycle, and produces an amplified copy of the input. It is made using a common emitter amplifier circuit that is biased at the Q point, generally half way between the supply voltage and ground. It produces nice, undistorted outputs, but is relatively inefficient (30-40%) due to the large quiescent bias current which dissipates much of the power as heat. 

[Rules for picking values](http://www.learnabout-electronics.org/Amplifiers/amplifiers21.php)