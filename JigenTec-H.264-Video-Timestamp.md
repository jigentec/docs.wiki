# Overview
In order to achieve protocol-agnostic latency estimation for H.264 video delivery, we insert the timestamp information directly into the H.264 bitstream. This document describes the inserting of such a timestamp as an _user data unregistered SEI message_ as defined in Annex D.1.7 section of the [H.264 specification](https://www.itu.int/rec/dologin_pub.asp?lang=e&id=T-REC-H.264.2-201602-I!!PDF-E&type=items).

# Location of Message