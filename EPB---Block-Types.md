# Block types

The following sections show differences in block type identifiers between the block count list and the block matrix. Under each heading comes the block count list and then, in a code block, comes the block matrix. The bit mask used for decoding the matrix uses the following letters:
* x - Unknown
* v - Variant
* u - Unknown
* r - Rotation code
* b - Block type

## Armored Window Blocks L

0x0469=1129: 21

                          xxvvvvvuuuuuuuuurrrrrbbbbbbbbbbb
    C6030002 | 0x020003c6 00000010000000000000001111000110 |        2 (   1,    0,    1): Rot=PzPy Unknown2=0x200 Type= (0x03c6=966) Variant= (0x01=1)
    C7030002 | 0x020003c7 00000010000000000000001111000111 |        3 (   2,    0,    1): Rot=PzPy Unknown2=0x200 Type= (0x03c7=967) Variant= (0x01=1)
    C8030002 | 0x020003c8 00000010000000000000001111001000 |        4 (   4,    0,    1): Rot=PzPy Unknown2=0x200 Type= (0x03c8=968) Variant= (0x01=1)
    D1030002 | 0x020003d1 00000010000000000000001111010001 |        5 (   5,    0,    1): Rot=PzPy Unknown2=0x200 Type= (0x03d1=977) Variant= (0x01=1)
    D2030002 | 0x020003d2 00000010000000000000001111010010 |        6 (   6,    0,    1): Rot=PzPy Unknown2=0x200 Type= (0x03d2=978) Variant= (0x01=1)
    D3030002 | 0x020003d3 00000010000000000000001111010011 |        7 (   7,    0,    1): Rot=PzPy Unknown2=0x200 Type= (0x03d3=979) Variant= (0x01=1)
    D4030002 | 0x020003d4 00000010000000000000001111010100 |        8 (   8,    0,    1): Rot=PzPy Unknown2=0x200 Type= (0x03d4=980) Variant= (0x01=1)
    DA030002 | 0x020003da 00000010000000000000001111011010 |        9 (   9,    0,    1): Rot=PzPy Unknown2=0x200 Type= (0x03da=986) Variant= (0x01=1)
    D5030002 | 0x020003d5 00000010000000000000001111010101 |       10 (  10,    0,    1): Rot=PzPy Unknown2=0x200 Type= (0x03d5=981) Variant= (0x01=1)
    D6030002 | 0x020003d6 00000010000000000000001111010110 |       11 (  11,    0,    1): Rot=PzPy Unknown2=0x200 Type= (0x03d6=982) Variant= (0x01=1)
    D7030002 | 0x020003d7 00000010000000000000001111010111 |       12 (  12,    0,    1): Rot=PzPy Unknown2=0x200 Type= (0x03d7=983) Variant= (0x01=1)
    D8030002 | 0x020003d8 00000010000000000000001111011000 |       13 (  13,    0,    1): Rot=PzPy Unknown2=0x200 Type= (0x03d8=984) Variant= (0x01=1)
    D9030002 | 0x020003d9 00000010000000000000001111011001 |       14 (  14,    0,    1): Rot=PzPy Unknown2=0x200 Type= (0x03d9=985) Variant= (0x01=1)
    A5040002 | 0x020004a5 00000010000000000000010010100101 |       15 (  15,    0,    1): Rot=PzPy Unknown2=0x200 Type= (0x04a5=1189) Variant= (0x01=1)
    A3040002 | 0x020004a3 00000010000000000000010010100011 |       16 (  16,    0,    1): Rot=PzPy Unknown2=0x200 Type= (0x04a3=1187) Variant= (0x01=1)
    B3040002 | 0x020004b3 00000010000000000000010010110011 |       17 (  17,    0,    1): Rot=PzPy Unknown2=0x200 Type= (0x04b3=1203) Variant= (0x01=1)
    B4040002 | 0x020004b4 00000010000000000000010010110100 |       18 (  18,    0,    1): Rot=PzPy Unknown2=0x200 Type= (0x04b4=1204) Variant= (0x01=1)
    B5040002 | 0x020004b5 00000010000000000000010010110101 |       19 (  19,    0,    1): Rot=PzPy Unknown2=0x200 Type= (0x04b5=1205) Variant= (0x01=1)
    B6040002 | 0x020004b6 00000010000000000000010010110110 |       20 (  20,    0,    1): Rot=PzPy Unknown2=0x200 Type= (0x04b6=1206) Variant= (0x01=1)
    B7040002 | 0x020004b7 00000010000000000000010010110111 |       21 (  21,    0,    1): Rot=PzPy Unknown2=0x200 Type= (0x04b7=1207) Variant= (0x01=1)
    B8040002 | 0x020004b8 00000010000000000000010010111000 |       22 (  22,    0,    1): Rot=PzPy Unknown2=0x200 Type= (0x04b8=1208) Variant= (0x01=1)

## Cargo Box Blocks 

0x0111=273: 1, 0x043a=1082: 1, 0x0439=1081: 1, 0x043c=1084: 1

                          xxvvvvvuuuuuuuuurrrrrbbbbbbbbbbb
    11010000 | 0x00000111 00000000000000000000000100010001 |        2 (   1,    0,    0): Rot=PzPy Unknown2=0x000 Type= (0x0111=273) Variant= (0x00=0)
    3A040000 | 0x0000043a 00000000000000000000010000111010 |        3 (   3,    0,    0): Rot=PzPy Unknown2=0x000 Type= (0x043a=1082) Variant= (0x00=0)
    39040000 | 0x00000439 00000000000000000000010000111001 |        4 (   5,    0,    0): Rot=PzPy Unknown2=0x000 Type= (0x0439=1081) Variant= (0x00=0)
    3C040000 | 0x0000043c 00000000000000000000010000111100 |        5 (   7,    0,    0): Rot=PzPy Unknown2=0x000 Type= (0x043c=1084) Variant= (0x00=0)

