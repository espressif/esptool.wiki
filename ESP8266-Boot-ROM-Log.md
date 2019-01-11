# Boot log
The ESP8266 boot rom writes a log to the UART when booting. The timing is a little bit unusual: 74880 baud

```
ets Jan  8 2014,rst cause 1, boot mode:(3,7)

load 0x40100000, len 24236, room 16
tail 12
chksum 0xb7
ho 0 tail 12 room 4
load 0x3ffe8000, len 3008, room 12
tail 4
chksum 0x2c
load 0x3ffe8bc0, len 4816, room 4
tail 12
chksum 0x46
csum 0x46
```


Boot ROM Log explanation:

1） rst_cause：

    1： power-on 
    2： external-reset
    4： hardware watchdog-reset

2）The first parameter of boot_mode: 

    1: ESP8266 is in UART-down mode (download FW into Flash) - eg. boot mode:(1,x)
    3: ESP8266 is in Flash-boot mode - eg. boot mode:(3,x)

If value of “chksum” == value of “csum”, it means flash has been read correctly during booting. 

The rest of boot messages are used internally by Espressif and their meaning has not been disclosed so far