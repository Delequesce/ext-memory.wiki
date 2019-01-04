## Electron conduction
Semiconductors are materials that have a conductivity that lies somewhere within that of metals (high) and insulators (low). Materials such as Silicon, which have a valence shell of 4, have a wide separation between their valence band and conduction band that straddle the **Fermi level**. The Fermi level is the energy state at which the chance of an electron filling that state is 50%. Being near or above this level allows for high conductivity of a material. Intrinsic silicon can conduct electricity despite the wide *band gap* because thermal excitation can elevate electrons across the gap to the conduction band where they can freely move (current flow). By doping silicon with elements that have different valence shells however, the semiconductors can become more conductive. **N-type semiconductors** are made of silicon doped with an element like phosphorus, which has a valence shell of 5. This extra electron is more loosely associated with the silicon-phosphorus lattice and is therefore free to move through the conduction band. In fact, the doping creates energy levels near the top of the band gap, which allows for easier excitation into the conduction band. In a **P-type semiconductor**, the silicon is doped with something like boron, which has a valence shell of 3. This creates a *hole* in the valence band, which can then become filled by neighboring electrons. The shifting of electrons into the hole (which creates new holes) acts as if the hole is a positive charge moving opposite electron flow. Therefore, we talk about holes conducting positive charge through the valence band. In intrinsic silicon, both holes and electrons are the major carriers of charge. In n and p type, the **majority carriers** are electrons and holes respectively. P-type semiconductors also have extra energy bands, but they are filled with holes (empty) and right above the valence band, which allows electrons in the valence band to be excited into it, leaving more holes to flow in the valence band. 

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
* Small-signal depletion capacitance: $C_j = \frac{C_{j0}}{\sqrt{1+\frac{V_R}{\Phi_0}}}$, where $C_{j0} = \sqrt{\frac{qK_s\epsilon_0 N_D}{2\Phi_0}}$. Note that this is found by taking the depletion region area and multiplying by $qN_D$ to find the total stored charge. Then, it is differentiated with respect to the reverse bias voltage $V_R$. Immobile charge can then be found by $Q = 2C_{j0}\Phi_{0}\sqrt{1+\frac{V_R}{\Phi_0}}$.



#### PIN Diode
A pn diode with an intrinsic region in between the p and n sides. This creates a much larger depletion region between the two sides across the intrinsic layer. In forward bias, holes and electrons will move from the p and n regions to the i region. Not all of them will recombine however, and there will be a finite amount of stored charge. This charge is proportional to the forward bias current: $Q =I_f\tau$, where $\tau$ is the recombination time. The resistance of the region is inversely proportional to charge and thus bias current, meaning that RF attenuation can be controlled via changing the DC bias. At low frequencies, it acts similar to a PN diode, except at frequencies below the transit time frequency $f_\tau = \frac{1300}{W^2}$. 

In reverse bias, the PIN diode acts as a parallel plate capacitor described by $C = \frac{\epsilon A}{W}$. This is because reverse bias depletes the i region of carriers, and the recombined areas of charge on the p and n sides are sufficiently far away due to the large i region. PIN diodes are often used for microwave or RF switching circuits, which switch much faster than RF relays.

 [PIN Diode Fundamentals](https://www.microsemi.com/document-portal/doc_view/134814-micronote-701-pin-diode-fundamentals)

#### Step Recovery Diode
This is a modification of the PIN diode where the doping level is decreased as the junction is approached, forming a more gradual intrinsic layer. This is done to reduce switching time due to the reduced amount of stored charge in forward bias. 

## Transistors
[Tranistor Basics](http://hyperphysics.phy-astr.gsu.edu/hbase/Solids/trans.html#c1)
#### Bipolar Junction Transistor (BJT)
This is composed of either an npn or pnp structure, with a small base current in the middle region that affects the current moving from one side to the other (emitter to collector). The emitter current $I_E = I_C + I_B = I_B+\beta I_B$. When the gate voltage surpasses 0.6V, electrons will flow across the depletion region into the base p region and back around to the n region. However, the lightly doped p region does not conduct much current. When the collector-emitter voltage is increased, electrons will then flow across the base through the collector, and the extra electrons provided by the collector will amplify the voltage by a large amount. The collector region generally has a very high positive voltage, which facilitates current flow when on and no current flow when off. It's value does not generally affect the actual current flow. 

[Electron Flow Video](https://www.youtube.com/watch?v=jVyyHfsAfyA)

<img src = "https://github.com/Delequesce/ext-memory/blob/master/Images/BJT.png" width = "600">

Carrier concentration in the base decreases linearly from emitter to collector. The collector current is produced by the minority carrier (electrons) in the base being swept across the depletion region due to the electric field there. Since the minority carrier concentration in the base $n_p(0) = n_{p0}exp\frac{V_{BE}}{V_T}$ and $I_C = qAD_n\frac{n_p(0)}{W_B}$, the amplitude of the collector current is exponentially determined by the base-emitter voltage, which is generally around 0.6V or 0.7V.  

The base current is composed of two components, the movement of holes from the base to the emitter, and the movement of electrons from the emitter to the base. Since the base is lightly doped relative to the emitter, the emitter electron current dominates. Electrons move from emitter to base, and a small amount recombine with holes in the base, which are then replenished by holes from the base lead (base current). The rest of the electrons move through the collector (collector current). 