## Devices (Single variant) 

0x022e=558: 1, 0x0103=259: 1, 0x0104=260: 1, 0x0107=263: 1, 0x0116=278: 1, 0x0123=291: 1, 0x014b=331: 1, 0x014f=335: 1, 0x01d4=468: 1, 0x01d5=469: 1, 0x01f2=498: 1, 0x0234=564: 1, 0x0247=583: 1, 0x0248=584: 1, 0x028d=653: 1, 0x02ae=686: 1, 0x02ca=714: 1, 0x02cd=717: 1, 0x030d=781: 1, 0x03c0=960: 1, 0x03c2=962: 1, 0x02d8=728: 1, 0x02d4=724: 1

                          xxvvvvvuuuuuuuuurrrrrbbbbbbbbbbb
    2E0A0000 | 0x00000a2e 00000000000000000000101000101110 |        1 (   0,    0,    1): Rot=PxPy Unknown2=0x000 Type= (0x022e=558) Variant= (0x00=0)
    03010000 | 0x00000103 00000000000000000000000100000011 |        2 (   1,    0,    1): Rot=PzPy Unknown2=0x000 Type= (0x0103=259) Variant= (0x00=0)
    04010000 | 0x00000104 00000000000000000000000100000100 |        3 (   2,    0,    1): Rot=PzPy Unknown2=0x000 Type= (0x0104=260) Variant= (0x00=0)
    07010000 | 0x00000107 00000000000000000000000100000111 |        4 (   3,    0,    1): Rot=PzPy Unknown2=0x000 Type= (0x0107=263) Variant= (0x00=0)
    16010080 | 0x80000116 10000000000000000000000100010110 |        5 (   5,    0,    1): Rot=PzPy Unknown2=0x000 Type= (0x0116=278) Variant= (0x00=0)
    23010000 | 0x00000123 00000000000000000000000100100011 |        6 (   6,    0,    1): Rot=PzPy Unknown2=0x000 Type= (0x0123=291) Variant= (0x00=0)
    4B010000 | 0x0000014b 00000000000000000000000101001011 |        7 (   7,    0,    1): Rot=PzPy Unknown2=0x000 Type= (0x014b=331) Variant= (0x00=0)
    4F010000 | 0x0000014f 00000000000000000000000101001111 |        8 (   9,    0,    1): Rot=PzPy Unknown2=0x000 Type= (0x014f=335) Variant= (0x00=0)
    D4010000 | 0x000001d4 00000000000000000000000111010100 |        9 (  10,    0,    1): Rot=PzPy Unknown2=0x000 Type= (0x01d4=468) Variant= (0x00=0)
    D5010180 | 0x800101d5 10000000000000010000000111010101 |       10 (  12,    0,    1): Rot=PzPy Unknown2=0x001 Type= (0x01d5=469) Variant= (0x00=0)
    F2010180 | 0x800101f2 10000000000000010000000111110010 |       11 (  15,    0,    1): Rot=PzPy Unknown2=0x001 Type= (0x01f2=498) Variant= (0x00=0)
    34A20080 | 0x8000a234 10000000000000001010001000110100 |       12 (  16,    0,    1): Rot=NxPz Unknown2=0x000 Type= (0x0234=564) Variant= (0x00=0)
    47020180 | 0x80010247 10000000000000010000001001000111 |       13 (  17,    0,    1): Rot=PzPy Unknown2=0x001 Type= (0x0247=583) Variant= (0x00=0)
    48020180 | 0x80010248 10000000000000010000001001001000 |       14 (  18,    0,    1): Rot=PzPy Unknown2=0x001 Type= (0x0248=584) Variant= (0x00=0)
    8DA20080 | 0x8000a28d 10000000000000001010001010001101 |       15 (  19,    0,    1): Rot=NxPz Unknown2=0x000 Type= (0x028d=653) Variant= (0x00=0)
    AE020000 | 0x000002ae 00000000000000000000001010101110 |       16 (  20,    0,    1): Rot=PzPy Unknown2=0x000 Type= (0x02ae=686) Variant= (0x00=0)
    CA020080 | 0x800002ca 10000000000000000000001011001010 |       17 (  22,    0,    1): Rot=PzPy Unknown2=0x000 Type= (0x02ca=714) Variant= (0x00=0)
    CD020000 | 0x000002cd 00000000000000000000001011001101 |       18 (  23,    0,    1): Rot=PzPy Unknown2=0x000 Type= (0x02cd=717) Variant= (0x00=0)
    0D030000 | 0x0000030d 00000000000000000000001100001101 |       19 (  24,    0,    1): Rot=PzPy Unknown2=0x000 Type= (0x030d=781) Variant= (0x00=0)
    C0030080 | 0x800003c0 10000000000000000000001111000000 |       20 (  26,    0,    1): Rot=PzPy Unknown2=0x000 Type= (0x03c0=960) Variant= (0x00=0)
    C2030180 | 0x800103c2 10000000000000010000001111000010 |       21 (  27,    0,    1): Rot=PzPy Unknown2=0x001 Type= (0x03c2=962) Variant= (0x00=0)
    D8020000 | 0x000002d8 00000000000000000000001011011000 |       22 (  28,    0,    1): Rot=PzPy Unknown2=0x000 Type= (0x02d8=728) Variant= (0x00=0)
    D4020000 | 0x000002d4 00000000000000000000001011010100 |       23 (  30,    0,    1): Rot=PzPy Unknown2=0x000 Type= (0x02d4=724) Variant= (0x00=0)

## Heavy Window Blocks

