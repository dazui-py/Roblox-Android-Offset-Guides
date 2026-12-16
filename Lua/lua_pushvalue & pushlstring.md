# lua_pushvalue / lua_pushlstring
string `stack overflow`

```asm
.rodata:00000000003AD1BC aStackOverflow  db 'stack overflow',0   ; DATA XREF: sub_230AEBD:loc_230AF6A↓o
.rodata:00000000003AD1BC                                         ; sub_230B823:loc_230B8BC↓o ...
```

first xref is lua_pushvalue, so it's 0x230AEBD, second xref is lua_pushlstring, so it's 0x23B823
