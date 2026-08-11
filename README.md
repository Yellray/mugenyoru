# Mugen Yoru (無限夜)

**Mugen No Yoru (無限の夜)** - *“Infinite Night”*

The name of the project was born from its original purpose - listening to music at night, when everything around is dark and quiet, allowing all attention to be focused solely on the sound and the details within it.

Mugen Yoru is a Bluetooth receiver that receives audio wirelessly and passes it to wired headphones in a quality that allows the listener to focus primarily on the music itself.

*“Infinite Night”* is therefore a metaphor for a state in which the sense of passing time disappears, leaving only the music, the headphones, and the space created by sound.

> **Note:** The name was simplified to **Mugen Yoru**, omitting the particle **“no”**. This may make the meaning conveyed by **無限の夜** less apparent.

---

## v1.0

Revision 1.0 was created to test the Bluetooth receiver. It contains the Bluetooth module itself and an op-amp circuit that converts the differential signal to a single-ended signal. The circuit is built on a custom flexible PCB wrapped around a 3D-printed cylindrical frame. Inside the cylinder is a battery and BMS module.

<p align="center">
  <img src="documentation\images\rev1.0_front.png" width="30%">
  <img src="documentation\images\rev1.0_back.png" width="30%">
</p>

Two buttons located on the jack connector side are used to turn the device on and off, while the five buttons on the opposite side provide control over playback, track selection, and volume. 

<p align="center">
  <img src="documentation\images\rev1.0_buttons.png" width="50%">
</p>

All in all, it performs well, but due to the limited LM5532 supply voltage, the output is too weak to directly drive headphones, making the music barely audible. As a result, it can only deliver audio to other high-impedance devices, such as amplifiers.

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
