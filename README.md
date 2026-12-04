# Radar Chronograph

This repository holds the code for the Radar Chronograph and links to the board and manual repositories.

In Firmware folder:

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

Options:

```
python tools/receiver_plot.py --history-ms 2        # starting window; 2-5 ms shows individual cycles, 250 (default) shows a whole burst
python tools/receiver_plot.py --buffer-ms 5000      # how much waveform is kept for zooming out / panning (default 2000)
python tools/receiver_plot.py --record run1.npz     # save raw A10 samples + flags when the stream ends, for offline analysis
python tools/receiver_plot.py --save frame.png --save-after 60   # headless: save one frame after 60 packets
```

