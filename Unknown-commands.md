| Class | CMD | Notes |
|-------|-----|-------|
| 0x00 | 0x00 ||
| 0x00 | 0x08 |args either 00000000 or 01000000|
| 0x00 | 0x0b |args 05, pairing?|
| 0x00 | 0x33 |(Viper) Left hand/right hand switch, args: 0x00 right hand, 0x01 left hand|
| 0x00 | 0x41 |args 010296, pair device 0296?|
| 0x00 | 0x42 |args 0296, unpair device 0296?|
| 0x00 | 0x46 |args 01, something with pairing? maybe start pairing scan?|
| 0x00 | 0x87 |different return values|
| 0x00 | 0xb3 |See 0x33 (left/right hand mode)|
| 0x00 | 0xb5 |args 0100000000 or 0100100010|
| 0x00 | 0xb8 |args 00|
| 0x00 | 0xb9 |args 00 or 01 or 03 or 04|
| 0x00 | 0xbb |args 00|
| 0x00 | 0xbc |args 000000 or 018000|
| 0x00 | 0xbf |data size 31, something like "get paired devices"? 0:number of possible paired devices, 1: device1 paired/connected?, 2-3: pid of device1, 4: device2 paired/connected?, 5-6: pid of device2 (0xffff if not paired)|
| 0x00 | 0xc5 |paired device1?|
| 0x02 | 0x0c |custom frame?|
| 0x02 | 0x0d |some args|
| 0x02 | 0x12 |e.g. 011f00000000000000000000|
| 0x02 | 0x8d |bunch of args, 0-1: ascending number?, 2: 00/01, different lengths|
| 0x02 | 0x92 |len 7 or 9, 021f0000000000|
| 0x03 | 0x0c |Kraken V3 Pro, long args|
| 0x04 | 0x06 |custom frame?|
| 0x05 | 0x02 |probably set current onboard profile with param index|
| 0x05 | 0x08 |set onboard profile, first param is index probably and the rest unknown|
| 0x05 | 0x80 |Viper, args 01|
| 0x05 | 0x81 |Viper, args 0101|
| 0x05 | 0x8a |Viper, args 01|
| 0x06 | 0x08 |some data as args|
| 0x06 | 0x09 |bunch of args|
| 0x06 | 0x0c |lots of args|
| 0x06 | 0x80 |args 0000 or 0001 or 0002|
| 0x06 | 0x8e |some data as args|
| 0x07 | 0x08 |args 0001|
| 0x07 | 0x0b |args 0100007814, 0101007814, 010100b414|
| 0x0b | 0x03 |args either 000400 or 000401 or 000500 or 000501 - calibration stuff|
| 0x0b | 0x05 |calibration stuff|
| 0x0b | 0x09 |args 00040000 or 00050100|
| 0x0b | 0x0b |e.g. 00040300 - calibration stuff|
| 0x0d | 0x07 |args 000100, 000101, 000102, 000200, 000201, 000202|
| 0x0d | 0x83 |00000000000017171d2b2b2b|
| 0x0f | 0x02 |razer naga with 000008000000 for getting static color to work apparently|
| 0x0f | 0x10 |args 01, BlackWidow V4 Pro 75%
| 0x0f | 0x80 |args 0519030612 or 0519030616; 1532:0a24 and others|
| 0x15 | 0x00 |args 0102|
| 0x15 | 0x07 |bunch of args|
| 0x15 | 0x03 |lots and lots of args|
| 0x15 | 0x04 |lots and lots of args|
| 0x15 | 0x09 |lots and lots of args|
| 0x15 | 0x85 |args 005000500050|
| 0x17 | 0x00 |args 01000106, BlackWidow V4 Pro 75%|
| 0x17 | 0x1d |args 0000 or 0707, BlackWidow V4 Pro 75%|
| 0x17 | 0x17 |args 0101, 0102 up to 010e, BlackWidow V4 Pro 75%|
| 0x17 | 0x18 |args 010001, BlackWidow V4 Pro 75%|

## On-board memory

Slots on Synapse are Red, green, blue, cyan, ids for them are 0x02, 0x03, 0x04 & 0x05 (0x00 is the no-store profile, 0x01 the default profile, not used by on-board memory)

Moving profile from slot 2 to slot 3
```
class cmd args
06    8e  0000000000000000000000000000 # ???
05    02  04 # start writing to slot index 4 = slot 3? or switch profile?
05    08  04000000fa [more data] # write data, first byte slot index, next two should be offset, then 00, then fa and some random data
05    08  04004000fa [more data]
05    08  04008000fa [more data]
05    08  0400c000fa [more data]
0f    82  010500000000000000000000 # get extended mouse matrix effect for profile?
0f    02  040003000000 # instead of varstore vs nostore as first byte (01/00) we get profile id there
05    03  03 # clear slot index 3?
```

Switch profile (seems to not switch to device profile?)
```
class cmd args
06    8e  0000000000000000000000000000
05    02  01 # switch to profile 01
06    80  0000
06    8e  0000000000000000000000000000
06    80  0000
06    8e  0000000000000000000000000000
```

