## Audio Data in PROGMEM

The only way for microcontrollers to store bigger audio samples is to move them into __flash program memory__. On an ESP32 this is achieved by declaring an __array as const_. So the code will look as follows:

```
// const data will be stored in PROGMEM
const static float audio[] = {1.0,0,....};
maxiSample beats;

void setup() {
   beats.setSample(audio);
...
}
```

## WAV Examples
The audio wav files that have been used in the [examples](https://github.com/pschatzmann/arduino-audio-tools/tree/main/examples/examples-maximilian) can be found [here](https://github.com/pschatzmann/Maximilian/tree/master/doc/resources)

## Conversion into Header Files

I was using a simple [Python Script](https://github.com/pschatzmann/Maximilian/blob/master/doc/resources/Wav2H.ipynb) to generate the C Header files. The result has been stored in the [src/audio directory](https://github.com/pschatzmann/Maximilian/tree/master/src/audio)

This approach is e.g. used in the [following example](https://github.com/pschatzmann/Maximilian/blob/master/src/maximilian_types.h).