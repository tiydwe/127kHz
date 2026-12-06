---
title: "127kHz"
github: "https://github.com/tiydwe/127kHz"
description: "Reciever to recieve 127kHz waves"
created_at: "2026-12-05"
total_time: "2h 50m"
---


# 2026-12-05: Began designing amplifier circuit
**Total time spent: 1.5h**

## What I want to build
![an amazing diagram by a super talented artist](images/2026-12-05_awesome-diagram.png)
As you can see in this *amazing* diagram, I basically want to be able to recieve a 127kHz signal from another transmitter 15 meters away. It's should be pretty straightforward (hopefully). The main challange will be amplifying the noise and trying to amplify a usable signal that can transmit information.



## What I did
![two circuits in LTspice](images/2026-12-05_two-simulations.png)
I origionally was thinking of using op amps because they are cool and usually pretty good. I searched something up called a "Inverting Band Pass Filter Circuit" which uses an op amp to get a band pass and amplify. I tried simulating it in LTspice and I just couldn't seem to get the bandpass to work (it would still pass lots of noise). Then I just decided to go with the good old fashioned RC low/high pass filters with op amp buffer stages/amplifiers in between. It was much simpler and worked fine.

I don't know why the op amp circuit didn't work but I'm not great at op-amps, so I think I'll just use the more basic circuit that at least I can understand. I still need to tune the band pass circuit a bit because it still isn't great at rejecting noise.

## Lapse link(s)
https://lapse.hackclub.com/timelapse/HEVX1EjQjT2h



# 2026-12-06: Added LC tank to amplifier circuit
**Total time spent: 1h 20m**

## What I did
![a circuit in LTspice](images/2026-12-06_lc-tank.png)
I realized that one really good way to select one frequency is using a LC tank. I changed the circuit to first amplify the signal and then pass that into an LC tank with weak capacitive coupling. Then an op amp buffer passes that signal into a low pass filter to filter out any random high frequency noise (around >300kHz). Finally, the signal is amplified once more to get a clean signal. The other advantage is it is much easier to tune the frequency by simply changing hte capacitance value in the LC tank.

Here's the input signal I used to test it, it's pretty noisy you can barely make out the amplitude modulation:
![very noisy signal](images/2026-12-05_input-signal.png)
Zoom in more (if you lock closely you can see the 127kHz signal, its pretty wide compared to the noise):
![very very noisy signal](images/2026-12-06_input-zoom-in.png)

And here's the output signal! It's so much more clean:
![clean output signal](images/2026-12-06_output.png)

You can acutally see the amplitude modulation (red is the amplitude it is supposed to be). The narrower wave is the 127kHz carrier wave.
## Lapse link(s)
https://lapse.hackclub.com/timelapse/OGeWfE_hQ5Wl