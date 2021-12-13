Welcome to the ECE3400-WIKI wiki!

LAB 2:

Lab 2 was about developing our skills with oscilloscopes, phototransistors, and a 7seg LED display. We built a circuit that used a phototransistor, and powered the transistor via an IR emitting LED. It was difficult building the phototransistor circuit because there was noise (outside light) interferring with our readings. The lab was mostly defined by our 7seg LED. We had to be careful building the circuit because alot of info was implicit, such as the transistor being PNP not NPN, and the pins to the 7seg LED not ordered 1,2..16, but in a random order. We also had trouble putting the resistors in series with the IC- we'd first put it in line with every line with the breadboard, which short circuited the circuit. We also had trouble since our first 7seg was broken, and we hadn't realized it was broken until we redid the circuit 5 times. 

[https://imgur.com/a/Loa3T9u](https://imgur.com/a/Loa3T9u) PHOTO OF CIRCUIT


LAB 3:

Lab 3 involved developing the audio and frequency detecting aspects of our robot. This will prove important during the final demo as it'll help us navigate through the maze and find auditory "treasures". To do this, we used a Matlab and arduino to perform FFTs on an input signals. 

https://imgur.com/a/beiZMSa //UNAMPED CIRCUIT 
//https://imgur.com/a/XhN9KNP SPECTOGRAM

First, we built an umamplified microphone circuit that would take in inputs from ~100-2000hz. This circuit was built using a .22uF capacitor and 4.02k ohm resistor. 


The data read from a 500hz input signal showed a peak at 500hz, meaning the microphone picked up the signal and that we accurately performed an FFT, but there was alot of noise at surrounding signals. To fix unwanted noise showing up in our spectrogram, we built an amplified circuit using an LM358 OPAMP. This circuit greatly magnified the input 500hz signal and effectively killed the noise on the spectrogram

https://imgur.com/a/G5eiNAW // AMPED CIRCUIT 
//https://imgur.com/a/IDR3deM SPECTOGRAM


After that, we built a high pass filter with frequency cutoff at 800hz. To build this, we used the equation fc = 1/(2piRC) and settled on R and C values 220k and 220pF, respectively. We then tested this high pass filter by sweeping frequency values from 100 to 2000hz. Dividing our Y output by X input, we got the H response of our filter. The H response describes the innate frequency response of filter. We expected our H response spectrogram to slowly rise from 200 to 800hz and flatline from there on out. We compared this then to the bode plot from our LTSpice simulation. 

//https://imgur.com/a/kDiDKoQ H response 

In the final part of the lab, we used an arduino FFT library, as opposed to MATLAB, to calculate the FFT of the input signal. Our data was alot trickier to deal with since our values were very low, bordering 0. Our graphs for 500, 700, and 900hz were not great, but then again we did notice slight peaks at those frequencies. 

https://imgur.com/a/Ldie3JB // 500Hz response 

LAB 4

Lab 4 involved finalizing our robot and getting it ready for the final demo. What needed to be added to the robot was an RF communicator, a button/phototransistor circuit to detect the treasure, and an embedded algorithm to navigate through the blocks. 

The algorithm to navigate through the blocks took the most time. Before we could start the algorithm we needed to master the four functions of moving- going forward, turning left, turning right, and turning around. These proved hard because we couldn't use a delay function and because arduino doesn't have a memory feature. Locking the robot in a state that executes each function without a time function was very challenging. We overcame it by using alot of variables gathered from the ultrasonic sensor- long distance, short distance. We triangulated the disance the robot was from the blocks and used that to create 7 different states the robot was in. 




 


