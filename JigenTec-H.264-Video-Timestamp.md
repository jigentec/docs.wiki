# Overview
In order to achieve protocol-agnostic latency estimation for H.264 video delivery, we insert the timestamp information directly into the H.264 bitstream. This document describes the insertion of such a timestamp as an _user data unregistered SEI message_ defined in Annex D.1.7 section of the [H.264 specification](https://www.itu.int/rec/dologin_pub.asp?lang=e&id=T-REC-H.264.2-201602-I!!PDF-E&type=items). When JigenTec's video monitoring detects the presence of this timestamp information, it will proceed to derive the network latency of video packet transmission.

# Payload Format
The payload of the timestamp SEI message is a 64-bit unsigned integer in big-endian byte order that contains the Unix time in microseconds. Each user data unregistered SEI message is identified by an UUID sequence. In the case of JigenTec's timestamp, the UUID is `7627DFE0-4924-4084-B98D-F2C9444B8E98`, or when represented in C byte array:
```
static const uint8_t uuid[] = {
    0x76, 0x27, 0xDF, 0xE0, 0x49, 0x24, 0x40, 0x84,
    0xB9, 0x8D, 0xF2, 0xC9, 0x44, 0x4B, 0x8E, 0x98,
};
```
An example of a JigenTec timestamp SEI NAL containing the Unix timestamp `1616614807910000` (Wednesday, March 24, 2021 7:40:07.910 PM):
```
06 05 18 76 27 df e0 49 24 40 84 b9 8d f2 c9 44 4b 8e 98 00 05 be 4d 77 5d 36 70 80
```
- `06` is the NAL header with lower 5 bits indicating that it's a SEI
- `05` is the SEI payload type indicating it's of type user data unregistered
- `18` is the payload length indicating the payload is 24 bytes, including the UUID and the 64-bit timestamp
- `76 27 df e0 49 24 40 84 b9 8d f2 c9 44 4b 8e 98` is the UUID mentioned above indicating it contains a timestamp
- `00 05 be 4d 77 5d 36 70` is the 64-bit value containing the timestamp `1616614807910000`
- `80` is the padding byte

# Position of SEI NAL
The timestamp SEI messages should be inserted before each IDR NAL unit, and after all AUD, SPS, PPS, and other SEI NAL units.

# Example
The following is an example of an FLV frame containing SEI timestamp NAL inserted before the IDR NAL:

![example1](https://raw.githubusercontent.com/jigentec/docs/main/2021-03-25T05%3A53%3A21%2C380757552%2B08%3A00.png?token=AC5DOSDWSNYJK56HTB53T5DAMTXX2)

The first Access Unit Delimiter (AUD) NAL with AVCC length prefix:

![AUD](https://raw.githubusercontent.com/jigentec/docs/main/2021-03-25T05%3A33%3A58%2C012144969%2B08%3A00.png?token=AC5DOSEGDUCYMW6EFQQIYCDAMTV32)

Sequence Parameter Set (SPS) NAL with AVCC length prefix:

![SPS](https://raw.githubusercontent.com/jigentec/docs/main/2021-03-25T05%3A30%3A01%2C929847025%2B08%3A00.png?token=AC5DOSBTFU42IHEDKGVKEXDAMTWCU)

Picture Parameter Set (PPS) NAL with AVCC length prefix:

![PPS](https://raw.githubusercontent.com/jigentec/docs/main/2021-03-25T05%3A50%3A57%2C760741398%2B08%3A00.png?token=AC5DOSFTYQ2O5U34JYO2X43AMTXQC)

SEI (Buffering Period) NAL with AVCC length prefix:

![SEI (Buffering Period)](https://raw.githubusercontent.com/jigentec/docs/main/2021-03-25T05%3A43%3A47%2C636937163%2B08%3A00.png?token=AC5DOSHCLCUBKZKH4MEGEATAMTWUU)

JigenTec Timestamp SEI (User Unregistered Data) NAL with AVCC length prefix:

![SEI (User Unregistered Data)](https://raw.githubusercontent.com/jigentec/docs/main/2021-03-25T05%3A31%3A52%2C296705023%2B08%3A00.png?token=AC5DOSHIC5PSTU3ZSWXTODTAMTWZU)

...and finally the IDR NAL with AVCC length prefix:

![IDR](https://raw.githubusercontent.com/jigentec/docs/main/2021-03-25T05%3A32%3A37%2C178789726%2B08%3A00.png?token=AC5DOSDTVY2L762HMJXRCBDAMTW4O)