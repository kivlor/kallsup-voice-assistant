# IKEA Kallsup Voice Assistant

![IKEA Kallsup](images/kallsup.jpg)

Turning the IKEA Kallsup bluetooth speaker into a Home Assistant smart speaker with an ESP32-S3 and ESPHome.

## Order the Kallsup PCB

The PCB is made and assembled by [JLCPCB](https://jlcpcb.com), who sponsored this project. Everything you need to order it is in the [`jlcpcb`](jlcpcb) folder.

1. Go to [jlcpcb.com](https://jlcpcb.com) and upload `kallsup_gerbers.zip`.
2. Set these options, leave everything else as default:
   - Layers: 4
   - Thickness: 1.6 mm
   - Different designs: 2 (this switches it to Panel by Customer automatically)
   - Surface finish: ENIG
   - Mark on PCB: Specify a location
3. Turn on PCB Assembly and choose both sides.
4. Upload `kallsup_bom.csv` and `kallsup_cpl.csv`, check the part placements in the preview and place the order.

**Buy separately:** the through hole socket that connects the mic board to the main board isn't assembled by JLCPCB. You'll need a **Samtec HLE-103-02-L-DV-PE-BE** (J5) and to solder it on yourself.

> [!NOTE]
> See [`docs/mic-cable-conversion.md`](docs/mic-cable-conversion.md) for an analysis of this mic board connection (including a latent `MIC_SCK` routing gap at J5 pin 1 present in the current gerbers) and a verified plan for replacing the board-to-board mating with a simple short cable.

Snap the mic board off the panel, plug it into J5, then connect the Kallsup's original speaker (J2) and battery (J3).

### Flashing the PCB

Hold **B** and tap **R** to put it into download mode, plug it in over USB-C, then follow [Firmware](#firmware) using the `pcb` board. Updates after that are over WiFi.

The play button is play/pause. The Bluetooth button toggles `light.living_room`, so add `custom_button_entity: light.your_light` to the substitutions in your device file. In Home Assistant, open the device under Settings > Devices > ESPHome > Configure and turn on "Allow the device to perform Home Assistant actions". Double and long presses fire an `esphome.kallsup_pcb_button` event you can use in automations.

## Build it without the PCB

### Parts

| Part | Link |
|---|---|
| IKEA Kallsup | Your local IKEA |
| ESP32-S3 Super Mini (builds 1-2 only) | [AliExpress][supermini] |
| Waveshare ESP32-S3-Zero | [AliExpress][waveshare] |
| Seeed Studio XIAO ESP32S3 | [AliExpress][xiao] |
| MAX98357A amplifier | [AliExpress][amp] |
| INMP441 I2S microphone | [AliExpress][mic] |

You only need one of the three ESP32 boards. The Super Mini doesn't have enough PSRAM for echo cancellation, so get the Waveshare or XIAO if you want the full smart speaker.

### Wiring

All three boards use the same GPIOs.

| Signal | GPIO | Super Mini | Waveshare | XIAO |
|---|---|---|---|---|
| Mic SCK | 1 | GP1 | 1 | D0 |
| Mic WS | 2 | GP2 | 2 | D1 |
| Mic SD | 3 | GP3 | 3 | D2 |
| Amp SD | 4 | GP4 | 4 | D3 |
| Amp BCLK | 5 | GP5 | 5 | D4 |
| Amp LRC | 6 | GP6 | 6 | D5 |
| Amp DIN | 7 | GP7 | 7 | D8 |

- Amp VIN to 5V, mic VDD to 3V3 (5V will kill the mic)
- Mic L/R to GND
- All GNDs together
- Kallsup speaker to the amp's + and - terminals

## Firmware

You'll need [ESPHome](https://esphome.io) installed.

```sh
cd esphome
cp devices/secrets.example.yaml devices/secrets.yaml
```

Fill in `secrets.yaml`, then set your board and build in `devices/kallsup.yaml`:

| `audio` | Build |
|---|---|
| `speaker_only` | 1 - Speaker only |
| `raw_mic` | 2 - Smart speaker |
| `esp_aec` | 3 - Echo cancellation (Waveshare, XIAO, PCB) |
| `esp_afe` | Echo cancellation + noise suppression (Waveshare, XIAO, PCB) |

```sh
esphome run devices/kallsup.yaml
```

Then add it to Home Assistant from the ESPHome integration. The wake words are "Okay Nabu" and "Hey Kallsup".

## Training your own wake word

The "Hey Kallsup" model was trained with [`esphome/wakeword/hey_kallsup_training.ipynb`](esphome/wakeword/hey_kallsup_training.ipynb). It's based on the [microWakeWord basic training notebook](https://github.com/kahrendt/microWakeWord/blob/main/notebooks/basic_training_notebook.ipynb), modified to run on Kaggle since Colab's free tier runs out of memory.

1. Upload the notebook to [Kaggle](https://www.kaggle.com) and turn on a GPU accelerator.
2. In the Settings cell, set `TARGET_WORD` and `WAKE_WORD_NAME`. Use the test sample in step 2 to check the pronunciation, and try phonetic spellings if it sounds off.
3. Run all the steps. Training takes an hour or more.
4. Download the `.tflite` and `.json` and put them in `esphome/wakeword`.
5. Point the model path in `esphome/common/voice.yaml` at your `.json`, and set `probability_cutoff` using the test results printed at the end of training.

## Credits

Audio stack and echo cancellation from [n-IA-hane/esphome-audio-stack](https://github.com/n-IA-hane/esphome-audio-stack). Wake word trained with [microWakeWord](https://github.com/kahrendt/microWakeWord), notebook in [`esphome/wakeword`](esphome/wakeword).

[supermini]: https://s.click.aliexpress.com/e/_c2IYZk7L
[waveshare]: https://s.click.aliexpress.com/e/_c4auQnnR
[xiao]: https://s.click.aliexpress.com/e/_c33O1SK1
[amp]: https://s.click.aliexpress.com/e/_c4s6kdTR
[mic]: https://s.click.aliexpress.com/e/_c4d6fGQh
