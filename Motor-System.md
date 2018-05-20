## Muscle Physiology
The skeletal muscle bundle is wrapped by connective fascial tissue (**epimysium**). Within these muscle bundles are individual **muscle fascicles**, which are also individually wrapped in fascia (**perimysium**). Each fascicle is composed of a large number of **muscle fibers**, which are also known as **muscle cells**. Each of these is wrapped in **endomysium**. Each muscle cell is composed of many **myofibrils**, which consist of many **sarcomeres** in series and **myofilaments** in parallel. The basic structure of a sarcomere consists of **thick filaments** with myosin heads sticking up at either end, with an actin cytoskeletal **thin filament** structure surrounding it. These actin filaments are attached at one end to what is known as the **Z-disk**.  

![Sarcomere](https://github.com/Delequesce/ext-memory/blob/master/Images/Sarcomere.gif)

There are several bands within the sarcomere
1. A-band: Region where the thick filaments are present.
2. I-band: Z-disk crossing regions of primarily thin filaments
3. H-zone: Middle region where there are no myosin heads present and no new force is generated across. 

## Types of Muscle

1. Skeletal: Striated, components can slide relative to one another. Multinucleic. 
2. Cardiac: Interconnected muscle that works in a more synchronous fashion. 
3. Smooth: Individual muscle cells, but they are not aligned like in skeletal muscle. They are intertwined to form more of a mesh that surrounds the viscera. 

## The Full Cycle

#### Motor units 

Generally, a muscle that has to produce a large amount of force and power will have a smaller ratio of motor units to muscle fibers, meaning that each motor unit is able to produce a large amount of force. In muscle which require more fine control, the ratio is much higher (closer to 1). The inverse of this ratio is known as the **innervation number**. 

#### Neural Action Potential
Motor units in the spinal cord run through motor nerves to synapse on individual muscle fibers at various locations denoted **Neuromuscular Junctions (NMJs)**, with many muscle fibers sharing a common presynaptic motor neuron. The region of the muscle fiber at the NMJ is called the **motor end-plate**. When a neural action potential reaches the synaptic terminal, **Acetylcholine (ACh)** is released onto the motor end plate, which opens calcium channels and triggers a motor action potential. At these sites, a single action potential can produce a huge depolarization of the muscle due to the large amount of neurotransmitters, binding sites, and channels at the NMJ. The neural action potential generally has a time-course of around 1ms. 

#### Motor Action Potential
This motor action potential (MAP) moves along the muscle membrane and down into **T-tubules** which are bordered on either side by sections of **sarcoplasmic reticulum**. As the depolarization wave spreads down the tubules, calcium channels on the sarcoplasmic reticular membrane open, which floods the cell with calcium. This calcium is necessary to bind to **troponin**, which is bound to **tropomyosin**. At rest, tropomyosin weaves around the actin in the sarcomere, blocking the myosin head binding sites. When calcium binds to troponin, it relieves this block, allowing for cross-bridge cycling to occur. The motor action potential generally has a time-course of around 3-40ms (5-10ms). The calcium wave has a much longer time-course of around 100ms. 

#### Cross-bridge Cycling

![Cross Bridge Cycling](https://github.com/Delequesce/ext-memory/blob/master/Images/Cross-Bridge-Cycling.jpg)

At rest (no ATP), myosin is bound to actin (weakly because no calcium yet). ATP binding allows for the myosin head to be released, which results in ATP hydrolysis and the *cocking* of the myosin head. With ATP gone, the head weakly reattaches to the actin, forming the *ready state*. When calcium comes along, this allows for strong attachment and initiation of the *power stroke*. After completion of the contraction, ADP leaves and the cycle is repeated. 

#### Fiber Types and Recruitment Order
1. Slow Twitch: Force comes on slowly and is on for longer (150-250ms). Even at low frequencies, there is a high accumulation of force due to overlap of the contraction waves. They contain high amounts of mitochondria, which allows them to regenerate energy very quickly. 
2. Fast Twitch: Force comes on and off very quickly (80-100ms). 
   1. Fatigable: High ATP-ase activity but low mitochondrial activity
   2. Fatigue-Resistance: High ATP-ase and mitochondrial density, allowing them to release energy quickly while also regenerating it at a high rate. 

Slow twitch motor units are recruited before fast twitch motor units, and the firing frequency of a single motor unit will usually ramp up to increase the force output before resorting to recruiting a new motor unit. This means that motor units are generally all firing at different rates (up to about 20Hz). The reason for this recruitment order (also known as the **Henneman Size Principle**) is that motor unit cell bodies for slow twitch fibers are smaller and thus have a higher membrane resistance. This means that incoming spinal interneuron signals will cause a large voltage change across this membrane, which results in a lower activation threshold. Larger motor units integrate a much larger region and have a lower membrane resistance, and thus require a larger drive. 

### Muscle Modelling
The Hill model can be used to simplify muscle action to a few major components. At one end, there is a spring that models the tendon, which is connected in series to a parallel arrangement of a parallel elastic element (PEE) that represents muscle passive stiffness, and a series elastic element (SEE) that represents active muscle stiffness. In series with the SEE is the contractile element (CE) which represents the force generating component of muscle. The angle between the tendon and the muscle belly is called the **pennation angle**. The series elastic element is often ignored (assume that the muscle is a perfect cable and has no visco-elastic properties). 

![Hill Model](https://github.com/Delequesce/ext-memory/blob/master/Images/HillModel.jpg)

#### Pennation Angle
Muscle fibers are not always arranged in parallel along the contracting length of the muscle, but rather can be placed at angles to the main tendon. This allows for much shorter muscle fibers that apply force not only in the direction of force generation, but also outward. The packing of a larger number of muscle fibers into a smaller volume of muscle allows for higher peak forces, but also an increased cross-sectional area due to the bulging out of muscles as muscle contraction occurs and pennation angle increases. Muscle force generation increases in parallel, which is why this architecture is very strong and found in muscles like the rectus femoris. It also has a much better strength to size ratio, which is why muscles like the deltoid and TA are also pennate. 

Generally, pennation limits the range of motion of the muscle, as when a fiber contracts with a certain force, all of its sarcomeres in series must contract equally (Force is equal in series). This means that parallel fibers have very high absolute muscle length changes for given changes in sarcomere lengths. In other words, the sarcomere lengths (and thus the force of the muscle) don't change as much over a larger range of motion for parallel muscles. This is useful for muscles like the sartorius, which is the longest muscle in the body and thus must be able to generate force (albeit a small amount) over a large ROM. Additionally, as a pennate muscle contracts, the pennation angle increases, causing the force to drop off very quickly as the range of motion changes. 

The **architectural gear ratio** (ratio of total muscle contraction velocity to individual fiber contraction velocity) is basically 1 for parallel muscles, but is higher for pennate muscles. This is counter-intuitive, as placing fibers at a higher angle should cause the muscle to shorten less quickly than each individual sarcomere. However, because the connective tissue (**aponeurosis**) resists inward motion and the muscle can only move in one direction, the shortening fibers simply swivel about their insertion point, which necessarily causes the muscle the shorten at a faster velocity. This rotational property of pennate muscle completely counters the expected low AGR. 

Resistance training has been shown to increase pennation angle, resulting in larger and stronger muscles. 

#### Force Velocity Curve

The force velocity curve can be understood in terms of the myosin heads trying to latch onto the actin filaments as they move past. If they are moving too quickly, not all of the heads will be able to hold on to it and force production will decrease. Similarly, when moving eccentrically, a high velocity will produce large amounts of tension in the bound myosin heads which will not be ratcheting but rather just holding on. 

#### Tendon Dynamics

Up to and at its nominal, resting length (where active strength of the muscle is maximized), the tendon acts like a perfect cable, transmitting 100% of the force generated by the muscle to the bones. However, past this point, there is an exponential increase in tendon tension as it is stretched more and more. This contributes to the increase in strength at long muscle lengths; the tendon acts like a passive tension device that can produce high amounts of force. This is shown in the right-hand side of the combined active-passive length-tension curve. 

### Full Dynamic System

CNS drive produces muscle force that is summed along with gravitational, inertial (e.g. thigh moving forward causes shank to swing backwards), and passive joint elements to produce a total joint moment, which, taking into account the influence of these moments and motions on the environment (**forward kinematics**) can be multiplied by the inverse moment of inertia (to get joint acceleration) and integrated to get the joint angles at any given time. This information is then fed back to calculate the **inverse kinematics** through input to the GTO, muscle spindle, and other sensory units. This information is ultimately fed back into the CNS to modulate neural drive. 

Other considerations include the rotation of the joint center as the limb rotates (imperfect rotational axes), Coriolis 
 effects, bi-articulate muscles, changing pennation angles, etc. 

In modelling, simplifications can be made such as massless muscles modeled as linear actuators, eliminating very small effects such as those mentioned above, and implementing range of motion constraints through artificial boundaries. 

[[Reflexes and Feedback Control | Reflexes and Feedback Control]]