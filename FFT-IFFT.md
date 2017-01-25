# Theory


# Octave Code

This code create sample data and plot the signal and its fft.
FFT

```
N=255;
f1=800;
f2=3200;
fo=10000;
for i=1:1:N
x(i)=1000*cos(2*pi*f1*i/fo)+1000*cos(2*pi*f2*i/fo);
end
plot(x);
X=abs(fft(x));
figure;
kor=(1:N)*fo/N;
plot(kor,X);
```

**Output from octave**



# Performance of implementation

### Arduino Nano
* fft 16 points: 2 ms
* fft 32 points: 6 ms
* fft 64 points: 16 ms

## Arduino Due
* fft 64 points: 2 ms
* fft 128 points: 6 ms
* fft 256 points: 10 ms
