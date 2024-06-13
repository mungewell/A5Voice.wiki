# Using A5Voice

`A5Voice.py` is a Python script, which can run cross platform (Linux/Windows/Mac). It does require a particular module, which likely is not in your Python distrobution. `construct` is a very powerful way of describing data structures, which allows them to be parsed or built.

https://github.com/construct/construct

On the command line, `A5Voice.py` can...
```
$ python3 A5Voice.py --help
Usage: A5Voice.py [options] FILENAME

Options:
  -h, --help            show this help message and exit
  -d, --dump            dump configuration to text
  -D, --dumpafter       dump configuration to text after any processing
  -W WAVEFORMS, --waveforms=WAVEFORMS
                        limit the number of waveforms to WAVEFORMS
  -u UNPACK, --unpack=UNPACK
                        unpack raw samples to UNPACK directory
  -p PACK, --pack=PACK  pack PACK directory of raw samples (overwrites
                        contents)
  -o OUTFILE, --output=OUTFILE
                        rebuild/rewrite data to OUTFILE
```

Once you have acquired a copy of the 'A5Voice Segment', the basic idea is that you assemble your samples in a direct and name them in the correct schema (*_0_0.raw, etc). The script is then instructed to `--pack` that directory, and it will overwrite those existing samples with the new ones.

Prepare
```
examples/AKWF_symetric$ ls *.wav | sort -n | xargs bash ../example2.sh
processing AKWF_symetric_0001.wav to 218
processing AKWF_symetric_0002.wav to 217
processing AKWF_symetric_0003.wav to 216
processing AKWF_symetric_0004.wav to 215
processing AKWF_symetric_0005.wav to 214
processing AKWF_symetric_0006.wav to 213
processing AKWF_symetric_0007.wav to 212
processing AKWF_symetric_0008.wav to 211
processing AKWF_symetric_0009.wav to 210
processing AKWF_symetric_0010.wav to 209
processing AKWF_symetric_0011.wav to 208
processing AKWF_symetric_0012.wav to 207
processing AKWF_symetric_0013.wav to 206
processing AKWF_symetric_0014.wav to 205
processing AKWF_symetric_0015.wav to 204
processing AKWF_symetric_0016.wav to 203
processing AKWF_symetric_0017.wav to 202
```

