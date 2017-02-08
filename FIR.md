## Theory

[detailed info](https://en.wikipedia.org/wiki/Finite_impulse_response)

## Arduino example
FIR is filter structure which keep delays and coeficient of filter. filtFIR function require 2 arguments.
data 
data lenght
Do not forget to add `#include "simpleDSP_fir.h"`


```
  init(&fir1, 46, coef);
  Serial.print("Initiliaze finished");
  

  for(int i = 0; i<255; i++)
  {
    startTime = millis();
    float a ;
    a = filt(&fir1,input[i]); 
    calcTime = millis()-startTime;
    Serial.println("%f",a);
    Serial.print("Total calculation time: ");
    Serial.println(calcTime);
  }
```
## Performance of implementation

### Arduino Nano
* fir filter 10 coeficients: 190 us
* fir filter 23 coeficients: 453 us
* fir filter 46 coeficients: 900 us

for 10 coeficients implementation max frequency 5khz

## Octave Code

filter design

output of fir functions can be used as filter coeficients

[resource](https://octave.sourceforge.io/signal/function/fir1.html)

Examples:

```
 freqz (fir1 (40, 0.3));
 freqz (fir1 (15, [0.2, 0.5], "stop"));  # note the zero-crossing at 0.1
 freqz (fir1 (15, [0.2, 0.5], "stop", "noscale"));
```
filter frequency response

![function reference fir1](https://cloud.githubusercontent.com/assets/13440502/22388029/20f5a6fc-e4e7-11e6-99ed-885fe116be1d.png)


**Output from octave**

input

![inputa](https://cloud.githubusercontent.com/assets/13440502/22374756/305a1d4e-e4b0-11e6-821a-9213b4f8a136.png)

input FFT

![inputf](https://cloud.githubusercontent.com/assets/13440502/22374762/3abf9eee-e4b0-11e6-8e26-c0758e6c13a3.png)

output 

![output](https://cloud.githubusercontent.com/assets/13440502/22374514/24a63a88-e4af-11e6-8bd8-b7fa703bd459.png)

output signal fft

![outputf](https://cloud.githubusercontent.com/assets/13440502/22374645/b0cbd266-e4af-11e6-9266-32aafec12986.png)


