## Building a pack and installing

Once you have the sound files converted and arranged into the required directory structure. You can build a A5Voice segment, either as a raw '.bin' file or as a complete '.dat' file.

```
C:\Users\simon\Downloads\A5Voice-main-20240615\A5Voice-main>"c:\Program Files\Python312\python.exe" A5Voice.py -h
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
  --dat                 output in 'dat' format ready to uploaded to synth
  -n NAME, --name=NAME  name/version for the 'dat' pack

C:\Users\simon\Downloads\A5Voice-main-20240615\A5Voice-main>"c:\Program Files\Python312\python.exe" A5Voice.py --dat -o self.dat -n "Factory" a5_voice_0x01600000.bin
Parsing 'a5_voice_0x01600000.bin'
Writing data to file: self.dat
```

The '.dat' file is recommended as it bypasses a step, otherwise the '.bin' file will need to be processed further using the ASM dev tools to pack it into a '.dat' file.

## ASM dev tool, packing

Start the tool and click the icon in the top left, select 'pack'.

![Start tool and select pack](https://github.com/mungewell/A5Voice/blob/main/pictures/pack.png)

The fill in the appropriate data, not order is important - be careful that tool has 'A5Voice' selected **AFTER** you select which keyboard you have.

**Uploading data to the wrong segment will likely brick your keyboard!!**

![Enter data and pack to a file](https://github.com/mungewell/A5Voice/blob/main/pictures/pack_1.PNG)

Complete process by clicking 'Pack' and you're done with ASM tool.

![and you're done](https://github.com/mungewell/A5Voice/blob/main/pictures/pack_2.PNG)

## Double check

Just to prove the process, we can double check that our Python script and the ASM dev tool have made **exactly** the same file.

```
C:\Users\simon\Downloads\A5Voice-main-20240615\A5Voice-main>md5sum *.dat
eec3a94cd475782d8af87d3cb07f60c7 *factory.dat
eec3a94cd475782d8af87d3cb07f60c7 *self.dat
```

## Upload with regular tool

The '.dat' file can be uploaded with the regular update tool. Select file and follow instructions....

![Select '.dat' file and install to Synth](https://github.com/mungewell/A5Voice/blob/main/pictures/installed_to_synth.png)

_Note: you can use the ASM dev tool to upload directly, this is not recommended as if sent to wrong segment you may brick your synth._