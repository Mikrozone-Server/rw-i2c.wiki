Welcome to the rw-i2c wiki!


Použitie rw-i2c:

`rw-i2c -r -b bus [-c chip_address] [-l size] -f filename`
`rw-i2c -w -b bus [-c chip_address] -s start_addr [-l size] [-f filename]`

Ak nie je zadaný chip_address, použije sa hodnota 0x50
Súbor filename musí existovať

Príklad - načítanie 512 byte z pamäti s adresou 0x50 zo zbernice č.1 a uloženie obsahu do súboru outfile.bin:
`rw-i2c -r -b 1 -c 0x50 -l 512 -f outfile.bin`

Príklad - zápis obsahu súboru infile.bin o dĺžke 512 byte do pamäti s adresou 0x50 na zbernici č.1, pričom zapisovať sa bude od adresy 0x00:
`rw-i2c -r -b 1 -c 0x50 -s 0x00 -l 512 -f infile.bin`
