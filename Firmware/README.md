## Files

```
platformio.ini        board, QNEthernet dependency
src/radar_config.h    pins, sample rate, window, detector and network settings
src/radar_types.h     packet header
src/adc_acquire.*     ADC + timer + DMA
src/bandpass.*        Butterworth band-pass (high-pass + low-pass biquad cascades), runtime-adjustable edges
src/fft_process.*     band-pass, DC removal, window, real FFT
src/bullet_detect.*   spectrum detector (search / track, peak interpolation)
src/transport.*       packet ring, non-blocking TCP client (Ethernet) and USB serial output, text commands/replies
src/arm_control.*     arm state, 10 s timer, radar enable pin
src/command.*         text commands (arm, disarm, status, stream usb ...)
src/main.cpp          setup / loop / status line
tools/receiver_plot.py   PC listener + live plots (with zoom) + bullet log + waveform recorder
tools/showcase.py        showcase mode: web server, shot detection, simulator (used by receiver_plot.py --showcase)
tools/showcase.html      showcase page (HTML/CSS/JS in one file, no internet needed)
```
