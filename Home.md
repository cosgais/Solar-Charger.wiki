# Welcome to the Solar-Charger wiki!
<h2>Problem Statement</h2>


In power electronics class (ENGR 460) we were given a cheap 18V 2.5W solar panel purchased by our professor Dr. Rob Frohne. We were tasked with the goal of extracting maximum power from the solar panel in order to create a 5V phone charger. This was meant to supplement our understanding of the uses of DC-DC Buck/Boost converters.

<p align="center">
<img src="images/solar.jpg" width="400" />
</p>

<h2>Extracting Maximum Power</h2>
It is well known that in order to extract maximum power from a source the impedance of the source and load must be matched. Unfortunately, the I-V characteristics of a solar panel is not so straight forward (shown below). In order to extract the most power the general solution is to use a DC-DC converter which acts as a DC "transformer". Delving a little bit into transformer theory, a transformer   

<p align="center">
<img src="images/IV.gif" width="450" align="center"> 
</p>
