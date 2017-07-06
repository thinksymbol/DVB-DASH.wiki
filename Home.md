Welcome to the DVB-DASH wiki!

## MPEG DASH
### Overview
   One of the most popular streaming protocols, the others are Smooth Streaming and Http Live Streaming. MPEG DASH has a lot of contents and is very complicated as a result of trying to unify Smooth Streaming and Http Live Streaming.

## DVB DASH
   [DVB DASH](https://www.dvb.org/resources/public/standards/a168_dvb-dash.pdf) is produced by Join Technical Committee Broadcast of the European Broadcasting Union, CENELEC and the European Telecommunications Standards Institute.

### Scope
  The delivery of TV content via HTTP adaptive streaming.
. A profile of the features defined in MPEG DASH specification, largely based on the ISBFF live profile defined by MPEG
. Constraints on the sizes or complexity of various parameters defined in the MPEG DASH
. A selection of the video and audio codes from the DVB toolbox that are technically appropriate with MPEG DASH constraints and/or requirements for the use of these, without mandating any particular codec.
. Using MPEG Common Encryption for the content delivered according to the present document.
. Use of TTML subtitles with MPEG DASH
. Requirements on Player behaviour needed to give inter-operable presentation of services.

### DVB Profile of MPEG-DASH
   The DVB Profile of MPEG-DASH, known as an "interoperability point" by MPEG, is based on the mergine of the ISO/IEC 23009-1[1], ISO Base media file format live profile and ISO Base Media file format On Demand profile. In addition it includes "xlink" but only in combination with the actuate property set to "onLoad"
    The DVB profile excludes multiplexed representations, segment list addressing and "xlink" with the actuate property set to "onRequest".
    The URN(Uniform Resource Name) for the profile (MPEG Interoperability Point) shall be "urn:dvb:dash:profile:dvb-dash:2014".

### Media Presentation Description Constraints



   