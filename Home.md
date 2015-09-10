Welcome to the AudioLab wiki!


Project Index


1. AudioSynth: Virtual Analog Music Synthesizer for iPad
This project contains a set of C++ audio algorithms performing basic wave synthesis, envelope generators, filtering, delay and distortion effects. These classes along with other core audio data represents the Model of the application accessible via an user custom data struct and wrapped with an AudioController. Modular programming is applied to some GUI element using core graphics to develop customised controls. Python and matlab test prototypes for some algorithms are found within the prototype space.

![Virtual Analog Music Synthesizer](https://github.com/nessBautista/AudioLab/blob/master/prototypes/images/AudioSynth.png)



2. Digital Waveguide 
Here’s an implementation of Digital Waveguide algorithm (Julius O. Smith, CCRMA, 1992) into iOS. The algorithm was added to a C++ structure and wrapped with an AudioController using Core Audio. A basic delay and distortion effects have been added along with a user interface. The algorithm is completely functional and settings such as delay line length, plucks or amplitude can be change on the fly. The performance needs to be improved before making it polyphonic and a stage of fractional delay needs to be implemented to improve frequency accuracy. 

![iOS Digital Waveguide GUI](https://github.com/nessBautista/AudioLab/blob/master/prototypes/images/iOSDigitalWaveguide.png)