0x060e=1550: 1, 0x060f=1551: 1, 0x0610=1552: 1, 0x0611=1553: 1, 0x0612=1554: 1, 0x0613=1555: 1

                          xxvvvvvuuuuuuuuurrrrrbbbbbbbbbbb
    0E060000 | 0x0000060e 00000000000000000000011000001110 |        2 (   1,    0,    0): Rot=PzPy Unknown2=0x000 Type= (0x060e=1550) Variant= (0x00=0)
    0F060000 | 0x0000060f 00000000000000000000011000001111 |        3 (   2,    0,    0): Rot=PzPy Unknown2=0x000 Type= (0x060f=1551) Variant= (0x00=0)
    10060000 | 0x00000610 00000000000000000000011000010000 |        4 (   3,    0,    0): Rot=PzPy Unknown2=0x000 Type= (0x0610=1552) Variant= (0x00=0)
    11060000 | 0x00000611 00000000000000000000011000010001 |        5 (   4,    0,    0): Rot=PzPy Unknown2=0x000 Type= (0x0611=1553) Variant= (0x00=0)
    12060000 | 0x00000612 00000000000000000000011000010010 |        6 (   5,    0,    0): Rot=PzPy Unknown2=0x000 Type= (0x0612=1554) Variant= (0x00=0)
    13060000 | 0x00000613 00000000000000000000011000010011 |        7 (   6,    0,    0): Rot=PzPy Unknown2=0x000 Type= (0x0613=1555) Variant= (0x00=0)

## Stairs Blocks 

0x02a0=672: 1, 0x02a1=673: 1, 0x01cd=461: 1, 0x0465=1125: 3, 0x0466=1126: 1

                          xxvvvvvuuuuuuuuurrrrrbbbbbbbbbbb
    A0020000 | 0x000002a0 00000000000000000000001010100000 |        2 (   1,    0,    1): Rot=PzPy Unknown2=0x000 Type="Stairs Blocks" (0x02a0=672) Variant="Stairs Wedge" (0x00=0)
    A1020000 | 0x000002a1 00000000000000000000001010100001 |        3 (   2,    0,    1): Rot=PzPy Unknown2=0x000 Type="Stairs Blocks" (0x02a1=673) Variant="Stairs Wedge Long" (0x00=0)
    CD010000 | 0x000001cd 00000000000000000000000111001101 |        4 (   3,    0,    1): Rot=PzPy Unknown2=0x000 Type="Stairs Blocks" (0x01cd=461) Variant="Stairs Freestanding" (0x00=0)
    65040000 | 0x00000465 00000000000000000000010001100101 |        5 (   4,    0,    1): Rot=PzPy Unknown2=0x000 Type="Stairs Blocks" (0x0465=1125) Variant="Stairs Wedge (texturable)" (0x00=0)
    65040002 | 0x02000465 00000010000000000000010001100101 |        6 (   5,    0,    1): Rot=PzPy Unknown2=0x200 Type="Stairs Blocks" (0x0465=1125) Variant="Stairs Corner - right (texturable)" (0x01=1)
    65040004 | 0x04000465 00000100000000000000010001100101 |        7 (   6,    0,    1): Rot=PzPy Unknown2=0x000 Type="Stairs Blocks" (0x0465=1125) Variant="Stairs Corner - left (texturable)" (0x02=2)
    66040000 | 0x00000466 00000000000000000000010001100110 |        8 (   7,    0,    1): Rot=PzPy Unknown2=0x000 Type="Stairs Blocks" (0x0466=1126) Variant="Stairs Wedge 2 (texturable)" (0x00=0)

## Stairs Block Concrete

0x05a1=1441: 3, 0x05a2=1442: 1

                          xxvvvvvuuuuuuuuurrrrrbbbbbbbbbbb
    A1050000 | 0x000005a1 00000000000000000000010110100001 |        2 (   1,    0,    1): Rot=PzPy Unknown2=0x000 Type= (0x05a1=1441) Variant= (0x00=0)
    A1050002 | 0x020005a1 00000010000000000000010110100001 |        3 (   2,    0,    1): Rot=PzPy Unknown2=0x200 Type= (0x05a1=1441) Variant= (0x01=1)
    A1050004 | 0x040005a1 00000100000000000000010110100001 |        4 (   3,    0,    1): Rot=PzPy Unknown2=0x000 Type= (0x05a1=1441) Variant= (0x02=2)
    A2050000 | 0x000005a2 00000000000000000000010110100010 |        5 (   4,    0,    1): Rot=PzPy Unknown2=0x000 Type= (0x05a2=1442) Variant= (0x00=0)

## Stairs Blocks Wood

0x05a4=1444: 3, 0x05a5=1445: 1

                          xxvvvvvuuuuuuuuurrrrrbbbbbbbbbbb
    A4050000 | 0x000005a4 00000000000000000000010110100100 |        2 (   1,    0,    1): Rot=PzPy Unknown2=0x000 Type= (0x05a4=1444) Variant= (0x00=0)
    A4050002 | 0x020005a4 00000010000000000000010110100100 |        3 (   2,    0,    1): Rot=PzPy Unknown2=0x200 Type= (0x05a4=1444) Variant= (0x01=1)
    A4050004 | 0x040005a4 00000100000000000000010110100100 |        4 (   3,    0,    1): Rot=PzPy Unknown2=0x000 Type= (0x05a4=1444) Variant= (0x02=2)
    A5050000 | 0x000005a5 00000000000000000000010110100101 |        5 (   4,    0,    1): Rot=PzPy Unknown2=0x000 Type= (0x05a5=1445) Variant= (0x00=0)

## Steel Block L 

