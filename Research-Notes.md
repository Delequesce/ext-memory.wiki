[[To Do List| To Do List]]  
[[Paper Notes  | Paper Notes]]  
[[Nerve Health Paper | Nerve Health Paper Data]]

## Table of Contents
[Vector Steering](#vector-steering)  
[Deconvolution](#deconvolution-experiments)  
[Circuit Design](#circuit-design)  
[Vector Controller](#vector-controller)

## Vector Steering

### 4/24/18:

#### Binning

For synchronous ramps, there were a total of 10 evenly spaced pulse widths from 0 to the target PW. Total ramp time was 8s with a 2s hold at the end. Finding the start and end times just requires looking at the time graph and marking an appropriate start point. The goal is to get the average moment for each "time step" (i.e. where the pulse widths change). 

For sequential ramps, there was a 1s ramp time for each contact with 2s of holding after each ramp. This equals a total time of 8*(1s+2s) = 24s. The goal here is the same. 

#### Analysis
Once the data is obtained. A 3d plot in moment space can be constructed with the moment data plotted through it parametrically. The idea is to see how the end points of these lines differ, as well as observe the overall trajectory of the moment vector. Markers should be placed to indicate transition vertices. 

### 5/24/18:

Testing took place for vector combination starting with the right leg. Unless stated otherwise, the parameters were as follows:

* Current: 0.8mA  
* Ramp Time: 2s  
* Steps in Ramp: Linspace(0, PW, 10)  
* End Hold time: 6s (F and B); 10s (S)
* Stimulator Delay: 10ms

Synchronous case has 2s up and 10s hold for 12s total or 4s up and 8s hold for 12s total.  
Forwards and backward cases have 2s up per contact and 6s hold for 12s total or 4s up per contact and 4s hold for 16s total.   
Hysteresis is 

#### Right Leg

Knee Angle: 132 degrees (48 degrees of flexion)
Ankle Angle: 108 degrees (18 degrees of flexion)

The format is [F7, F2, T8] -> [Ext, Int, Inv, Ev, PF, DF]

##### Plantar Flexion
1. v1: [0, 44, 255] ->  [3.12, 1.83, 4.50, 3.07, 11.76, 5.27]
   * Optimization function actually returned [44, 0, 255] due to being ordered [F2, F7, T8] in model. This issue was corrected in v6
   * 3 trials each for forward, reverse, and synchronous (All trials averaged after binning for final plot, with the exception of Forward Trial 3, which was extremely noisy, potentially due to a motion artifact). 
2. v2: [0, 80, 255] -> [9.22, 1.83, 4.50, 10.44, 11.76, 8.96]
   * Observed inversion from real time plots prompted an increase in F7 within the range of primary eversion. Due to the flip discussed in v1 however, this increase was actually on F2. 
   * 1 trial each for forward, reverse, and synchronous
3. v3: [0, 20, 255] -> [0.00, 1.83, 4.50, 0.03, 11.76, 0.00]
   * Only 1 backward trial was done for some reason, most likely to see if the channel caused plantar flexion at low pulse widths. 
4. v4: [0, 20, 255] -> [0.00, 1.83, 4.50, 0.03, 11.76, 0.00]
   * A 4s ramp time was employed here (and for the remainder of testing) to provide a higher number of points for later analysis. 
   * 1 trial each for forward, reverse, and synchronous.
   * Data looks strange, as there is a large amount of dorsiflexion and eversion despite being mainly a tibial trial. This indicates some kind of reflexive activity, which can be seen at the very beginning of the trials (backward and synch). 
   * Looking at this data also indicates that maybe the total trial time was 14s and not 12s for the synchronous case (4s up, 10s hold). (18s vs 16s for the Forward and Backwards cases). 
5. v5: [0, 120, 255]
   * Even more eversion expected here, although the fib channels are still flipped. 
6. v6: [44, 0, 255] ->  [3.58, 1.83, 4.50, 4.43, 11.76, 0.00]
   * This was done after it was discovered that the channels were flipped. The synchronous case is labeled v6, but it matches the data for the other two from v5. It is unclear then if this was done at the pulse widths for v5 or v1, but I am pretty sure it was v1.  
   * This test was done following the other two motions. 

##### Dorsiflexion
1. v1: [46, 0, 0]
   * This is what was returned from the optimization, although it should be on F2 and not F7. Since this is only a one contact stimulation pattern, only the forward case was done. 
   * This also counts as a low pulse width simulation to test if the tetanic data matches the twitch data (plantar-dorsiflexion switch).


##### Eversion
1. v1: [75, 100, 0]
   * Only the forward case was done since it was discovered here that the contacts were flipped. 
2. v2: [100, 75, 0]
   * One trial each for the 3 cases    

#### Left Leg

Knee Angle: 129 degrees (48 degrees of flexion)
Ankle Angle: 100 degrees (10 degrees of flexion)

The format is [F2, F8, T8] -> [Ext, Int, Inv, Ev, PF, DF]

##### Plantar Flexion
1. v1: [97, 141, 174] -> [8, 8.7, 10.9, 10.7, 13.9, .2]
   * Messed up here so only the forward and backward cases were run.
2. v2: [97, 141, 174] -> [8, 8.7, 10.9, 10.7, 13.9, .2]
   * Same as v1 but done correctly (not sure what issue was). 
   * Two trials each, but the forward and backward cases have second tries that presumably fixed a problem that occurred in the first case. Ignore the other files. 
   * The forward case performs as expected, the reverse case starts to follow the expected path, but the expected inversion on the tibial contact quickly drops, potentially due to fatigue. Weirdly enough, the addition of the fibular contacts accompany a small rise in plantar flexion in addition to the expected eversion. This is most likely due to the steady rise in plantar flexion from the tibial contact masking the dorsiflexing effect of these contacts. For the synchronous case, plantar flexion remains balanced until the inversion 
3. Hyst: [97, 141, 174]
   * Hysteresis curves generated using a 2s ramp this time 
   * 1 trial each except for synch case, which had to be redone (try 2) due to some unknown error.
   * These trials were done at very end

##### Dorsiflexion
1. v1: [0, 240, 30] -> [8.12, 0.35, 0.75, 7.66, 0.16, 8.74]
   * No issues here :)

##### Eversion
1. v1: [125, 150, 30] -> [10.11, 0.34, 0.75, 12.52, 0.16, 2.36]
   * Again no issues, 1 trial each 

##### Low PW Fib 
1. v1: [85, 0, 0]
* A single trial of F2 at low pulse widths was done to check plantar-dorsiflexion switching suggested by twitch data.  
* The data is very messy, but does suggest (along with the Left PF data) that low pulse widths do cause plantar flexion on the fibular channels. 

### Processing
In general, data was binned for each trial before averaging across multiple trials. 

### 7/30/18
To get a better idea of how the input recruitment curves will affect the actual resultant moment vectors, I decided to find pre-saturation cutoff points for each contact in 3d space. This was done by plotting the third derivative of the RCs against each other and finding the peaks (where the graph would start to enter the saturation region, point of maximal acceleration towards a different direction). The lowest PW minimum of the 3 plots was chosen as the cutoff.

Rerun Optimization: 
* Left:
  * PF: PW = [9, 139, 78] -> [4.20, 4.90, 2.90, 5.40, 9.40, 0.10]
* Right:
  * PF: PW = [28, 10, 32] -> [1.10, 0.20, 1.40, 1.40, 4.70, 0.00]

### 8/15/18
IST-04 was tested with 3s ramps, two per contact, with 30 evenly spaced pulse width points and 10s between the end of one ramp and the beginning of the next. The results of each ramp were averaged and plotted in 3D moment space. 

Left:  
Knee: 134  
Ankle: 103  
Right:  
Knee: 137  
Ankle: 105  

## Deconvolution Experiments

### 7/9/18
Left:
Knee angle: 135
Ankle: 105

Notes:
1. Short ramp indicates 1s up 1s down. Normal was set to 3/3. This was only for the first set.
2. Left tetanic overlap was done twice because data on xPC was not saved the first time. 

Right:
Knee angle: 135
Ankle: 101

Notes: 
1. No issues

### Vector Controller
[BNC-2110 Manual](http://www.ni.com/pdf/manuals/372121f.pdf)  
[NI-6251 Manual](http://www.ni.com/pdf/manuals/375213c.pdf)
[Floating Points](http://www.toves.org/books/float/#s2)

## Circuit Design

### 7/3/18
Electronics Part Links:
* [INA 826 Instrumentation Amp](http://www.ti.com/lit/ds/symlink/ina826.pdf)
* [LTC 1440 Comparator](https://github.com/Delequesce/ext-memory/blob/master/Documents/LTC1440.pdf)
* [TLE 2426 Rail Splitter](http://www.ti.com/lit/ds/symlink/tle2426.pdf)
* [Potential Push Putton](https://www.mouser.com/ProductDetail/ALPS/SKHHAKA010?qs=seHrhfPpLDyPUsCTaeDTPQ%3D%3D&gclid=EAIaIQobChMI142Z9pGB3AIVjIbACh3TbAoxEAQYAiABEgKptfD_BwE)
* [LED Green](https://www.mouser.com/ProductDetail/Lumex/SSL-LX20333GD?qs=27ZMVBraLV5y9fdUeD7OLw%3D%3D)
* Gain Resistors should be around 200 ohm for ~250 Gain
* [Capacitor](https://www.mouser.com/ProductDetail/Murata-Electronics/GCM21BR72A104KA37L?qs=sGAEpiMZZMs0AnBnWHyRQL5pa%2fOmIg5ic%2fS0Aajeqas%3d)

Mechanical Design Specs:
* Touchproof Connectors
  * Hole Diameter: 230 mil x 292 mil
  * Top Diameter: 370 mil
  * Plastic Depth: 482 mil  
  * Pair Separation: 3/5"  
* 25 pin D-Connector
  * Screw Hole: #4 
  * Screw Hole Distance: 
  * Cutout Dimensions: 433 mil x 1623 mil  
* Rocker Switch
  * Cutout Dimensions: 15 mm x 21 mm (13 x 18.6)
* Push Button Switch
  * Cutout Dimensions: 6 mm x 6 mm 
* LED
  * Hole Diameter: 

Order of Assembly:
0. Make Cutout for Ground Connection. 
1. Solder Flexible lengths of wire to the ends of the push button (just the two connected terminals) and the LED (order matters). 
2. Carefully apply super glue around the edge of the LED and button inserts to fix to top box.
3. Insert Connectors at all corners (loose)
4.  Solder wires to the board and fix board to connectors.
5. Place remaining connectors and solder once all are affixed.
6. Slide switch into slot (with wires attached) and then solder to board. 
7. Slide D connector into slot and then solder to board. 
8. Solder batter connector to board and then attach to battery. 
9. Screw nuts onto four outer screws about half way and then line the outside of the nuts with a small amount of glue. Close the box and let sit until glue dries. 

## Upper Sciatic Intraoperative

Muscles to Instrument: (Max Isometric Forces)
* Ankle Muscles
  * PL
  * TA
  * MG-1113N (strongest of two gastrocs, lateral is 488N)  
  * Soleus 
* Hamstrings 
  * SM-1030N
  * BF Long-717N
  * Posterior Adductor-440N (ST is only-328N)
  * BF Short-402N
  
