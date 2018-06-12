### Terminology
The cathode is the negative voltage terminal and the anode is the positive voltage terminal. In cathodal stimulation, anions flow from cathode to anode, whereas in anodal stimulation, cations flow from anode to cathode. 

#### Bipolar Stimulation: 
* Cathodal Stimulation: In bipolar stimulation, current flows from the cathode to the anode outside of the nerve (it doesn't flow into the nerve at all). This causes movement of positive ions away from the external surface of the membrane, depolarizes the membrane (positive ions inside the axon migrate to interior membrane). This triggers an action potential in both directions (**orthodromic** and **antidromic**). Under the anode however, the reverse action potential (the antidromic) is arrested (**anodal blocking**) by the accumulation of positive charge on the external membrane surface, which hyper-polarizes the membrane. This is why the cathode (black) should always be placed distal to the anode (red).  
* Anodal Stimulation: This is the same as cathodal stim, just the direction and sign of ionic current is flipped. In this case, the action potential is generated at a **virtual cathode**.  

[Helpful Site](https://www.asnm.org/blogpost/1635804/290597/Understanding-Anodal-and-Cathodal-Stimulation)

![Bipolar Stim](https://github.com/Delequesce/ext-memory/blob/master/Images/BipolarStim.jpg)

#### Monopolar Stimulation
In a monopolar configuration, the current source and sink are provided by a single electrode, but at different times. An initial, depolarizing pulse is applied for the specified pulse width (0-255us), followed by a charge balanced, hyperpolarizing current that lasts until the end of the inter-stimulus interval (ISI), which is set by the simulator (usually 50ms for 20Hz stim). 

The basics of operation are that an action potential is generated under the cathode, and travels along the external membrane to both edges of the cuff. Since the real anode is distant, the current then flows outward away from the nerve, which creates a **virtual annode**, which hyperpolarizes the membrane and prevents action potential flow. However, the action potential is able to conduct in the escape direction due to some configuration of the cuff. Because the current has to travel such a far distance to the annode, the biphasic nature of the pulse is able to draw the current back in through the same electrode very slowly, preventing large current draw through the tissue. 

[Mortimer Explanation](https://case.edu/groups/ANCL/pages/99/Ch4-2-Preprint.pdf)

The electrodes use function off of the [double layer capacitance](./Electrodes#amperometric-transducers) principle, where a voltage difference is generated between the electrode surface and a reference. Charge buildup on the electrode surface (normally a negatively charged cathode) attracts cations encased in a hydrate shell to the surface. The buildup of water between the negative and positive charges forms a capacitor that translates the generated electric voltage into ionic current in the tissue. There are also Faradaic currents that occur at sufficiently high charge levels that occur due to actual electron transfer between the metal and molecules in solution (redox reactions). This current should generally be kept small, as many redox reactions produce harmful biproducts (such as reactive oxygen species), or transfer electrons irreversibly, resulting in a non-zero charge injection into the tissue. Materials whose oxidation produces safe and reversible reactions (noble metals such as platinum and iridium, which produce oxide coatings or hydrogen ion adsorption) are often used for stimulation. Iridium is often added to platinum to increase the strength, as it forms smaller grains.

Additionally, reversibility of faradaic reactions is partially determined by the rate kinetics versus the rate of mass transport at the interface. If a reaction has fast kinetics but slow transport, large currents can be generated at the surface without large potential changes. Products of these reactions do not move much do to the slow transport, causing them to linger around the surface and function as an effective charge storage. Upon switching of the biphasic pulse, this charge can then be readily extracted. 

<img src = "https://github.com/Delequesce/ext-memory/blob/master/Images/ThreeElectrodeSystem.png" alt = "Three Electrode System" width = "600">

In the diagram above, the the reference electrode can be modeled as a purely resistive electrode (like Ag/AgCl), whereas the large size (and thus huge capacitance) of the counter electrode allows it to be modeled as a pure capacitor. The reference electrode is only needed for measuring the *true potential* (and not just the difference between the working and counter electrodes). Stimulation can be performed with just a working and a counter. 

[See this for better explanation](http://bme.ccny.cuny.edu/faculty/mbikson/BiksonJNeuroMethods2005.pdf) 

#### Pulse Shape
A biphasic pulse is used in order to minimize the net charge injection and to quickly reverse the negative voltage at the electrode surface, which can cause tissue damage due to electron transfer. However, since not all of the charge went towards charging the double layer capacitance and some went into irreversible faradaic reactions, a pulse that is perfectly charge matched will result in a swing to a positive voltage (anode), which will increase corrosion of the electrode. (This is kind of confusing, but basically, when a voltage is set up, electrons flow from the anode to the cathode, effectively oxidizing the anode metal. This then allows formation of oxides or salts on the surface of the electrode, which is what corrosion is. At the cathode, the gain of electrons does not effect the already stable metal deposited on the surface, and instead these electrons build up on the surface to attract the cations in hydrate shells described before). Too large of a counter pulse can also arrest the action potential by hyperpolarizing the membrane. Thus, a delayed or even more spread out (what we use) anodic phase is used. While this limits corrosion and increases effectiveness, it does have the potential to increase tissue damage if the metals chosen form dangerous biproducts.   

<img src = "https://github.com/Delequesce/ext-memory/blob/master/Images/PulseTypesChart.png" alt = "Pulse Types Chart" width = "700">

### Selectivity Considerations

#### Pre-pulsing
Prepulsing is a technique wherein a low, sustained depolarizing current pulse is applied to the nerve, which inactivates a higher proportion of fast sodium channel h gates. This has the effect of desensitizing the axons to a depolarizing pulse. This technique takes advantage of the fact that large, thickly myelinated fibers will be more easily activated by an incoming pulse (higher membrane resistance), which generally causes a reversal of the standard recruitment pattern and activation of primarily fast fatigable fibers. Pre-pulsing will therefore cause a greater desensitization of the larger fibers and thus allow the smaller fibers to be recruited at lower relative thresholds.  