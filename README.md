# L4A6ZG Audio Shield

Adds guitar input & headphone output functionality for DSP applications. SPI/I2C and GPIO expansion ports are also available for external display and control. An optional [2.4" SPI display module](https://www.amazon.com/dp/B0GW29KWS9) plugs directly into the top of the board. Pin connections are listed directly on the PCB.

![PCB](https://github.com/cbermud3/L4A6ZG-AudioShield/blob/main/hardware/images/pcb_top.png)

### Input Buffer Circuit

To prevent signal loading and high-frequency attenuation, the MCP601 converts the guitar’s high-impedance signal to a low-impedance signal with a 1.65V bias. The MCP601 is powered via 5V to raise the limit of the common-mode input voltage range. Frequency Response Analysis confirms that the gain of the signal does not exceed 0.03dB relative to unity gain from 100Hz to 100kHz.

![FRA](https://github.com/cbermud3/L4A6ZG-AudioShield/blob/main/analysis/buffer_fra.png)

### SGTL5000XNBA3

The SGTL5000 Audio Codec receives the low-impedance signal from the buffer circuit at a 1.65V bias. It exchanges audio samples with the STM32 via I2S, which supplies the codec appropriate audio clocks and codec configuration over I2C. The codec also has an integrated headphone amplifier capable of delivering up to 62.5mW into 16Ω loads. HP_VGND must be isolated from system GND.
