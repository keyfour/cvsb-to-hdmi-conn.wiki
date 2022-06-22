Welcome to the cvsb-to-hdmi-conn wiki!

## ADV7401

ADV7401 is 10-bit integrated multiformat [SDTV](https://en.wikipedia.org/wiki/Standard-definition_television)/[HDTV](https://en.wikipedia.org/wiki/High-definition_television) video decoder and RGB graphics digitizer from Analog Devices.

### Formats

#### Input

- 12 analog input channels [CVBS](https://en.wikipedia.org/wiki/Composite_video), [S-VIDEO](https://en.wikipedia.org/wiki/S-Video), [YPrPb](https://en.wikipedia.org/wiki/YPbPr), [SCART](https://en.wikipedia.org/wiki/SCART#RGB_overlays) (RGB + CVBS) graphics RGB,
- 4 10-bit ADCs for enabling true 8-bit video decoder

![Input](assets/adv7401_input.png)

- 8-bit CVBS data from digital tuner
- 24-bit RGB input data from DVI Rx chip
- 24-bit 4:4:4, 16-bit 4:2:2 525i, 625i, 525p, 625p, 1080i, 720p, VGA to SXGA @ 60 Hz input data from HDMI Rx chip

![Digital Input](assets/adv7401_dig_input.png)

### Pinout

![Pinout](assets/adv7401_pinout.png)