0x0193=403: 32, 0x0194=404: 31

                          xxvvvvvuuuuuuuuurrrrrbbbbbbbbbbb
    93010000 | 0x00000193 00000000000000000000000110010011 |        2 (   1,    0,    0): Rot=PzPy Unknown2=0x000 Type="Steel Blocks L" (0x0193=403) Variant="Cube" (0x00=0)
    93010002 | 0x02000193 00000010000000000000000110010011 |        3 (   2,    0,    0): Rot=PzPy Unknown2=0x200 Type="Steel Blocks L" (0x0193=403) Variant="Cut Corner" (0x01=1)
    93010004 | 0x04000193 00000100000000000000000110010011 |        4 (   3,    0,    0): Rot=PzPy Unknown2=0x000 Type="Steel Blocks L" (0x0193=403) Variant="Corner Long A" (0x02=2)
    93010006 | 0x06000193 00000110000000000000000110010011 |        5 (   4,    0,    0): Rot=PzPy Unknown2=0x200 Type="Steel Blocks L" (0x0193=403) Variant="Corner Long B" (0x03=3)
    93010008 | 0x08000193 00001000000000000000000110010011 |        6 (   5,    0,    0): Rot=PzPy Unknown2=0x000 Type="Steel Blocks L" (0x0193=403) Variant="Corner Long C" (0x04=4)
    9301000A | 0x0a000193 00001010000000000000000110010011 |        7 (   6,    0,    0): Rot=PzPy Unknown2=0x200 Type="Steel Blocks L" (0x0193=403) Variant="Corner Long D" (0x05=5)
    9301000C | 0x0c000193 00001100000000000000000110010011 |        8 (   7,    0,    0): Rot=PzPy Unknown2=0x000 Type="Steel Blocks L" (0x0193=403) Variant="Corner Large A" (0x06=6)
    9301000E | 0x0e000193 00001110000000000000000110010011 |        9 (   8,    0,    0): Rot=PzPy Unknown2=0x200 Type="Steel Blocks L" (0x0193=403) Variant="Corner" (0x07=7)
    93010010 | 0x10000193 00010000000000000000000110010011 |       10 (   9,    0,    0): Rot=PzPy Unknown2=0x000 Type="Steel Blocks L" (0x0193=403) Variant="Ramp Bottom" (0x08=8)
    93010012 | 0x12000193 00010010000000000000000110010011 |       11 (  10,    0,    0): Rot=PzPy Unknown2=0x200 Type="Steel Blocks L" (0x0193=403) Variant="Ramp Top" (0x09=9)
    93010014 | 0x14000193 00010100000000000000000110010011 |       12 (  11,    0,    0): Rot=PzPy Unknown2=0x000 Type="Steel Blocks L" (0x0193=403) Variant="Slope" (0x0a=10)
    93010016 | 0x16000193 00010110000000000000000110010011 |       13 (  12,    0,    0): Rot=PzPy Unknown2=0x200 Type="Steel Blocks L" (0x0193=403) Variant="Curved Corner" (0x0b=11)
    93010018 | 0x18000193 00011000000000000000000110010011 |       14 (  13,    0,    0): Rot=PzPy Unknown2=0x000 Type="Steel Blocks L" (0x0193=403) Variant="Round Cut Corner" (0x0c=12)
    9301001A | 0x1a000193 00011010000000000000000110010011 |       15 (  14,    0,    0): Rot=PzPy Unknown2=0x200 Type="Steel Blocks L" (0x0193=403) Variant="Round Corner" (0x0d=13)
    9301001C | 0x1c000193 00011100000000000000000110010011 |       16 (  15,    0,    0): Rot=PzPy Unknown2=0x000 Type="Steel Blocks L" (0x0193=403) Variant="Round Corner Long" (0x0e=14)
    9301001E | 0x1e000193 00011110000000000000000110010011 |       17 (  16,    0,    0): Rot=PzPy Unknown2=0x200 Type="Steel Blocks L" (0x0193=403) Variant="Round Slope" (0x0f=15)
    93010020 | 0x20000193 00100000000000000000000110010011 |       18 (  17,    0,    0): Rot=PzPy Unknown2=0x000 Type="Steel Blocks L" (0x0193=403) Variant="Cylinder" (0x10=16)
    93010022 | 0x22000193 00100010000000000000000110010011 |       19 (  18,    0,    0): Rot=PzPy Unknown2=0x200 Type="Steel Blocks L" (0x0193=403) Variant="Inward Corner" (0x11=17)
    93010024 | 0x24000193 00100100000000000000000110010011 |       20 (  19,    0,    0): Rot=PzPy Unknown2=0x000 Type="Steel Blocks L" (0x0193=403) Variant="Inward Round Slope" (0x12=18)
    93010026 | 0x26000193 00100110000000000000000110010011 |       21 (  20,    0,    0): Rot=PzPy Unknown2=0x200 Type="Steel Blocks L" (0x0193=403) Variant="Inward Curved Corner" (0x13=19)
    93010028 | 0x28000193 00101000000000000000000110010011 |       22 (  21,    0,    0): Rot=PzPy Unknown2=0x000 Type="Steel Blocks L" (0x0193=403) Variant="Round Slope Edge Inward" (0x14=20)
    9301002A | 0x2a000193 00101010000000000000000110010011 |       23 (  22,    0,    0): Rot=PzPy Unknown2=0x200 Type="Steel Blocks L" (0x0193=403) Variant="Cylinder End A" (0x15=21)
    9301002C | 0x2c000193 00101100000000000000000110010011 |       24 (  23,    0,    0): Rot=PzPy Unknown2=0x000 Type="Steel Blocks L" (0x0193=403) Variant="Cylinder End B" (0x16=22)
    9301002E | 0x2e000193 00101110000000000000000110010011 |       25 (  24,    0,    0): Rot=PzPy Unknown2=0x200 Type="Steel Blocks L" (0x0193=403) Variant="Cylinder End C" (0x17=23)
    93010030 | 0x30000193 00110000000000000000000110010011 |       26 (  25,    0,    0): Rot=PzPy Unknown2=0x000 Type="Steel Blocks L" (0x0193=403) Variant="Ramp Wedge Top" (0x18=24)
    93010032 | 0x32000193 00110010000000000000000110010011 |       27 (  26,    0,    0): Rot=PzPy Unknown2=0x200 Type="Steel Blocks L" (0x0193=403) Variant="Round 4 Way Connector" (0x19=25)
    93010034 | 0x34000193 00110100000000000000000110010011 |       28 (  27,    0,    0): Rot=PzPy Unknown2=0x000 Type="Steel Blocks L" (0x0193=403) Variant="Round Slope Edge" (0x1a=26)
    93010036 | 0x36000193 00110110000000000000000110010011 |       29 (  28,    0,    0): Rot=PzPy Unknown2=0x200 Type="Steel Blocks L" (0x0193=403) Variant="Corner Large B" (0x1b=27)
    93010038 | 0x38000193 00111000000000000000000110010011 |       30 (  29,    0,    0): Rot=PzPy Unknown2=0x000 Type="Steel Blocks L" (0x0193=403) Variant="Corner Large C" (0x1c=28)
    9301003A | 0x3a000193 00111010000000000000000110010011 |       31 (  30,    0,    0): Rot=PzPy Unknown2=0x200 Type="Steel Blocks L" (0x0193=403) Variant="Corner Large D" (0x1d=29)
    9301003C | 0x3c000193 00111100000000000000000110010011 |       32 (  31,    0,    0): Rot=PzPy Unknown2=0x000 Type="Steel Blocks L" (0x0193=403) Variant="Corner Long E" (0x1e=30)
    9301003E | 0x3e000193 00111110000000000000000110010011 |       33 (  32,    0,    0): Rot=PzPy Unknown2=0x200 Type="Steel Blocks L" (0x0193=403) Variant="Pyramid A" (0x1f=31)
    94010000 | 0x00000194 00000000000000000000000110010100 |       34 (  33,    0,    0): Rot=PzPy Unknown2=0x000 Type="Steel Blocks L" (0x0194=404) Variant="Wall" (0x00=0)
    94010002 | 0x02000194 00000010000000000000000110010100 |       35 (  34,    0,    0): Rot=PzPy Unknown2=0x200 Type="Steel Blocks L" (0x0194=404) Variant="Wall L-shape" (0x01=1)
    94010004 | 0x04000194 00000100000000000000000110010100 |       36 (  35,    0,    0): Rot=PzPy Unknown2=0x000 Type="Steel Blocks L" (0x0194=404) Variant="Thin Slope" (0x02=2)
    94010006 | 0x06000194 00000110000000000000000110010100 |       37 (  36,    0,    0): Rot=PzPy Unknown2=0x200 Type="Steel Blocks L" (0x0194=404) Variant="Thin Corner" (0x03=3)
    94010008 | 0x08000194 00001000000000000000000110010100 |       38 (  37,    0,    0): Rot=PzPy Unknown2=0x000 Type="Steel Blocks L" (0x0194=404) Variant="Sloped Wall" (0x04=4)
    9401000A | 0x0a000194 00001010000000000000000110010100 |       39 (  38,    0,    0): Rot=PzPy Unknown2=0x200 Type="Steel Blocks L" (0x0194=404) Variant="Sloped Wall Bottom (right)" (0x05=5)
    9401000C | 0x0c000194 00001100000000000000000110010100 |       40 (  39,    0,    0): Rot=PzPy Unknown2=0x000 Type="Steel Blocks L" (0x0194=404) Variant="Sloped Wall Top (right)" (0x06=6)
    9401000E | 0x0e000194 00001110000000000000000110010100 |       41 (  40,    0,    0): Rot=PzPy Unknown2=0x200 Type="Steel Blocks L" (0x0194=404) Variant="Sloped Wall Bottom (left)" (0x07=7)
    94010010 | 0x10000194 00010000000000000000000110010100 |       42 (  41,    0,    0): Rot=PzPy Unknown2=0x000 Type="Steel Blocks L" (0x0194=404) Variant="Sloped Wall Top (left)" (0x08=8)
    94010012 | 0x12000194 00010010000000000000000110010100 |       43 (  42,    0,    0): Rot=PzPy Unknown2=0x200 Type="Steel Blocks L" (0x0194=404) Variant="Round Corner Thin" (0x09=9)
    94010014 | 0x14000194 00010100000000000000000110010100 |       44 (  43,    0,    0): Rot=PzPy Unknown2=0x000 Type="Steel Blocks L" (0x0194=404) Variant="Round Slope Thin" (0x0a=10)
    94010016 | 0x16000194 00010110000000000000000110010100 |       45 (  44,    0,    0): Rot=PzPy Unknown2=0x200 Type="Steel Blocks L" (0x0194=404) Variant="Round Cut Corner Thin" (0x0b=11)
    94010018 | 0x18000194 00011000000000000000000110010100 |       46 (  45,    0,    0): Rot=PzPy Unknown2=0x000 Type="Steel Blocks L" (0x0194=404) Variant="Round Slope Edge Thin" (0x0c=12)
    9401001A | 0x1a000194 00011010000000000000000110010100 |       47 (  46,    0,    0): Rot=PzPy Unknown2=0x200 Type="Steel Blocks L" (0x0194=404) Variant="Round Corner Long Thin" (0x0d=13)
    9401001C | 0x1c000194 00011100000000000000000110010100 |       48 (  47,    0,    0): Rot=PzPy Unknown2=0x000 Type="Steel Blocks L" (0x0194=404) Variant="Corner Round Thin 2" (0x0e=14)
    9401001E | 0x1e000194 00011110000000000000000110010100 |       49 (  48,    0,    0): Rot=PzPy Unknown2=0x200 Type="Steel Blocks L" (0x0194=404) Variant="Corner Thin 2" (0x0f=15)
    94010020 | 0x20000194 00100000000000000000000110010100 |       50 (  49,    0,    0): Rot=PzPy Unknown2=0x000 Type="Steel Blocks L" (0x0194=404) Variant="Wall 3 Corner" (0x10=16)
    94010022 | 0x22000194 00100010000000000000000110010100 |       51 (  50,    0,    0): Rot=PzPy Unknown2=0x200 Type="Steel Blocks L" (0x0194=404) Variant="Wall Half" (0x11=17)
    94010024 | 0x24000194 00100100000000000000000110010100 |       52 (  51,    0,    0): Rot=PzPy Unknown2=0x000 Type="Steel Blocks L" (0x0194=404) Variant="Cube Half" (0x12=18)
    94010026 | 0x26000194 00100110000000000000000110010100 |       53 (  52,    0,    0): Rot=PzPy Unknown2=0x200 Type="Steel Blocks L" (0x0194=404) Variant="Ramp Top Double" (0x13=19)
    94010028 | 0x28000194 00101000000000000000000110010100 |       54 (  53,    0,    0): Rot=PzPy Unknown2=0x000 Type="Steel Blocks L" (0x0194=404) Variant="Ramp Bottom A" (0x14=20)
    9401002A | 0x2a000194 00101010000000000000000110010100 |       55 (  54,    0,    0): Rot=PzPy Unknown2=0x200 Type="Steel Blocks L" (0x0194=404) Variant="Ramp Bottom B" (0x15=21)
    9401002C | 0x2c000194 00101100000000000000000110010100 |       56 (  55,    0,    0): Rot=PzPy Unknown2=0x000 Type="Steel Blocks L" (0x0194=404) Variant="Ramp Bottom C" (0x16=22)
    9401002E | 0x2e000194 00101110000000000000000110010100 |       57 (  56,    0,    0): Rot=PzPy Unknown2=0x200 Type="Steel Blocks L" (0x0194=404) Variant="Ramp Wedge Bottom" (0x17=23)
    94010030 | 0x30000194 00110000000000000000000110010100 |       58 (  57,    0,    0): Rot=PzPy Unknown2=0x000 Type="Steel Blocks L" (0x0194=404) Variant="Beam" (0x18=24)
    94010032 | 0x32000194 00110010000000000000000110010100 |       59 (  58,    0,    0): Rot=PzPy Unknown2=0x200 Type="Steel Blocks L" (0x0194=404) Variant="Cylinder Thin" (0x19=25)
    94010034 | 0x34000194 00110100000000000000000110010100 |       60 (  59,    0,    0): Rot=PzPy Unknown2=0x000 Type="Steel Blocks L" (0x0194=404) Variant="Cylinder Thin T Joint" (0x1a=26)
    94010036 | 0x36000194 00110110000000000000000110010100 |       61 (  60,    0,    0): Rot=PzPy Unknown2=0x200 Type="Steel Blocks L" (0x0194=404) Variant="Cylinder Thin Curved" (0x1b=27)
    94010038 | 0x38000194 00111000000000000000000110010100 |       62 (  61,    0,    0): Rot=PzPy Unknown2=0x000 Type="Steel Blocks L" (0x0194=404) Variant="Cylinder Fence Bottom" (0x1c=28)
    9401003A | 0x3a000194 00111010000000000000000110010100 |       63 (  62,    0,    0): Rot=PzPy Unknown2=0x200 Type="Steel Blocks L" (0x0194=404) Variant="Cylinder Fence Top" (0x1d=29)
    9401003C | 0x3c000194 00111100000000000000000110010100 |       64 (  63,    0,    0): Rot=PzPy Unknown2=0x000 Type="Steel Blocks L" (0x0194=404) Variant="Slope Half" (0x1e=30)

