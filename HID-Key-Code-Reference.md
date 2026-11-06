## Regular Keys

```
04=A    05=B    06=C    07=D    08=E    09=F    0A=G    0B=H
0C=I    0D=J    0E=K    0F=L    10=M    11=N    12=O    13=P
14=Q    15=R    16=S    17=T    18=U    19=V    1A=W    1B=X
1C=Y    1D=Z

1E=1    1F=2    20=3    21=4    22=5    23=6    24=7    25=8
26=9    27=0

28=Enter        29=Escape       2A=Backspace    2B=Tab
2C=Space        2D=Minus        2E=Equals       2F=[
30=]            31=\            33=;            34='
35=`            36=,            37=.            38=/
39=Caps Lock
```

## Function Keys

```
3A=F1   3B=F2   3C=F3   3D=F4   3E=F5   3F=F6
40=F7   41=F8   42=F9   43=F10  44=F11  45=F12

68=F13  69=F14  6A=F15  6B=F16  6C=F17  6D=F18
6E=F19  6F=F20  70=F21  71=F22  72=F23  73=F24
```

## Navigation & Editing Keys

```
46=Print Screen     47=Scroll Lock      48=Pause/Break
49=Insert           4A=Home             4B=Page Up
4C=Delete           4D=End              4E=Page Down
4F=Right Arrow      50=Left Arrow       51=Down Arrow
52=Up Arrow         65=Application (the context menu key of a Windows keyboard)
```

## Numeric Keypad

```
53=Num Lock     54=KP /        55=KP *     56=KP -
57=KP +         58=KP Enter    
59=KP 1         5A=KP 2        5B=KP 3
5C=KP 4         5D=KP 5        5E=KP 6
5F=KP 7         60=KP 8        61=KP 9
62=KP 0         63=KP .
```

## Virtual Codes (Apple-specific keys)

```
F0=Eject    F1=Fn    F2=Lock (the Touch ID key on the models that have the sensor; as a Source only)   (as the code of a rule value)
```

## Modifier Bits (bits 16-23 of a rule value)

The bit goes to the mask shifted by 16: Left Alt (`04`) in a rule value is `0x00040000`.

```
01=Left Ctrl        02=Left Shift
04=Left Alt         08=Left Cmd (Win)
10=Right Ctrl       20=Right Shift
40=Right Alt        80=Right Cmd (Win)
```
