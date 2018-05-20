## Muscle Physiology
Skeletal muscle is composed of separate **muscle bundles**, which are separated from one another by connective fascial tissue. Within these muscle bundles are individual **muscle fascicles**, which are also individually wrapped in fascia (hence the name). Each fascicle is composed of a large number of **muscle fibers**, which are also known as **muscle cells**. Each muscle cell is composed of many **myofibrils**, which consist of many **sarcomeres** in series and **myofilaments** in parallel. The basic structure of a sarcomere consists of **thick filaments** with myosin heads sticking up at either end, with an actin cytoskeletal **thin filament** structure surrounding it. These actin filaments are attached at one end to what is known as the **Z-disk**.  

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
The Hill model can be used to simplify muscle action to a few major components. At one end, there is a spring that models the tendon, which is connected in series to a parallel arrangement of a parallel elastic element (PEE) that represents muscle passive stiffness, and a series elastic element (SEE) that represents active muscle stiffness. In series with the SEE is the contractile element (CE) which represents the force generating component of muscle. The angle between the tendon and the muscle belly is called the **pennation angle**. 

![Hill Model](https://github.com/Delequesce/ext-memory/blob/master/Images/HillModel.jpg)

#### Pennation Angle
Muscle fibers are not always arranged in parallel along the contracting length of the muscle, but rather can be placed at angles to the main tendon. This allows for much shorter muscle fibers that apply force not only in the direction of force generation, but also outward. Because some of the force is wasted, muscles with high pennation angles often have lower peak forces, but the shorter length of each fiber allows the muscle to maintain its length better over a high range of motion. This prevents the drop in force that occurs when a muscle is contracted or extended too much. Because sarcomeres in series are contracting at the same rate, longer muscle fibers have higher absolute contraction velocities, which allows them to generate more instantaneous force at the cost of having limited force production outside of its optimum range. An example of such a muscle would be the gastrocnemius muscle, which produces huge bursts of force over a small ROM. 