Then pack
```
$ python3 A5Voice.py --pack examples/AKWF_symetric/ -o example2.bin a5_voice_0x01600000.bin 
Parsing 'a5_voice_0x01600000.bin'
Pack: AKWF_symetric_0017.wav_202_0.raw to 0x0136e220
Pack: AKWF_symetric_0017.wav_202_1.raw to 0x01372240
Pack: AKWF_symetric_0017.wav_202_2.raw to 0x01376260
Pack: AKWF_symetric_0017.wav_202_3.raw to 0x01378280
Pack: AKWF_symetric_0017.wav_202_4.raw to 0x013792a0
Pack: AKWF_symetric_0017.wav_202_5.raw to 0x0137a2c0
Pack: AKWF_symetric_0017.wav_202_6.raw to 0x0137b2e0
Pack: AKWF_symetric_0017.wav_202_7.raw to 0x0137c300
Pack: AKWF_symetric_0017.wav_202_8.raw to 0x0137d320
Pack: AKWF_symetric_0017.wav_202_9.raw to 0x0137e340
Pack: AKWF_symetric_0017.wav_202_10.raw to 0x0137f360
Pack: AKWF_symetric_0017.wav_202_11.raw to 0x01380380
Pack: AKWF_symetric_0017.wav_202_12.raw to 0x013813a0
Pack: AKWF_symetric_0017.wav_202_13.raw to 0x013823c0
Pack: AKWF_symetric_0017.wav_202_14.raw to 0x013833e0
Pack: AKWF_symetric_0017.wav_202_15.raw to 0x01384400
Pack: AKWF_symetric_0017.wav_202_16.raw to 0x01385420
Pack: AKWF_symetric_0016.wav_203_0.raw to 0x01386440
Pack: AKWF_symetric_0016.wav_203_1.raw to 0x0138a460
Pack: AKWF_symetric_0016.wav_203_2.raw to 0x0138e480
Pack: AKWF_symetric_0016.wav_203_3.raw to 0x013904a0
Pack: AKWF_symetric_0016.wav_203_4.raw to 0x013914c0
Pack: AKWF_symetric_0016.wav_203_5.raw to 0x013924e0
Pack: AKWF_symetric_0016.wav_203_6.raw to 0x01393500
Pack: AKWF_symetric_0016.wav_203_7.raw to 0x01394520
Pack: AKWF_symetric_0016.wav_203_8.raw to 0x01395540
Pack: AKWF_symetric_0016.wav_203_9.raw to 0x01396560
Pack: AKWF_symetric_0016.wav_203_10.raw to 0x01397580
Pack: AKWF_symetric_0016.wav_203_11.raw to 0x013985a0
Pack: AKWF_symetric_0016.wav_203_12.raw to 0x013995c0
Pack: AKWF_symetric_0016.wav_203_13.raw to 0x0139a5e0
Pack: AKWF_symetric_0016.wav_203_14.raw to 0x0139b600
Pack: AKWF_symetric_0016.wav_203_15.raw to 0x0139c620
Pack: AKWF_symetric_0016.wav_203_16.raw to 0x0139d640
Pack: AKWF_symetric_0015.wav_204_0.raw to 0x0139e660
Pack: AKWF_symetric_0015.wav_204_1.raw to 0x013a2680
Pack: AKWF_symetric_0015.wav_204_2.raw to 0x013a66a0
Pack: AKWF_symetric_0015.wav_204_3.raw to 0x013a86c0
Pack: AKWF_symetric_0015.wav_204_4.raw to 0x013a96e0
Pack: AKWF_symetric_0015.wav_204_5.raw to 0x013aa700
Pack: AKWF_symetric_0015.wav_204_6.raw to 0x013ab720
Pack: AKWF_symetric_0015.wav_204_7.raw to 0x013ac740
Pack: AKWF_symetric_0015.wav_204_8.raw to 0x013ad760
Pack: AKWF_symetric_0015.wav_204_9.raw to 0x013ae780
Pack: AKWF_symetric_0015.wav_204_10.raw to 0x013af7a0
Pack: AKWF_symetric_0015.wav_204_11.raw to 0x013b07c0
Pack: AKWF_symetric_0015.wav_204_12.raw to 0x013b17e0
Pack: AKWF_symetric_0015.wav_204_13.raw to 0x013b2800
Pack: AKWF_symetric_0015.wav_204_14.raw to 0x013b3820
Pack: AKWF_symetric_0015.wav_204_15.raw to 0x013b4840
Pack: AKWF_symetric_0015.wav_204_16.raw to 0x013b5860
Pack: AKWF_symetric_0014.wav_205_0.raw to 0x013b6880
Pack: AKWF_symetric_0014.wav_205_1.raw to 0x013ba8a0
Pack: AKWF_symetric_0014.wav_205_2.raw to 0x013be8c0
Pack: AKWF_symetric_0014.wav_205_3.raw to 0x013c08e0
Pack: AKWF_symetric_0014.wav_205_4.raw to 0x013c1900
Pack: AKWF_symetric_0014.wav_205_5.raw to 0x013c2920
Pack: AKWF_symetric_0014.wav_205_6.raw to 0x013c3940
Pack: AKWF_symetric_0014.wav_205_7.raw to 0x013c4960
Pack: AKWF_symetric_0014.wav_205_8.raw to 0x013c5980
Pack: AKWF_symetric_0014.wav_205_9.raw to 0x013c69a0
Pack: AKWF_symetric_0014.wav_205_10.raw to 0x013c79c0
Pack: AKWF_symetric_0014.wav_205_11.raw to 0x013c89e0
Pack: AKWF_symetric_0014.wav_205_12.raw to 0x013c9a00
Pack: AKWF_symetric_0014.wav_205_13.raw to 0x013caa20
Pack: AKWF_symetric_0014.wav_205_14.raw to 0x013cba40
Pack: AKWF_symetric_0014.wav_205_15.raw to 0x013cca60
Pack: AKWF_symetric_0014.wav_205_16.raw to 0x013cda80
Pack: AKWF_symetric_0013.wav_206_0.raw to 0x013ceaa0
Pack: AKWF_symetric_0013.wav_206_1.raw to 0x013d2ac0
Pack: AKWF_symetric_0013.wav_206_2.raw to 0x013d6ae0
Pack: AKWF_symetric_0013.wav_206_3.raw to 0x013d8b00
Pack: AKWF_symetric_0013.wav_206_4.raw to 0x013d9b20
Pack: AKWF_symetric_0013.wav_206_5.raw to 0x013dab40
Pack: AKWF_symetric_0013.wav_206_6.raw to 0x013dbb60
Pack: AKWF_symetric_0013.wav_206_7.raw to 0x013dcb80
Pack: AKWF_symetric_0013.wav_206_8.raw to 0x013ddba0
Pack: AKWF_symetric_0013.wav_206_9.raw to 0x013debc0
Pack: AKWF_symetric_0013.wav_206_10.raw to 0x013dfbe0
Pack: AKWF_symetric_0013.wav_206_11.raw to 0x013e0c00
Pack: AKWF_symetric_0013.wav_206_12.raw to 0x013e1c20
Pack: AKWF_symetric_0013.wav_206_13.raw to 0x013e2c40
Pack: AKWF_symetric_0013.wav_206_14.raw to 0x013e3c60
Pack: AKWF_symetric_0013.wav_206_15.raw to 0x013e4c80
Pack: AKWF_symetric_0013.wav_206_16.raw to 0x013e5ca0
Pack: AKWF_symetric_0012.wav_207_0.raw to 0x013e6cc0
Pack: AKWF_symetric_0012.wav_207_1.raw to 0x013eace0
Pack: AKWF_symetric_0012.wav_207_2.raw to 0x013eed00
Pack: AKWF_symetric_0012.wav_207_3.raw to 0x013f0d20
Pack: AKWF_symetric_0012.wav_207_4.raw to 0x013f1d40
Pack: AKWF_symetric_0012.wav_207_5.raw to 0x013f2d60
Pack: AKWF_symetric_0012.wav_207_6.raw to 0x013f3d80
Pack: AKWF_symetric_0012.wav_207_7.raw to 0x013f4da0
Pack: AKWF_symetric_0012.wav_207_8.raw to 0x013f5dc0
Pack: AKWF_symetric_0012.wav_207_9.raw to 0x013f6de0
Pack: AKWF_symetric_0012.wav_207_10.raw to 0x013f7e00
Pack: AKWF_symetric_0012.wav_207_11.raw to 0x013f8e20
Pack: AKWF_symetric_0012.wav_207_12.raw to 0x013f9e40
Pack: AKWF_symetric_0012.wav_207_13.raw to 0x013fae60
Pack: AKWF_symetric_0012.wav_207_14.raw to 0x013fbe80
Pack: AKWF_symetric_0012.wav_207_15.raw to 0x013fcea0
Pack: AKWF_symetric_0012.wav_207_16.raw to 0x013fdec0
Pack: AKWF_symetric_0011.wav_208_0.raw to 0x013feee0
Pack: AKWF_symetric_0011.wav_208_1.raw to 0x01402f00
Pack: AKWF_symetric_0011.wav_208_2.raw to 0x01406f20
Pack: AKWF_symetric_0011.wav_208_3.raw to 0x01408f40
Pack: AKWF_symetric_0011.wav_208_4.raw to 0x01409f60
Pack: AKWF_symetric_0011.wav_208_5.raw to 0x0140af80
Pack: AKWF_symetric_0011.wav_208_6.raw to 0x0140bfa0
Pack: AKWF_symetric_0011.wav_208_7.raw to 0x0140cfc0
Pack: AKWF_symetric_0011.wav_208_8.raw to 0x0140dfe0
Pack: AKWF_symetric_0011.wav_208_9.raw to 0x0140f000
Pack: AKWF_symetric_0011.wav_208_10.raw to 0x01410020
Pack: AKWF_symetric_0011.wav_208_11.raw to 0x01411040
Pack: AKWF_symetric_0011.wav_208_12.raw to 0x01412060
Pack: AKWF_symetric_0011.wav_208_13.raw to 0x01413080
Pack: AKWF_symetric_0011.wav_208_14.raw to 0x014140a0
Pack: AKWF_symetric_0011.wav_208_15.raw to 0x014150c0
Pack: AKWF_symetric_0011.wav_208_16.raw to 0x014160e0
Pack: AKWF_symetric_0010.wav_209_0.raw to 0x01417100
Pack: AKWF_symetric_0010.wav_209_1.raw to 0x0141b120
Pack: AKWF_symetric_0010.wav_209_2.raw to 0x0141f140
Pack: AKWF_symetric_0010.wav_209_3.raw to 0x01421160
Pack: AKWF_symetric_0010.wav_209_4.raw to 0x01422180
Pack: AKWF_symetric_0010.wav_209_5.raw to 0x014231a0
Pack: AKWF_symetric_0010.wav_209_6.raw to 0x014241c0
Pack: AKWF_symetric_0010.wav_209_7.raw to 0x014251e0
Pack: AKWF_symetric_0010.wav_209_8.raw to 0x01426200
Pack: AKWF_symetric_0010.wav_209_9.raw to 0x01427220
Pack: AKWF_symetric_0010.wav_209_10.raw to 0x01428240
Pack: AKWF_symetric_0010.wav_209_11.raw to 0x01429260
Pack: AKWF_symetric_0010.wav_209_12.raw to 0x0142a280
Pack: AKWF_symetric_0010.wav_209_13.raw to 0x0142b2a0
Pack: AKWF_symetric_0010.wav_209_14.raw to 0x0142c2c0
Pack: AKWF_symetric_0010.wav_209_15.raw to 0x0142d2e0
Pack: AKWF_symetric_0010.wav_209_16.raw to 0x0142e300
Pack: AKWF_symetric_0009.wav_210_0.raw to 0x0142f320
Pack: AKWF_symetric_0009.wav_210_1.raw to 0x01433340
Pack: AKWF_symetric_0009.wav_210_2.raw to 0x01437360
Pack: AKWF_symetric_0009.wav_210_3.raw to 0x01439380
Pack: AKWF_symetric_0009.wav_210_4.raw to 0x0143a3a0
Pack: AKWF_symetric_0009.wav_210_5.raw to 0x0143b3c0
Pack: AKWF_symetric_0009.wav_210_6.raw to 0x0143c3e0
Pack: AKWF_symetric_0009.wav_210_7.raw to 0x0143d400
Pack: AKWF_symetric_0009.wav_210_8.raw to 0x0143e420
Pack: AKWF_symetric_0009.wav_210_9.raw to 0x0143f440
Pack: AKWF_symetric_0009.wav_210_10.raw to 0x01440460
Pack: AKWF_symetric_0009.wav_210_11.raw to 0x01441480
Pack: AKWF_symetric_0009.wav_210_12.raw to 0x014424a0
Pack: AKWF_symetric_0009.wav_210_13.raw to 0x014434c0
Pack: AKWF_symetric_0009.wav_210_14.raw to 0x014444e0
Pack: AKWF_symetric_0009.wav_210_15.raw to 0x01445500
Pack: AKWF_symetric_0009.wav_210_16.raw to 0x01446520
Pack: AKWF_symetric_0008.wav_211_0.raw to 0x01447540
Pack: AKWF_symetric_0008.wav_211_1.raw to 0x0144b560
Pack: AKWF_symetric_0008.wav_211_2.raw to 0x0144f580
Pack: AKWF_symetric_0008.wav_211_3.raw to 0x014515a0
Pack: AKWF_symetric_0008.wav_211_4.raw to 0x014525c0
Pack: AKWF_symetric_0008.wav_211_5.raw to 0x014535e0
Pack: AKWF_symetric_0008.wav_211_6.raw to 0x01454600
Pack: AKWF_symetric_0008.wav_211_7.raw to 0x01455620
Pack: AKWF_symetric_0008.wav_211_8.raw to 0x01456640
Pack: AKWF_symetric_0008.wav_211_9.raw to 0x01457660
Pack: AKWF_symetric_0008.wav_211_10.raw to 0x01458680
Pack: AKWF_symetric_0008.wav_211_11.raw to 0x014596a0
Pack: AKWF_symetric_0008.wav_211_12.raw to 0x0145a6c0
Pack: AKWF_symetric_0008.wav_211_13.raw to 0x0145b6e0
Pack: AKWF_symetric_0008.wav_211_14.raw to 0x0145c700
Pack: AKWF_symetric_0008.wav_211_15.raw to 0x0145d720
Pack: AKWF_symetric_0008.wav_211_16.raw to 0x0145e740
Pack: AKWF_symetric_0007.wav_212_0.raw to 0x0145f760
Pack: AKWF_symetric_0007.wav_212_1.raw to 0x01463780
Pack: AKWF_symetric_0007.wav_212_2.raw to 0x014677a0
Pack: AKWF_symetric_0007.wav_212_3.raw to 0x014697c0
Pack: AKWF_symetric_0007.wav_212_4.raw to 0x0146a7e0
Pack: AKWF_symetric_0007.wav_212_5.raw to 0x0146b800
Pack: AKWF_symetric_0007.wav_212_6.raw to 0x0146c820
Pack: AKWF_symetric_0007.wav_212_7.raw to 0x0146d840
Pack: AKWF_symetric_0007.wav_212_8.raw to 0x0146e860
Pack: AKWF_symetric_0007.wav_212_9.raw to 0x0146f880
Pack: AKWF_symetric_0007.wav_212_10.raw to 0x014708a0
Pack: AKWF_symetric_0007.wav_212_11.raw to 0x014718c0
Pack: AKWF_symetric_0007.wav_212_12.raw to 0x014728e0
Pack: AKWF_symetric_0007.wav_212_13.raw to 0x01473900
Pack: AKWF_symetric_0007.wav_212_14.raw to 0x01474920
Pack: AKWF_symetric_0007.wav_212_15.raw to 0x01475940
Pack: AKWF_symetric_0007.wav_212_16.raw to 0x01476960
Pack: AKWF_symetric_0006.wav_213_0.raw to 0x01477980
Pack: AKWF_symetric_0006.wav_213_1.raw to 0x0147b9a0
Pack: AKWF_symetric_0006.wav_213_2.raw to 0x0147f9c0
Pack: AKWF_symetric_0006.wav_213_3.raw to 0x014819e0
Pack: AKWF_symetric_0006.wav_213_4.raw to 0x01482a00
Pack: AKWF_symetric_0006.wav_213_5.raw to 0x01483a20
Pack: AKWF_symetric_0006.wav_213_6.raw to 0x01484a40
Pack: AKWF_symetric_0006.wav_213_7.raw to 0x01485a60
Pack: AKWF_symetric_0006.wav_213_8.raw to 0x01486a80
Pack: AKWF_symetric_0006.wav_213_9.raw to 0x01487aa0
Pack: AKWF_symetric_0006.wav_213_10.raw to 0x01488ac0
Pack: AKWF_symetric_0006.wav_213_11.raw to 0x01489ae0
Pack: AKWF_symetric_0006.wav_213_12.raw to 0x0148ab00
Pack: AKWF_symetric_0006.wav_213_13.raw to 0x0148bb20
Pack: AKWF_symetric_0006.wav_213_14.raw to 0x0148cb40
Pack: AKWF_symetric_0006.wav_213_15.raw to 0x0148db60
Pack: AKWF_symetric_0006.wav_213_16.raw to 0x0148eb80
Pack: AKWF_symetric_0005.wav_214_0.raw to 0x0148fba0
Pack: AKWF_symetric_0005.wav_214_1.raw to 0x01493bc0
Pack: AKWF_symetric_0005.wav_214_2.raw to 0x01497be0
Pack: AKWF_symetric_0005.wav_214_3.raw to 0x01499c00
Pack: AKWF_symetric_0005.wav_214_4.raw to 0x0149ac20
Pack: AKWF_symetric_0005.wav_214_5.raw to 0x0149bc40
Pack: AKWF_symetric_0005.wav_214_6.raw to 0x0149cc60
Pack: AKWF_symetric_0005.wav_214_7.raw to 0x0149dc80
Pack: AKWF_symetric_0005.wav_214_8.raw to 0x0149eca0
Pack: AKWF_symetric_0005.wav_214_9.raw to 0x0149fcc0
Pack: AKWF_symetric_0005.wav_214_10.raw to 0x014a0ce0
Pack: AKWF_symetric_0005.wav_214_11.raw to 0x014a1d00
Pack: AKWF_symetric_0005.wav_214_12.raw to 0x014a2d20
Pack: AKWF_symetric_0005.wav_214_13.raw to 0x014a3d40
Pack: AKWF_symetric_0005.wav_214_14.raw to 0x014a4d60
Pack: AKWF_symetric_0005.wav_214_15.raw to 0x014a5d80
Pack: AKWF_symetric_0005.wav_214_16.raw to 0x014a6da0
Pack: AKWF_symetric_0004.wav_215_0.raw to 0x014a7dc0
Pack: AKWF_symetric_0004.wav_215_1.raw to 0x014abde0
Pack: AKWF_symetric_0004.wav_215_2.raw to 0x014afe00
Pack: AKWF_symetric_0004.wav_215_3.raw to 0x014b1e20
Pack: AKWF_symetric_0004.wav_215_4.raw to 0x014b2e40
Pack: AKWF_symetric_0004.wav_215_5.raw to 0x014b3e60
Pack: AKWF_symetric_0004.wav_215_6.raw to 0x014b4e80
Pack: AKWF_symetric_0004.wav_215_7.raw to 0x014b5ea0
Pack: AKWF_symetric_0004.wav_215_8.raw to 0x014b6ec0
Pack: AKWF_symetric_0004.wav_215_9.raw to 0x014b7ee0
Pack: AKWF_symetric_0004.wav_215_10.raw to 0x014b8f00
Pack: AKWF_symetric_0004.wav_215_11.raw to 0x014b9f20
Pack: AKWF_symetric_0004.wav_215_12.raw to 0x014baf40
Pack: AKWF_symetric_0004.wav_215_13.raw to 0x014bbf60
Pack: AKWF_symetric_0004.wav_215_14.raw to 0x014bcf80
Pack: AKWF_symetric_0004.wav_215_15.raw to 0x014bdfa0
Pack: AKWF_symetric_0004.wav_215_16.raw to 0x014befc0
Pack: AKWF_symetric_0003.wav_216_0.raw to 0x014bffe0
Pack: AKWF_symetric_0003.wav_216_1.raw to 0x014c4000
Pack: AKWF_symetric_0003.wav_216_2.raw to 0x014c8020
Pack: AKWF_symetric_0003.wav_216_3.raw to 0x014ca040
Pack: AKWF_symetric_0003.wav_216_4.raw to 0x014cb060
Pack: AKWF_symetric_0003.wav_216_5.raw to 0x014cc080
Pack: AKWF_symetric_0003.wav_216_6.raw to 0x014cd0a0
Pack: AKWF_symetric_0003.wav_216_7.raw to 0x014ce0c0
Pack: AKWF_symetric_0003.wav_216_8.raw to 0x014cf0e0
Pack: AKWF_symetric_0003.wav_216_9.raw to 0x014d0100
Pack: AKWF_symetric_0003.wav_216_10.raw to 0x014d1120
Pack: AKWF_symetric_0003.wav_216_11.raw to 0x014d2140
Pack: AKWF_symetric_0003.wav_216_12.raw to 0x014d3160
Pack: AKWF_symetric_0003.wav_216_13.raw to 0x014d4180
Pack: AKWF_symetric_0003.wav_216_14.raw to 0x014d51a0
Pack: AKWF_symetric_0003.wav_216_15.raw to 0x014d61c0
Pack: AKWF_symetric_0003.wav_216_16.raw to 0x014d71e0
Pack: AKWF_symetric_0002.wav_217_0.raw to 0x014d8200
Pack: AKWF_symetric_0002.wav_217_1.raw to 0x014dc220
Pack: AKWF_symetric_0002.wav_217_2.raw to 0x014e0240
Pack: AKWF_symetric_0002.wav_217_3.raw to 0x014e2260
Pack: AKWF_symetric_0002.wav_217_4.raw to 0x014e3280
Pack: AKWF_symetric_0002.wav_217_5.raw to 0x014e42a0
Pack: AKWF_symetric_0002.wav_217_6.raw to 0x014e52c0
Pack: AKWF_symetric_0002.wav_217_7.raw to 0x014e62e0
Pack: AKWF_symetric_0002.wav_217_8.raw to 0x014e7300
Pack: AKWF_symetric_0002.wav_217_9.raw to 0x014e8320
Pack: AKWF_symetric_0002.wav_217_10.raw to 0x014e9340
Pack: AKWF_symetric_0002.wav_217_11.raw to 0x014ea360
Pack: AKWF_symetric_0002.wav_217_12.raw to 0x014eb380
Pack: AKWF_symetric_0002.wav_217_13.raw to 0x014ec3a0
Pack: AKWF_symetric_0002.wav_217_14.raw to 0x014ed3c0
Pack: AKWF_symetric_0002.wav_217_15.raw to 0x014ee3e0
Pack: AKWF_symetric_0002.wav_217_16.raw to 0x014ef400
Pack: AKWF_symetric_0001.wav_218_0.raw to 0x014f0420
Pack: AKWF_symetric_0001.wav_218_1.raw to 0x014f4440
Pack: AKWF_symetric_0001.wav_218_2.raw to 0x014f8460
Pack: AKWF_symetric_0001.wav_218_3.raw to 0x014fa480
Pack: AKWF_symetric_0001.wav_218_4.raw to 0x014fb4a0
Pack: AKWF_symetric_0001.wav_218_5.raw to 0x014fc4c0
Pack: AKWF_symetric_0001.wav_218_6.raw to 0x014fd4e0
Pack: AKWF_symetric_0001.wav_218_7.raw to 0x014fe500
Pack: AKWF_symetric_0001.wav_218_8.raw to 0x014ff520
Pack: AKWF_symetric_0001.wav_218_9.raw to 0x01500540
Pack: AKWF_symetric_0001.wav_218_10.raw to 0x01501560
Pack: AKWF_symetric_0001.wav_218_11.raw to 0x01502580
Pack: AKWF_symetric_0001.wav_218_12.raw to 0x015035a0
Pack: AKWF_symetric_0001.wav_218_13.raw to 0x015045c0
Pack: AKWF_symetric_0001.wav_218_14.raw to 0x015055e0
Pack: AKWF_symetric_0001.wav_218_15.raw to 0x01506600
Pack: AKWF_symetric_0001.wav_218_16.raw to 0x01507620
Writing data to file: example2.bin
```