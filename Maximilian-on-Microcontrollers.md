## Changes to the Original Code

Microcontrollers usually have only a __limited amount of RAM__. The initial implementation of Maximilian was using an array of doubles to represent the audio data. I extended the logic a bit so that the framwork uses ```maxi_float_t``` and it is up to you to choose which typedef is relevant for your. On Arduino we use ```typedef float maxi_float_t;```! 

This definition can be found in the new maximilian_types.h file.

The audio samples were also stored in a std::vector. The disadvantage of this is that it is not possible to use samples stored in program memory. I therefore added a small custom vector implementation (maxi_vector) that accepts the assignment of a const array of floats - w/o additional memory allocations.

## Output of Audio

We use the [Arduino Audio Tools](https://github.com/pschatzmann/arduino-audio-tools) Library to output the sound. First you need to select the Audio Sink which you assign the the Maximilian class. In the example below we use ```AudioKitStream``` as output:

```
#include "AudioTools.h"
#include "AudioLibs/MaximilianDSP.h"
#include "AudioLibs/AudioKit.h"

// Define Arduino output
AudioKitStream out;
Maximilian maximilian(out);
```

The audio is defined - as usual - in the play method:
```
void play(double *output) {
    output[0]=mySine.sinewave(440);
    output[1]=output[0];
}
```


Finally we need to implement the Arduino Loop. Here we just call  copy();
```
// Arduino loop
void loop() {
    maximilian.copy();
}
```




## Files

The potential source of troubles is the use of files. For the examples I was using an ESP32 with a MMC SD drive and here things are as follows:
- You need to initialize and mount the SD drive.
- After that you can process the files under the mount point (which is /sdcard by default)
- Of cause you need to make sure that the indicated files are available on your SD drive, before you execute the sketch.

```
#include <FS.h>
#include <SD_MMC.h>

maxiSample beats; 

void setup() {
...
    // setup SD to allow file operations
    if(!SD_MMC.begin()){
        Serial.println("Card Mount Failed");
        return;
    }

    //load in your samples: beat2.wav is too big - but snare.wav will work
    //beats.load("/sdcard/Maximilian/beat2.wav");
    beats.load("/sdcard/Maximilian/snare.wav");
...
}
```
Please note that the system is allocating an array of floats when the data is loaded. So the file size that can be processed is __very limited__! 








