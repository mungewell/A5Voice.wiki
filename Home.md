# Welcome to the A5Voice wiki!

Here I'll attempt to document the process of using `A5Voice.py` and provide as much information on the HydraSynth's waveform implementation.

At noted on the front page: ASM does not endorse this project... now on-wards we go!

## A5Voice Segment

This is a section on memory on the keyboard which contains a data structure, along with the sample for the waveforms. The samples are 16bit 2-channel Little Endian, and for each selectable waveform there are 17 individual 'files'.

![Example waveform](https://github.com/mungewell/A5Voice/blob/main/pictures/example_waveform.png)

The 16KByte file contains 4096 sample points, and a 'double' waveform (ie 2 cycles).
```
$ ls -al *_0_*.raw
-rw-rw-r-- 1 simon simon 16384 Jun 11 13:57 0x000634e0_0_0.raw
-rw-rw-r-- 1 simon simon 16384 Jun 11 13:57 0x00067500_0_1.raw
-rw-rw-r-- 1 simon simon  8192 Jun 11 13:57 0x0006b520_0_2.raw
-rw-rw-r-- 1 simon simon  4096 Jun 11 13:57 0x0006d540_0_3.raw
-rw-rw-r-- 1 simon simon  4096 Jun 11 13:57 0x0006e560_0_4.raw
-rw-rw-r-- 1 simon simon  4096 Jun 11 13:57 0x0006f580_0_5.raw
-rw-rw-r-- 1 simon simon  4096 Jun 11 13:57 0x000705a0_0_6.raw
-rw-rw-r-- 1 simon simon  4096 Jun 11 13:57 0x000715c0_0_7.raw
-rw-rw-r-- 1 simon simon  4096 Jun 11 13:57 0x000725e0_0_8.raw
-rw-rw-r-- 1 simon simon  4096 Jun 11 13:57 0x00073600_0_9.raw
-rw-rw-r-- 1 simon simon  4096 Jun 11 13:57 0x00074620_0_10.raw
-rw-rw-r-- 1 simon simon  4096 Jun 11 13:57 0x00075640_0_11.raw
-rw-rw-r-- 1 simon simon  4096 Jun 11 13:57 0x00076660_0_12.raw
-rw-rw-r-- 1 simon simon  4096 Jun 11 13:57 0x00077680_0_13.raw
-rw-rw-r-- 1 simon simon  4096 Jun 11 13:57 0x000786a0_0_14.raw
-rw-rw-r-- 1 simon simon  4096 Jun 11 13:57 0x000796c0_0_15.raw
-rw-rw-r-- 1 simon simon  4096 Jun 11 13:57 0x0007a6e0_0_16.raw
```

The ones later in the structure (ie towards '16') look to be low pass filtered, and there is a list of values in the structure which might support this idea. 
```
$ python3 A5Voice.py --dump a5_voice_0x01600000.bin | grep 'wv2'
                        wv2 = 15616
                        wv2 = 14848
                        wv2 = 14080
                        wv2 = 13312
                        wv2 = 12544
                        wv2 = 11776
                        wv2 = 11008
                        wv2 = 10240
                        wv2 = 9472
                        wv2 = 8704
                        wv2 = 7936
                        wv2 = 7168
                        wv2 = 6400
                        wv2 = 5632
                        wv2 = 4864
                        wv2 = 4096
                        wv2 = 3328
```

The segment also contains some other data tables (purpose unknown), but it notably does NOT include the names of the waveforms - or the image which is displayed as they are initially selected.