## Truss Blocks

0x0433=1075: 14

                          xxvvvvvuuuuuuuuurrrrrbbbbbbbbbbb
    A0010002 | 0x020001a0 00000010000000000000000110100000 |        2 (   1,    0,    0): Rot=PzPy Unknown2=0x200 Type="Truss Blocks" (0x01a0=416) Variant= (0x01=1)
    C1020002 | 0x020002c1 00000010000000000000001011000001 |        3 (   2,    0,    0): Rot=PzPy Unknown2=0x200 Type="Truss Blocks" (0x02c1=705) Variant= (0x01=1)
    C0020002 | 0x020002c0 00000010000000000000001011000000 |        4 (   3,    0,    0): Rot=PzPy Unknown2=0x200 Type="Truss Blocks" (0x02c0=704) Variant= (0x01=1)
    83050002 | 0x02000583 00000010000000000000010110000011 |        5 (   4,    0,    0): Rot=PzPy Unknown2=0x200 Type="Truss Blocks" (0x0583=1411) Variant= (0x01=1)
    80050002 | 0x02000580 00000010000000000000010110000000 |        6 (   5,    0,    0): Rot=PzPy Unknown2=0x200 Type="Truss Blocks" (0x0580=1408) Variant= (0x01=1)
    81050002 | 0x02000581 00000010000000000000010110000001 |        7 (   6,    0,    0): Rot=PzPy Unknown2=0x200 Type="Truss Blocks" (0x0581=1409) Variant= (0x01=1)
    7F050002 | 0x0200057f 00000010000000000000010101111111 |        8 (   7,    0,    0): Rot=PzPy Unknown2=0x200 Type="Truss Blocks" (0x057f=1407) Variant= (0x01=1)
    82050002 | 0x02000582 00000010000000000000010110000010 |        9 (   8,    0,    0): Rot=PzPy Unknown2=0x200 Type="Truss Blocks" (0x0582=1410) Variant= (0x01=1)
    7E050002 | 0x0200057e 00000010000000000000010101111110 |       10 (   9,    0,    0): Rot=PzPy Unknown2=0x200 Type="Truss Blocks" (0x057e=1406) Variant= (0x01=1)
    84050002 | 0x02000584 00000010000000000000010110000100 |       11 (  10,    0,    0): Rot=PzPy Unknown2=0x200 Type="Truss Blocks" (0x0584=1412) Variant= (0x01=1)
    85050002 | 0x02000585 00000010000000000000010110000101 |       12 (  11,    0,    0): Rot=PzPy Unknown2=0x200 Type="Truss Blocks" (0x0585=1413) Variant= (0x01=1)
    86050002 | 0x02000586 00000010000000000000010110000110 |       13 (  12,    0,    0): Rot=PzPy Unknown2=0x200 Type="Truss Blocks" (0x0586=1414) Variant= (0x01=1)
    87050002 | 0x02000587 00000010000000000000010110000111 |       14 (  13,    0,    0): Rot=PzPy Unknown2=0x200 Type="Truss Blocks" (0x0587=1415) Variant= (0x01=1)
    88050002 | 0x02000588 00000010000000000000010110001000 |       15 (  14,    0,    0): Rot=PzPy Unknown2=0x200 Type="Truss Blocks" (0x0588=1416) Variant= (0x01=1)

