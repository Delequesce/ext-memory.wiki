## Basics

Kirchhoff's Current Law: Sum of currents at a node is 0.  
Kirchoff's Voltage Law: Sum of voltages about a loop is 0. 

## DSP

[Very Good Resource](http://www.dspguide.com/pdfbook.htm)

The cutoff frequency of a filter depends on the radial distance between a pole and the origin. Any poles placed along a circle at a certain radius away from the center of the real-imaginary axis will produce the same cutoff frequency. Increasing the cutoff frequency means moving the poles further away from the origin. 

Moving poles closer to the imaginary axis causes the impact of that pole on any given frequency to increase. Thus, the frequency response will spike more at the cutoff frequency, with the amplitude spiking towards infinite if the pole is placed directly on the y-axis. This is why the region of convergence does not allow for poles in the right hand side of the plane or on the y-axis. 

![Pole Effects](https://github.com/Delequesce/ext-memory/blob/master/Images/PoleEffects.png)

#### Total System Response

Finding the Total System Response (TSR) involves finding the **Zero Input Response (ZIR)** and the **Zero State Response (ZSR)**. First, you use [Kirchoff's Current Law](#basics) to find the output voltage V<sub>0</sub> with respect to the input source. Then, you can solve for the ZSR and ZIR by solving the differential equation for either V<sub>s</sub> = 0 (ZIR) or V<sub>s</sub> = V<sub>s</sub> (ZIR) where V<sub>0</sub>(0) = 0. 

#### Filters

Bessel Filters: Maximize linearity of the phase delay of the system, which helps best preserve the shape of the time domain data and minimize ringing artifacts. 

Gaussian Filters: These filters have zero overshoot in their step response, which makes them slightly more ideal than Bessel filters for preserving time domain data. They have the impulse response: $h(t) = \frac{1}{\sigma \sqrt{2\pi}}e^{\frac{t^2}{2\sigma^2}}$, which is just a Gaussian Function. These are considered the optimal time-domain filters, and using them to filter data is known as the **Weierstrass Transform**. 

#### Phase and Group Delay

Phase delay represents the delay of individual frequencies within a signal, whereas the group delay represents the delay of the main envelope. Thus, a filter with zero group delay but a high phase delay at a particular frequency would keep the envelopes of the functions lined up, but would shift the individual components within the envelope. 

A linear phase preserves the structure of the signal by shifting every frequency component by the same absolute time amount (group delay is constant), which means shifting each frequency by a linearly higher fraction of its period (linear phase delay). 

[Further Explanation](http://dspillustrations.com/pages/posts/misc/group-delay-and-phase-delay-example.html)

### Sensors/Transducers

#### Force Sensors
6-axis force transducers are often composed of a wheel like structure with several bars/spokes, that are joined together at either end by strain gauges to form a cylindrical structure. When a moment is applied to the device, these sensors bend and twist, changing their resistances. This information is then fed into a processing circuit in the center of the device to produce a moment output. 

Capacitive force sensors can also be created with metal plates that move in relation to one another to change the current generated across it by an applied AC voltage source. 

* [[Temperature Sensors | Temperature Sensors]] 
* [[Chemical Sensors | Chemical Sensors]]