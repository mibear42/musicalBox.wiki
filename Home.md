# MusicalBox Wiki

## Hardware

### Microcontroller

Informations about the microcontroler are on the vendor and sales pages:
* https://shop.pimoroni.com/products/pimoroni-pico-lipo
* https://www.berrybase.de/pimoroni-pico-lipo-16mb

### Adafruit MAX98357 I2S Class-D Mono Amp

Information: [Adafruit MAX98357 I2S Class-D Mono Amp](https://learn.adafruit.com/adafruit-max98357-i2s-class-d-mono-amp)

#### Reducing popping while playing new audio

For the Raspberry PI, it exists an solution to fix the popping: [Pi I2S Tweaks](https://learn.adafruit.com/adafruit-max98357-i2s-class-d-mono-amp/pi-i2s-tweaks)

## Installation

### Firmware

#### MicroPython
Download page: [https://micropython.org/download/PIMORONI_PICOLIPO_16MB](https://micropython.org/download/PIMORONI_PICOLIPO_16MB)

For the playback of sound files additional modules are needed in MicroPython. A simpler approach is to use CircuitPython, it is based on MicroPython and contains the necessary modules without additional installation.

#### CircuitPython

Guide to get started with CircuitPython: [Welcome To CircuitPython](https://learn.adafruit.com/welcome-to-circuitpython)

An overview of the included modules CircuitPython supported on the Pimoroni Pico LiPo (16MB): \
[https://docs.circuitpython.org/en/latest/shared-bindings/support_matrix.html](https://docs.circuitpython.org/en/latest/shared-bindings/support_matrix.html)

Download page: [https://circuitpython.org/board/pimoroni_picolipo_16mb](https://circuitpython.org/board/pimoroni_picolipo_16mb)

## Sound file

    ffmpeg -i d-dur_sonate_schumann_16bit_test.wav -c:a pcm_s16le -ar 16000 d-dur_sonate_schumann_16bit_test_v2.wav

      Traceback (most recent call last):
      File "<stdin>", line 6, in <module>
      ValueError: Data chunk must follow fmt chunk

### links
* audio output
  * https://learn.adafruit.com/circuitpython-essentials/circuitpython-audio-out
  * https://github.com/todbot/circuitpython-tricks#audio-out-using-i2s
  * [Playing sounds from the Raspberry Pi Pico using CircuitPython – a journey of discovery](https://www.recantha.co.uk/blog/?p=20950)
  * https://docs.circuitpython.org/en/latest/shared-bindings/audiocore/index.html#audiocore.WaveFile \
    > class audiocore.WaveFile(file: BinaryIO, buffer: circuitpython_typing.WriteableBuffer)
    >> Load a wave file for audio playback \
    >> A .wav file prepped for audio playback. Only mono and stereo files are supported. Samples must be 8 bit unsigned or 16 bit signed. If a buffer is provided, it will be used instead of allocating an internal buffer, which can prevent memory fragmentation. \
    >> Load a .wav file for playback with audioio.AudioOut or audiobusio.I2SOut.