## Walkway & Railings

0x0374=884: 1, 0x0375=885: 1, 0x02a4=676: 1, 0x014e=334: 1, 0x014d=333: 1, 0x02b3=691: 1, 0x02b4=692: 1, 0x02a9=681: 1, 0x02aa=682: 1, 0x04a7=1191: 1, 0x04c9=1225: 1, 0x04c7=1223: 1, 0x04c5=1221: 1, 0x04ab=1195: 1, 0x04a9=1193: 1

                          xxvvvvvuuuuuuuuurrrrrbbbbbbbbbbb
    74030000 | 0x00000374 00000000000000000000001101110100 |        2 (   1,    0,    0): Rot=PzPy Unknown2=0x000 Type="Walkway & Railing Blocks" (0x0374=884) Variant="Walkway" (0x00=0)
    75030000 | 0x00000375 00000000000000000000001101110101 |        3 (   2,    0,    0): Rot=PzPy Unknown2=0x000 Type="Walkway & Railing Blocks" (0x0375=885) Variant="Walkway Slope 2" (0x00=0)
    A4020000 | 0x000002a4 00000000000000000000001010100100 |        4 (   3,    0,    0): Rot=PzPy Unknown2=0x000 Type="Walkway & Railing Blocks" (0x02a4=676) Variant="Walkway Slope" (0x00=0)
    4E010000 | 0x0000014e 00000000000000000000000101001110 |        5 (   4,    0,    0): Rot=PzPy Unknown2=0x000 Type="Walkway & Railing Blocks" (0x014e=334) Variant="Railing" (0x00=0)
    4D010000 | 0x0000014d 00000000000000000000000101001101 |        6 (   5,    0,    0): Rot=PzPy Unknown2=0x000 Type="Walkway & Railing Blocks" (0x014d=333) Variant="Railing Diagonal" (0x00=0)
    B3020000 | 0x000002b3 00000000000000000000001010110011 |        7 (   6,    0,    0): Rot=PzPy Unknown2=0x000 Type="Walkway & Railing Blocks" (0x02b3=691) Variant="Railing Slope (left)" (0x00=0)
    B4020000 | 0x000002b4 00000000000000000000001010110100 |        8 (   7,    0,    0): Rot=PzPy Unknown2=0x000 Type="Walkway & Railing Blocks" (0x02b4=692) Variant="Railing Slope (right)" (0x00=0)
    A9020000 | 0x000002a9 00000000000000000000001010101001 |        9 (   8,    0,    0): Rot=PzPy Unknown2=0x000 Type="Walkway & Railing Blocks" (0x02a9=681) Variant="Railing L-Shape" (0x00=0)
    AA020000 | 0x000002aa 00000000000000000000001010101010 |       10 (   9,    0,    0): Rot=PzPy Unknown2=0x000 Type="Walkway & Railing Blocks" (0x02aa=682) Variant="Railing Round" (0x00=0)
    A7040000 | 0x000004a7 00000000000000000000010010100111 |       11 (  10,    0,    0): Rot=PzPy Unknown2=0x000 Type="Walkway & Railing Blocks" (0x04a7=1191) Variant="Glass Railing" (0x00=0)
    C9040000 | 0x000004c9 00000000000000000000010011001001 |       12 (  11,    0,    0): Rot=PzPy Unknown2=0x000 Type="Walkway & Railing Blocks" (0x04c9=1225) Variant="Glass Railing Diagonal" (0x00=0)
    C7040000 | 0x000004c7 00000000000000000000010011000111 |       13 (  12,    0,    0): Rot=PzPy Unknown2=0x000 Type="Walkway & Railing Blocks" (0x04c7=1223) Variant="Glass Railing Slope (left)" (0x00=0)
    C5040000 | 0x000004c5 00000000000000000000010011000101 |       14 (  13,    0,    0): Rot=PzPy Unknown2=0x000 Type="Walkway & Railing Blocks" (0x04c5=1221) Variant="Glass Railing Slope (right)" (0x00=0)
    AB040000 | 0x000004ab 00000000000000000000010010101011 |       15 (  14,    0,    0): Rot=PzPy Unknown2=0x000 Type="Walkway & Railing Blocks" (0x04ab=1195) Variant="Glass Railing L-Shape" (0x00=0)
    A9040000 | 0x000004a9 00000000000000000000010010101001 |       16 (  15,    0,    0): Rot=PzPy Unknown2=0x000 Type="Walkway & Railing Blocks" (0x04a9=1193) Variant="Glass Railing Round" (0x00=0)

