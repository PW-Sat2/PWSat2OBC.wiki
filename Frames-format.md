## Downlink
PW-Sat2 frame was derived from CCSDS space packet protocol: [Link](https://public.ccsds.org/Pubs/133x0b1c2.pdf).

Each file inside memory will be assigned unique APID (application ID), and within the file each 235-byte block will be assigned unique SEQ (Sequence counter). This leads to assumption that each 235-byte block in memory will be addressable and accessible from GS.

APID and SEQ will be added to each frame transmitted via radiolink to make identification and merging possible on ground:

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

## Uplink 

|Security code | APID | Payload|
|----------------|--------|----------|
|32 bits | 18 bits (*TBC*) | 1550 bits|
---------------------------------------

* Security code acts as authentication token that allows OBC to discard frames unauthorized ground station. That will be embedded into code and kept in secret. 
* APID identifies type of telecommand being sent.
* Telecommands which carries more data that can fit in payload of single frame will contain sequence number inside payload field. As that type of telecommands are rare it is not necessary to handle that situation on low level as it can be solved on per telecommand basis
