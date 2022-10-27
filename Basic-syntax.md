# Syntax for FullFuck
**Note: For all numbers, hex is used.**

```
+               will add one to the register
-               will minus one to the register
[]              will loop the content inside [] forever
?[]             will loop the content inside [] for the value in register, also skips if register is 0
0nn[]           will loop the content inside [] for nn times, also skips if register is 0
>               will output the ASCII from the register
0nn>            will output the register to URCL port nn
%port_name%>    will output the register to URCL port portname
<               will copy ASCII input to the register
0nn<            will copy data from URCL port nn to the register
%port_name%>    will copy data from URCL port portname to the register
?<              will pop stack to register
?>              will push a register to the stack
$               will get the current loop counter (loop counter counts down to 1)
```

## Port names
The most used ports is these:
- TEXT
- NUMB
- HEX

For graphics, these are used:
- X
- Y
- COLOR

See more on [here](https://github.com/ModPunchtree/URCL/releases/download/V1.5.0/URCL.V1.5.0.pdf) of page 77.