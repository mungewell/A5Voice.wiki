# ASM Developer Tools

When releasing Firmware V2 for the HydraSynths, ASM included a special treat - their developer tool for reading/writing direct into the memory of the device(s). Shortly afterwards they updated the download to remove it.. :-(

The 'sha256' of the zips containing the tool are:
```
Hydrasynth_Deluxe_Firmware_Pack_2.0.0.zip   00b8c2de519f33448c9987b639495fbecdad4f46de711df9220e5145c98a9a29
Hydrasynth_Explorer_Firmware_Pack_2.0.0.zip 1cb90312be687511eb1d3304192efc77f78804a325b08208b1dc143399a48238
Hydrasynth_Keyboard_Firmware_Pack_2.0.0.zip 216d8ac350866235cded3aa7d65ef75779fd2eff7bde0992b1e1bfce41fe5913
Hydrasynth_Desktop_Firmware_Pack_2.0.0.zip  5339b6449bc4077d21d014943742594088ecd32adafa275da39b534e53601fb1
```

Unfortunately I can't share these as they are copyrighted, and ASM (obviously) does want that. Please don't ask...

If you already have a copy of the 'HydrasynthUpdaterForDevelopment.exe' tool, you can use this to retrieve the 'A5Voice' segment as follows.


## Retrieving A5Voice Segment

Power on the keyboard in 'boot-loader' mode (whilst holding [ARP ON] and [LATCH] buttons), and connect the USB lead. Navigate to find the ASM utility on your drive

![ASM tool location on drive](https://github.com/mungewell/A5Voice/blob/main/pictures/tool_location.png)

Once the tool is started, click the icon in the top-left

![ASM Dev utility window](https://github.com/mungewell/A5Voice/blob/main/pictures/ASM_dev_tool.png)

Select the option to 'upload', this actually means retrieve from keyboard and store on PC. 

![ASM Dev utility - upload from synth](https://github.com/mungewell/A5Voice/blob/main/pictures/upload_from_synth_1.png)

Set the 'Base Address' to 'A5Voice' and set the length to '0x01600000' or 23068672 bytes (this may be different for the other keyboards). Hit 'Read2File' and you will be prompted for a destination filename.

![ASM Dev utility - select A5Voice and set size](https://github.com/mungewell/A5Voice/blob/main/pictures/upload_from_synth_2.png)

Once the transfer is complete you will have a 23068672 long file :-)

