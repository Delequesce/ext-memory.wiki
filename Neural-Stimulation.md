#### Terminology
The cathode is the negative voltage terminal and the anode is the positive voltage terminal. In cathodal stimulation, anions flow from cathode to anode, whereas in anodal stimulation, cations flow from anode to cathode. 

Bipolar Stimulation: 
* Cathodal Stimulation: In bipolar stimulation, current flows from the cathode to the anode outside of the nerve (it doesn't flow into the nerve at all). This causes movement of positive ions away from the external surface of the membrane, depolarizes the membrane (positive ions inside the axon migrate to interior membrane). This triggers an action potential in both directions (**orthodromic** and **antidromic**). Under the anode however, the reverse action potential (the antidromic) is arrested (**anodal blocking**) by the accumulation of positive charge on the external membrane surface, which hyper-polarizes the membrane. This is why the cathode (black) should always be placed distal to the anode (red).  
* Anodal Stimulation: This is the same as cathodal stim, just the direction and sign of ionic current is flipped. In this case, the action potential is generated at a **virtual cathode**.  

[Helpful Site](https://www.asnm.org/blogpost/1635804/290597/Understanding-Anodal-and-Cathodal-Stimulation)

![Bipolar Stim](https://github.com/Delequesce/ext-memory/blob/master/Images/BipolarStim.jpg)

Monopolar Stimulation: In a monopolar configuration, the current source and sink are provided by a single electrode, but at different times. An initial, depolarizing pulse is applied for the specified pulse width (0-255us), followed by a charge balanced, hyperpolarizing current that lasts until the end of the inter-stimulus interval (ISI), which is set by the simulator (usually 50ms for 20Hz stim). 

The basics of operation are that an action potential is generated under the cathode, and travels along the external membrane to both edges of the cuff. Since the real anode is distant, the current then flows outward away from the nerve, which creates a **virtual annode**, which hyperpolarizes the membrane and prevents action potential flow. However, the action potential is able to conduct in the escape direction due to some configuration of the cuff. Because the current has to travel such a far distance to the annode, the biphasic nature of the pulse is able to draw the current back in through the same electrode very slowly, preventing large current draw through the tissue. 

[Mortimer Explanation](https://case.edu/groups/ANCL/pages/99/Ch4-2-Preprint.pdf)

### Selectivity Considerations

#### Pre-pulsing
Prepulsing is a technique wherein a low, sustained depolarizing current pulse is applied to the nerve, which inactivates a higher proportion of fast sodium channel h gates. This has the effect of desensitizing the axons to a depolarizing pulse. This technique takes advantage of the fact that large, thickly myelinated fibers will be more easily activated by an incoming pulse (higher membrane resistance), which generally causes a reversal of the standard recruitment pattern and activation of primarily fast fatigable fibers. Pre-pulsing will therefore cause a greater desensitization of the larger fibers and thus allow the smaller fibers to be recruited at lower relative thresholds.  