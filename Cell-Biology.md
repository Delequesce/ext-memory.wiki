## Cell Membrane
The cell membrane and that of most organelles are composed of a **phospholipid bilayer**. Phospholipids have a choline-phosphate-glycerol head that is hydrophillic, which is attached to two fatty acid tails that are hydrophobic. The dual nature of this molecule makes it **amphipathic**. Whereas conical phospholipids will form spherical **micelles** in water, the dual-tailed phospholipids arrange to form a bilayer. Lipids can rotate and diffuse laterally, but will not generally flip from top to bottom. Negatively charged amino acids and lipids will always face the cytosol, meaning the inside of the membrane will be more negative than the outside. 

**Lipid rafts** are regions with a high density of **sphingolipids**, cholesterol, and GPI anchored proteins. Due to the more saturated tails of the sphingolipids, these rafts are thicker, and the cholesterol makes them more rigid. 

#### Cholesterol
Cholesterol is a molecule with a polar head group attached to a rigid, steroid ring structure, attached to a nonpolar tail. It makes up anywhere from 0% to 25% of the cell membrane, and serves to stiffen the cell membrane by nestling in between phospholipids.  

<img src = "https://github.com/Delequesce/ext-memory/blob/master/Images/Cholesterol.png" alt = "Cholesterol" width = "300">

Instead of forming bonds with water, insoluble lipids will be surrounded by a hydrous shell. These are denoted **annular lipids**. 

### Membrane Proteins

Membrane proteins can take on a variety of forms, with the most common being alpha-helical transmembrane proteins. These protein must have their amino acids arranged such that non-polar amino acids are on the inside and polar amino acids are on the outside. 

#### Solublizing Membrane Proteins
Detergents such as Triton X-100 can be added to a membrane containing sample to break up the membrane and form water soluble lipid-protein-detergent complexes. They also help to seal up the loose ends of the membrane by arranging themselves around the edges. These detergent molecules are also phospholipids, and thus when enough of them are added, they begin to form micelles. 

Upon removing the protein from the bilayer and having access to newly formed lipid-detergent micelles, an artificial cell can be constructed with a working protein inorporated into it once the detergent is removed. This allows for isolated study of a protein in a somewhat natural environment. 

#### Lateral Diffusion
Proteins will laterally diffuse through the membrane to create a more even concentration. There are several techniques to study the rate at which this occurs:
1. Fluorescence Recovery After Photobleaching (FRAP): Antibodies against a specific membrane protein are labelled with a fluorescent molecule and a laser beam bleaches a specific patch of membrane. The fluorescence intensity in this region is then monitored over a period of time to determine the recovery rate. 
2. Fluorescence Loss In Photobleaching (FLIP): Same basic technique as above, only here, the measurement area is adjacent to the bleached area, and the rate of fluorescence loss is measured as proteins migrate to fill the gap. 

Proteins will not diffuse across tight junctions, which helps maintain apical vs basolateral protein concentrations. Lateral mobility can also be restricted if the proteins form complexes with internal molecules (second messenger systems) or external molecules, cells, or the ECM. 

### Membrane Transport
Diffusion of molecules across the membrane can either be done actively, passively, or transporter-assisted passively. The rate of transport for simple diffusion increases linearly with concentration, but forms a logarithmic curve for transported-mediated (M-M kinetics). 

Transport can either be **uniport** (one molecule travels in one direction), **symport** (molecules move in same direction), or **antiport** (molecules move in opposite directions). An example of this is in glucose movement across intestinal cells, where intestinal sodium travels down its concentration gradient into the endothelial cell, causing symport transfer of glucose. Glucose then diffuses down its concentration gradient across the basolateral membrane in uniport transfer. Lastly, antiport sodium potassium exchangers help restore the electrochemical gradient by exchanging three sodium ions for two potassium ions in an active process. 

#### Ion Channels
Ion channels will often have a **selectivity filter**, where the proteins that make up the channel will have highly polarized regions that attract the ion of interest while repelling oppositely charged ions. This idea can be extended to channels that have polar heads or water molecules arranged such that the ion must have the right electron shell radius in order to correctly bond with all of the projections of the channel. This is how channels can differentiate between potassium and sodium, for example. This is also how ion pores can constrict or dilate to allow ions to flow or not. 

#### Recording Techniques

**Patch clamp** recording is when a small amount of suction is applied to a section of membrane to isolate a small number (or even a single) ion channel. This suction forms a tight seal, which allows dissociation of the channel from the rest of the membrane. This channel can then be inserted into an artificial membrane for closer examination. 

## Channels 

#### Ligand-Gated
Ionotropic

#### G-Protein Coupled Receptors
The general format is that a GPCR has an alpha subunit directly attached, which is in turn attached to beta and gamma subunits bound to the cell membrane's internal surface. At rest, GDP is bound to the alpha subunit, but activation of the GPCR allows for conversion to GTP, which allows dissociation of the alpha subunit for further signalling, although it still remains bound to the membrane. GPCRs are inherently **metabotropic**. 

