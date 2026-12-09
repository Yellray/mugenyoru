# Mugen Yoru (無限夜)

**Mugen No Yoru (無限の夜)** - *“Infinite Night”*

The name of the project was born from its original purpose - listening to music at night, when everything around is dark and quiet, allowing all attention to be focused solely on the sound and the details within it.

Mugen Yoru is a Bluetooth receiver that receives audio wirelessly and passes it to wired headphones in a quality that allows the listener to focus primarily on the music itself.

*“Infinite Night”* is therefore a metaphor for a state in which the sense of passing time disappears, leaving only the music, the headphones, and the space created by sound.

> **Note:** The name was simplified to **Mugen Yoru**, omitting the particle **“no”**. This may make the meaning conveyed by **無限の夜** less apparent.

---

## Revision 1.0

*Initial hardware prototype*

Revision 1.0 was developed to evaluate the Bluetooth audio receiver and its associated analog circuitry.

The prototype consists of:

- A Bluetooth audio receiver module.
- An LM5532-based op-amp circuit for differential-to-single-ended signal conversion.
- A flexible PCB wrapped around a 3D-printed cylindrical frame.

### Hardware

The electronics are assembled on a flexible PCB designed to wrap around the cylindrical enclosure. The battery and BMS module are housed inside the structure.

### Device Overview

<p align="center">
  <img src="documentation/images/rev1.0_front.png" width="20%" alt="Revision 1.0 front view">
  <img src="documentation/images/rev1.0_back.png" width="20%" alt="Revision 1.0 rear view">
</p>

<p align="center">
  <i>Front and rear views of the Revision 1.0 prototype.</i>
</p>

### User Interface

The device features seven physical buttons distributed across two sides of the enclosure.

- **Power controls:** Two buttons located near the audio jack connector are used to control the device's power.
- **Playback controls:** Five buttons on the opposite side provide playback, track selection, and volume control.

<p align="center">
  <img src="documentation/images/rev1.0_buttons.png" width="35%" alt="Revision 1.0 button layout">
</p>

<p align="center">
  <i>Physical button arrangement.</i>
</p>

### Performance and Limitations

The initial prototype successfully demonstrates Bluetooth audio reception and differential-to-single-ended signal conversion.

However, testing revealed a limitation in the analog output stage. Due to the available supply voltage, the LM5532-based circuit cannot provide sufficient output level to directly drive headphones.

As a result, the output is too weak for practical headphone use, although it can be used with external audio equipment, such as an amplifier.

---

## v2.0 objectives

- add DSP
- add support for headset buttons
- add support for headset microphone
- add phisical volume controll
- add onboard BMS
- deal with hissing noise
- deal with need for supply insulation for bt receiver
- deal with need for +-15V supply for LM5532

### additional

- add haptic engine for feedback
- add amoled display
- maintain AVRCP data
- add second audio output
- add additional effect control (intensity for 3D audio or low freq)
- add second onboard microphone
