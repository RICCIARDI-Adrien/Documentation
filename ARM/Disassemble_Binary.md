# Désassembler un binaire ARM

```
arm-none-eabi-objdump -D -bbinary -marm -Mforce-thumb Firmware.bin > Firmware.asm
```
Testé sur du Cortex-M3, d'où le `-Mforce-thumb`.

Source : https://www.silabs.com/community/mcu/32-bit/knowledge-base.entry.html/2017/03/22/disassembling_cortex-RgEY