There are two major GPCR pathways: 
   1. cAMP Pathway: The activated alpha subunit activates **andenylyl cyclase**, which converts ATP into cAMP. cAMP is a **second messenger** that can regulate activity such as sympathetic output. Notably, it activates **protein kinase A**, 
   2. Phosphotidylinositol: When the receptor is activated by a specific molecule, a conformational change occurs, allowing the GPCR to act as a guanine nucleotide exchange factor and convert the GDP to GTP on the nearby G-protein. This then allows the alpha subunit to activate PLC, which converts membrane-bound **PIP<sub>2</sub>** to **IP<sub>3</sub>** and **Diaglycerol**. The Diaglycerol partially activates **Protein  Kinase C (PKC)**, and IP<sub>3</sub> triggers the release of calcium from the smooth ER, which fully activates PKC. This PKC can then go on to perform myriad tasks (e.g. opening TRPV1 channels in BK signalling). 

<img src = "https://github.com/Delequesce/ext-memory/blob/master/Images/PLCSignalling.jpg" alt = "PLC Signalling" width = "700">

#### Gap Junctions
Gap junctions are formed through a cylindrical arrangement of 12 **connexin** monomers (6 per side) to make a **connexon**, and can dilate or constrict to open or close. They generally remain open however, which allows free flow of ions and other molecules between neighboring cells. They are found throughout cardiac myocytes. 

#### Voltage Sensitive Channels
In a voltage sensitive channel such as a fast sodium or potassium channel, the channel is composed of 4, 6 pass transmembrane segments that arrange in a circle to form a pore. One of the alpha helices in sensitive to a particular change in the voltage, which results in a conformational change of that transmembrane segment. When all 4 of the segments have undergone the appropriate conformational change, the channel will be fully open and permit movement of ions through it. The movement of ions is regulated via normal mechanisms as talked about elsewhere (selectivity filter). 

<img src = "https://github.com/Delequesce/ext-memory/blob/master/Images/SodiumChannel.jpg" alt = "Sodium Channel" width = "600">

#### Regulation

Antagonist molecules may impede normal channel function either through **competitive** or **non-competitive** binding.
* Competitive: Antagonist binds to same site as agonist, blocking binding and normal function.
* Non-competitive: Antagosist binds to an alternate site and regulates through **allosteric regulation**. Non-competitive antagonists can also technically bind to the active site, but act to reduce the maximum response of the channel rather than just inhibit it (meaning no amount of agonist can counter the effect of a non-competitive antagonist). 

## Cytoskeleton

### Actin
Actin exists in either a monomeric globular form (G-Actin) or a filamentous form (F-actin). F-actin is composed of these G-actin subunits in a helical shape. The arrangement of subunits gives it a plus and minus end, which determines how it binds (like to myosin heads for example). Actin monomers add to form an initial nucleus, with additional monomers adding to both ends to form a long strand. The elongation of these strands are limited by the nucleation process. Association and dissociation follows normal rate kinetics, with the free concentration of nearby actin monomers determining the on rate. At the **critical concentration**, the on rate equals the off rate and actin length is dynamically stable. Growth normally occurs more at the (+) end than the (-) due to the presence of a **capping protein** on the (-) end. At lower concentration, subunits will add to the positive end and leave the negative end, resulting in **treadmilling**. 

**Profilin** and **Thymosin** are important molecules involved in actin filament assembly. At rest, most G-actin is bound to thymosin (preventing activity), and profilin is bound to $PIP_2$ on the cell membrane. An extracellular signal will release profilin, which displaces thymosin and ferries G-actin to add to (+) end of F-actin. Profilin then dissociates binds newly released GDP G-actin to phosphorylate it and transfer it to actin. 

**Arp 2/3** is a dimeric protein that mimics the positive end of an actin filament, allowing new actin filaments to grow from it (unidirectional), thereby bypassing the nucleation step. Arp 2/3 can bind to other actin filaments to create branching structures. 

#### Fun Facts
* Phalloidin is a toxin from the Death Cap Mushroom that stabilizes actin polymers in their filament state, which is deadly after a few days.  
* Actin forms the basis of nerve growth cone **filopodia** that branch out to reattach growing nerves to other cells. 

### Myosin
Myosin is a motor protein that consists of a heavy chain (ATP binding) and a light chain (calcium binding, regulatory). The most common form of myosin in skeletal muscle is myosin II. This form consists of two myosin molecules wrapped around each other to form a two-headed thick filament. Many of these thick filaments can then wrap around one another to form long, double ended fibers with many heads. 

#### Fun Facts
* Myosin also forms the cleavage furrow of dividing cells.

### Intermediate Filaments
Helical monomers are coiled into dimers, which are then staggered to form tetramers. These long staggered chains are then wrapped around to form a rope-like structure that is extremely strong. They deform more readily than actin filaments, but have a much larger peak stress and resist deformation after a certain amount of stress is applied. 

<img src = "https://github.com/Delequesce/ext-memory/blob/master/Images/FilamentStressStrain.png" alt = "Filament Stress Strain" width = "300">

### Integrins
Transmembrane proteins with an alpha and beta subunit. They have short cytoplasmic tails that bind to the cytoskeleton (focal adhesion, hemidesmosome) and long external portions that attach to the ECM. They experience **outside-in signalling**, which makes them function much like a normal transmembrane receptor. 

### Cell Junctions

* Adherens Junctions: Links between cells that connect the actin cytoskeleton
* Desmosomes: Links between cells that connect the intermediate filament cytoskeleton.
* Tight Junctions: Seals gap between cells to prevent transport of molecules across it. They are composed of multi-pass **claudins** and **occludins** that interact across the membrane to create a tight seal. 
* Focal Adhesions: Anchors cell to ECM using actin.
* Hemidesmosomes: Anchors cell to ECM using intermediate filaments. 
