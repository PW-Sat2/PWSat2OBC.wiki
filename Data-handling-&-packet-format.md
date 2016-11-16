# Data storage
All experiments data are stored in non-volatile FLASH memory connected via SPI bus to OBC.

Storage is made with yaffs file system, providing abstraction layer of files in memory.

Each file is data from experiment or HK data (e.g. SunS experiment).

# Radio frame
Maximum allowed payload to be send via AX.25 frame is 235 bytes, therefore is is necessary to provide mechanism to split experiment data into frames, which can be send to GS, as well as later discarded/retransmitted.

## Frame format
PW-Sat2 frame was derived from CCSDS space packet protocol: [Link](https://public.ccsds.org/Pubs/133x0b1c2.pdf).

Each file inside memory will be assigned unique APID (application ID), and within the file each 235-byte block will be assigned unique SEQ (Sequence counter). This leads to assumption that each 235-byte block in memory will be addressable and accessible from GS.

<table>
  <tr>
    <td colspan="2" align="center">header</td>
    <td align="center">data</td>
  </tr>
  <tr>
    <td align="center">APID</td>
    <td align="center">SEQ</td>
    <td></td>
  </tr>
  <tr>
    <td align="center"><i>6 bits</i></td>
    <td align="center"><i>18 bits</i></td>
    <td align="center"><i>1856 bits</i></td>
  </tr>
</table>

## Data storage limit
Each FLASH bank is 16 MB. At this stage is it sure that on PLD board there will be no more than 8 memory banks. This leads to value of 128 MB accessible memory from OBC. Therfore, there is a limit of 571139 blocks in memory, which is ~ 2^19.

Communication window is thought to be about 6 minutes long. With data rate of about 9600 bit/s and overhead of ~10% (AX.25) is was calculated that amount of data which could be send within one window is ~380 kB.

## APID and SEQ bit-lengths
Is is assumed that number of files will be less than 64 - so the number of 6 bits for APID was fixed.

The length of SEQ is just filling remaining bytes. 10 bits would be to less for one file (245 kB limit), so the value of 18 bits was chosen.

# Data