## Window Blocks

0x0468=1128: 21

                          xxvvvvvuuuuuuuuurrrrrbbbbbbbbbbb
    02030002 | 0x02000302 00000010000000000000001100000010 |        2 (   1,    0,    1): Rot=PzPy Unknown2=0x200 Type="Window Blocks L" (0x0302=770) Variant="Vertical 1x1" (0x01=1)
    1C030002 | 0x0200031c 00000010000000000000001100011100 |        3 (   2,    0,    1): Rot=PzPy Unknown2=0x200 Type="Window Blocks L" (0x031c=796) Variant="Vertical 1x2" (0x01=1)
    1E030002 | 0x0200031e 00000010000000000000001100011110 |        4 (   4,    0,    1): Rot=PzPy Unknown2=0x200 Type="Window Blocks L" (0x031e=798) Variant="Vertical 2x2" (0x01=1)
    03030002 | 0x02000303 00000010000000000000001100000011 |        5 (   5,    0,    1): Rot=PzPy Unknown2=0x200 Type="Window Blocks L" (0x0303=771) Variant="Slope 1x1" (0x01=1)
    21030002 | 0x02000321 00000010000000000000001100100001 |        6 (   6,    0,    1): Rot=PzPy Unknown2=0x200 Type="Window Blocks L" (0x0321=801) Variant="Slope 1x2" (0x01=1)
    23030002 | 0x02000323 00000010000000000000001100100011 |        7 (   7,    0,    1): Rot=PzPy Unknown2=0x200 Type="Window Blocks L" (0x0323=803) Variant="Side 1x1" (0x01=1)
    25030002 | 0x02000325 00000010000000000000001100100101 |        8 (   8,    0,    1): Rot=PzPy Unknown2=0x200 Type="Window Blocks L" (0x0325=805) Variant="Side 1x2" (0x01=1)
    31030002 | 0x02000331 00000010000000000000001100110001 |        9 (   9,    0,    1): Rot=PzPy Unknown2=0x200 Type="Window Blocks L" (0x0331=817) Variant="Side 2 1x2" (0x01=1)
    27030002 | 0x02000327 00000010000000000000001100100111 |       10 (  10,    0,    1): Rot=PzPy Unknown2=0x200 Type="Window Blocks L" (0x0327=807) Variant="Corner 1x1" (0x01=1)
    29030002 | 0x02000329 00000010000000000000001100101001 |       11 (  11,    0,    1): Rot=PzPy Unknown2=0x200 Type="Window Blocks L" (0x0329=809) Variant="Corner 1x2" (0x01=1)
    2B030002 | 0x0200032b 00000010000000000000001100101011 |       12 (  12,    0,    1): Rot=PzPy Unknown2=0x200 Type="Window Blocks L" (0x032b=811) Variant="Round Vertical" (0x01=1)
    2D030002 | 0x0200032d 00000010000000000000001100101101 |       13 (  13,    0,    1): Rot=PzPy Unknown2=0x200 Type="Window Blocks L" (0x032d=813) Variant="Round Corner" (0x01=1)
    2F030002 | 0x0200032f 00000010000000000000001100101111 |       14 (  14,    0,    1): Rot=PzPy Unknown2=0x200 Type="Window Blocks L" (0x032f=815) Variant="Round Side" (0x01=1)
    A1040002 | 0x020004a1 00000010000000000000010010100001 |       15 (  15,    0,    1): Rot=PzPy Unknown2=0x200 Type="Window Blocks L" (0x04a1=1185) Variant="Vertical L-Shape" (0x01=1)
    9F040002 | 0x0200049f 00000010000000000000010010011111 |       16 (  16,    0,    1): Rot=PzPy Unknown2=0x200 Type="Window Blocks L" (0x049f=1183) Variant="Vertical Corner" (0x01=1)
    AD040002 | 0x020004ad 00000010000000000000010010101101 |       17 (  17,    0,    1): Rot=PzPy Unknown2=0x200 Type="Window Blocks L" (0x04ad=1197) Variant="Round Corner Thin" (0x01=1)
    AE040002 | 0x020004ae 00000010000000000000010010101110 |       18 (  18,    0,    1): Rot=PzPy Unknown2=0x200 Type="Window Blocks L" (0x04ae=1198) Variant="Connector A" (0x01=1)
    AF040002 | 0x020004af 00000010000000000000010010101111 |       19 (  19,    0,    1): Rot=PzPy Unknown2=0x200 Type="Window Blocks L" (0x04af=1199) Variant="Connector B" (0x01=1)
    B0040002 | 0x020004b0 00000010000000000000010010110000 |       20 (  20,    0,    1): Rot=PzPy Unknown2=0x200 Type="Window Blocks L" (0x04b0=1200) Variant="Round Corner Long" (0x01=1)
    B1040002 | 0x020004b1 00000010000000000000010010110001 |       21 (  21,    0,    1): Rot=PzPy Unknown2=0x200 Type="Window Blocks L" (0x04b1=1201) Variant="Round Corner Edge" (0x01=1)
    B2040002 | 0x020004b2 00000010000000000000010010110010 |       22 (  22,    0,    1): Rot=PzPy Unknown2=0x200 Type="Window Blocks L" (0x04b2=1202) Variant="Corner Thin" (0x01=1)

