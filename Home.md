# Welcome to the Solar-Charger wiki!
<h2>Introduction</h2>

In power electronics class (ENGR 460) we were given a cheap 18V 2.5W solar panel purchased by our professor Dr. Rob Frohne. We were tasked with the goal of extracting maximum power from the solar panel in order to create a 5V phone charger. This was meant to supplement our understanding of the uses of DC-DC Buck/Boost converters.

<p align="center">
<img src="images/solar.jpg" width="400" />
</p>

<h2>Extracting Maximum Power</h2>
It is well known that in order to extract maximum power from a source the impedance of the source and load must be matched. Unfortunately, the I-V characteristics of a solar panel is not so straight forward (shown below). In order to extract the most power from a solar panel the general solution is to use a DC-DC converter which acts as a DC "transformer". Delving a little bit into transformer theory, current on one side of the transformer and current on the other side is related by what is called the turns ratio. The turns ratio of a transformer is the ratio of turns on the primary side of the transformer NP over the number of turns on the secondary side NS. 

<p align="center">
<img src="images/Turns.svg" width="450" align="center"> 
</p>

AC transformers have very high efficiency since the power on one side of the transformer is equivalent to the other side, ignoring small losses due to heat and other factors. Looking at the IV characteristic of a solar panel one can see that maximum power is extracted only when the current and voltage are at certain values. 

<p align="center">
<img src="images/IV.gif" width="450" align="center"> 
</p>

\(2x+2=0 \int\)