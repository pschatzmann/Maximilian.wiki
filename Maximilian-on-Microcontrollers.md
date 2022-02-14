## Limited RAM
Microcontrollers usually have only a __limited amount of RAM__. The initial implementation of Maximilian was using an array of doubles to represent the audio data. I extended the logic a bit so that the framwork uses maxi_float_t and it is up to you to choose which typedef is relevant for your. On Arduino we use typedef float maxi_float_t! 

This definition can be found in the new maximilian_types.h file.

## Files

The second source of troubles is the use of files. For the examples I was using an ESP32 and here things are as follows:
- You need to initialize and mount the SD drive.
- After that you can process the files under the mount point (which is /sdcard by default)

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
```





