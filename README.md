# 8xOUT Studio RCA — Raspberry Pi 5 installation guide

## QuickStart

![Top of the 8xOUT Studio RCA showing the mode switch, MASTER trimmer and numbered RCA pairs](assets/rca-top.jpg)

1. With the Raspberry Pi 5 unplugged, align both rows of the 40-pin GPIO connector and fit the board.
2. Set the switch to **FIXED** in the middle. Connect RCA **1 and 2** to line inputs and turn down your powered speakers or amplifier. FIXED applies 0 dB of DAC attenuation.
3. Boot **64-bit Raspberry Pi OS**. Update the system and reboot. [Raspberry Pi OS update instructions](https://www.raspberrypi.com/documentation/computers/os.html#update-your-current-raspberry-pi-software)

```sh
sudo apt update
sudo apt full-upgrade
sudo reboot
```

Raspberry Pi OS includes the HiFiBerry DAC8x overlay. The factory-programmed HAT is detected automatically at boot. Run `aplay -l` and look for `sndrpihifiberry [snd_rpi_hifiberry_dac8x]`.

### First sound

```sh
speaker-test -D hw:CARD=sndrpihifiberry,DEV=0 -c 8 -r 48000 -F S32_LE -t sine -f 997 -S 2 -s 1
```

This plays a quiet tone on **RCA 1**. For one pass through all eight outputs, replace `-s 1` with `-l 1`. Add 1 to the printed index to get the RCA number. Press **Ctrl+C** to stop. If `aplay` or `speaker-test` is missing, run `sudo apt install alsa-utils`. [ALSA speaker-test manual](https://manpages.debian.org/trixie/alsa-utils/speaker-test.1.en.html)

## Connections and level control

Facing the RCA sockets, the pairs run left to right as **1/2, 3/4, 5/6 and 7/8**. White is odd and red is even. Each socket carries one unbalanced line output. For normal playback, select the DAC8x device in your player or DSP software.

![Front view of the four RCA pairs, with white sockets above red sockets](assets/rca-front.jpg)

| Switch position | Mode | Level control |
| --- | --- | --- |
| Middle | **FIXED** | Set the volume in your player or connected equipment. |
| Bottom | **POT** | Use the MASTER trimmer to adjust all eight channels together. |
| Top | **PI CTRL** | Reserved for software-controlled operation. Use FIXED for initial setup. |

[Switch and trimmer close-up](assets/rca-controls.jpg) · [Underside](assets/rca-bottom.jpg) · [Side view](assets/rca-side.jpg)

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| DAC8x is missing from `aplay -l` | Check that Raspberry Pi OS is up to date. Shut down and unplug the Pi before checking GPIO alignment, then reboot with the board fitted. |
| DAC8x appears and there is no sound | Select FIXED, connect RCA 1 to a line input, and try the tone above. Check the receiver input and volume. |
| ALSA reports `Device or resource busy` | Close the player using the DAC8x device and retry. |
