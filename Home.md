Welcome to the AudioLab wiki!


Project Index


1) AudioSynth: Virtual Analog Music Synthesizer for iPad
This project contains a set of C++ audio algorithms performing basic wave synthesis, envelope generators, filtering, delay and distortion effects. These classes along with other core audio data represents the Model of the application accessible via an user custom data struct and wrapped with an AudioController. Modular programming is applied to some GUI element using core graphics to develop customised controls. Python and matlab test prototypes for some algorithms are found within the prototype space.

![Virtual Analog Music Synthesizer](https://github.com/nessBautista/AudioLab/blob/master/prototypes/images/AudioSynth.png)



2) iOSDigitalWaveguide: This is an implementation of Digital Waveguide algorithm (Julius O. Smith, CCRMA, 1992) into iOS. The algorithm was added to a C++ structure and wrapped with an AudioController using Core Audio. A basic delay and distortion effects have been added along with a user interface for performance test. The algorithm is completely functional and settings such as delay line length, plucks or amplitude can be change on the fly. The performance needs to be improved before making it polyphonic and a stage of fractional delay needs to be implemented to improve frequency accuracy. 

![iOS Digital Waveguide GUI](https://github.com/nessBautista/AudioLab/blob/master/prototypes/images/iOSDigitalWaveguide.png)



3) VoiceStreamRingMod: Live Audio Streaming with Ring Modulation
                    [Headphones needed]
This is a a Core Audio setup  for live streaming, but instead using an Audio Graph to add a processing stage with Audio Units, we have taken the audio render function to apply dsp directly. This just establish a framework to work with live audio effects, ring modulation is used to test the processing stage. Fast dsp code is needed otherwise the thread can’t finish audio render operations. Graphic interface is made of a main keyboard controlling the  frequency of the ring modulation. An audio track shows the live audio stream input. As the Audio thread can’t be control there’s the need of transmitting Audio Data through a ring buffer from the audio callback in the audio controller to the audio track in the GUI. Core graphics takes over the responsibility for the data plot, but with more audio tracks working at the GUI, there is the need of using GCD to boost performance.

![Voice Stream GUI](https://github.com/nessBautista/AudioLab/blob/master/prototypes/images/VoiceStream.png)