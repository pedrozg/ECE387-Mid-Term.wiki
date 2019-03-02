Welcome to the ECE387-Mid-Term wiki!


**Component**

Jump wire*n
LED light *2 
Sound sensor module*1
Transistor 2n2222 *1
Speaker *1 
Arduino Mega*1



**My idea**

    I overestimate the complexity of Microphone sensor in the beginning. It won't take much time to make the sensor function.  So the real problem I'm facing is how can the microphone sensor applied to our life and solving the problem?Sound level meter ? That seems not gonna solve any problem, so I decided to build a object playing audio when it detect the sound, like the Alarm system. I don't have SD card and SD card reader, So I use flash memory to store the audio. 


**Basic function of the sensor**

       When sensor detect any sound beyond certain level, the light will turn on.

 **Additional Function**

       When the sound is detected, continuously play a short audio.


**How does it work?**

       The basic part need no more explanation. About the audio part, I don't have any SD card reader and SD card , so I decided to store those audio on the Arduino. I encode a .mp3 file into many signal and store then in a array, and "play" those signal through Arduino and output to speaker.

**Total cost?**

       Arduino Mega about $32
       LED/Wire/Transistor 2n2222（miscellaneous） about $5
       speaker $5
       sound sensor  $10


      _Total 52_

**Library Used**

     PCM
     More detail about library, I will put them in the power point.

**Youtube**
  https://youtu.be/3gJulzawvmI      