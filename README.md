**Download:** [DeadHandSim-0.9.4-macos-arm64.zip](https://github.com/vaderhatt/DeadHandSim/releases/latest/download/DeadHandSim-0.9.4-macos-arm64.zip) (Mac with Apple silicon, macOS 27 or later). The download contains the application and the plug-ins for Audio Unit and VST3 hosts.

**Support the project:** Dead Hand Sim is free. If you like it, you can make a donation: [paypal.me/IvanVetrohonov](https://paypal.me/IvanVetrohonov). A donation is voluntary. It buys no product and no service.

**License:** freeware. You may use and share the application free of charge if you name the author. You must not sell or change it. See [LICENSE.md](LICENSE.md).

# Dead Hand Sim User's Manual

Dead Hand Sim is a real-time simulator of the Dead Hand guitar tube preamplifier. This manual uses Simplified Technical English.

Created by Ivan Vetrohonov. The Dead Hand preamplifier and the Dead Hand Sim application are not for sale.

## 1 Introduction and safety

### 1.1 What Dead Hand Sim does

Dead Hand Sim runs on a Mac. It receives the signal of an electric guitar and makes the sound of the Dead Hand preamplifier. It sends the sound to headphones or to monitor speakers.

The window shows a drawn front panel. The panel has a display, five tone encoders, one NAV encoder, and four buttons. Below the panel is a strip of window controls.

The application has 3 channels, 6 sounds, 8 cabinets, a power amplifier section, 6 effects, a tuner, and presets.

### 1.2 Safety messages

This manual uses three types of safety message.

WARNING: A WARNING tells you about a hazard that can cause injury.

CAUTION: A CAUTION tells you about a hazard that can cause damage to equipment or loss of data.

NOTE: A NOTE gives extra information.

**WARNING: DECREASE THE VOLUME BEFORE YOU PUT ON THE HEADPHONES. HIGH SOUND LEVELS CAN CAUSE INJURY TO YOUR EARS.**

**WARNING: DECREASE THE VOLUME BEFORE YOU CHANGE A CHANNEL, A VARIANT, A CABINET, THE DRIVE, OR THE POWER AMP SATURATION. THE SOUND LEVEL CAN INCREASE IMMEDIATELY.**

**WARNING: MOVE THE GUITAR AWAY FROM THE MONITOR SPEAKERS WHEN THE SOUND HOWLS. FEEDBACK CAN BE VERY LOUD AND CAN CAUSE INJURY TO YOUR EARS.**

**CAUTION: DO NOT CONNECT A LOUDSPEAKER OUTPUT OF AN AMPLIFIER TO THE INPUT OF THE AUDIO INTERFACE. THE HIGH VOLTAGE CAN CAUSE DAMAGE TO THE INTERFACE.**

**CAUTION: DECREASE THE GAIN OF THE AUDIO INTERFACE IF THE ADC CLIP LAMP COMES ON. A CLIPPED INPUT GIVES BAD SOUND, AND THE IN TRIM SLIDER CANNOT CORRECT IT.**

NOTE: Feedback is a loud howl. It occurs when the sound of the monitor speakers goes back into the guitar pickups. Headphones prevent feedback.

### 1.3 Glossary

Each term has one meaning in this manual.

| Term | Meaning |
|---|---|
| Application | The Dead Hand Sim program. |
| Panel | The drawn front panel at the top of the window. |
| Display | The drawn screen on the panel. It shows the home screen, the menus, and the tuner. |
| Encoder | A round control. You turn it, push it, or hold it. |
| LED ring | The ring of 12 LEDs around an encoder. It shows the value of the encoder. |
| Marker | One LED on a LED ring. It shows a second value of the encoder. |
| Channel | One of CLEAN, OVERDRIVE, or DISTORTION. |
| Variant | A sound inside a channel. CLEAN has 2 variants. OVERDRIVE has 1. DISTORTION has 3. |
| Sound | One channel with one variant. The application has 6 sounds. |
| Preset | A stored set of the settings of all 6 sounds. |
| Cabinet | A model of a guitar speaker cabinet. |
| Impulse response | A short audio file that holds the sound of a cabinet. The short name is IR. |
| Push | Select a control and release the mouse button immediately. |
| Hold | Select a control and keep the mouse button down. |
| Turn | Change the value of a control. Drag up or down on it, or scroll on it. |
| Select | Move the pointer to an item and push it. |

## 2 Requirements

| Item | Requirement |
|---|---|
| Computer | A Mac with Apple silicon. |
| Operating system | macOS 27 or later. |
| Audio interface | Use an audio interface with an instrument input. |
| Output | Headphones or monitor speakers. |
| Guitar cable | A cable for the instrument input of the audio interface. |

NOTE: An Intel Mac cannot run the application.

NOTE: You can use the built-in audio of the Mac for a first test. The sound quality and the delay are better with an audio interface.

## 3 Installation and first start

The application is not notarized. macOS shows a warning at the first start. Do the procedure in this section one time.

### 3.1 Install the application

1. Download the file `DeadHandSim-0.9.4-macos-arm64.zip`.
2. Open the file. macOS makes a folder. The folder contains the Dead Hand Sim application, the two plug-ins, and the license.
3. Move the Dead Hand Sim application to the Applications folder.

### 3.2 First start

1. Open the Dead Hand Sim application in the Applications folder.
2. Read the macOS warning. The warning says that macOS cannot verify the application.
3. Close the warning.
4. Open System Settings.
5. Select Privacy & Security.
6. Scroll down to the Security section.
7. Find the message about Dead Hand Sim.
8. Select "Open Anyway".
9. If macOS asks for authentication, do the authentication.
10. Select Open in the next window.
11. Select Allow when macOS asks for access to the audio input.

NOTE: macOS uses the word "microphone" for all audio inputs. The application does not record sound. The application uses the input to receive your guitar.

If you do not select Allow, the application runs with no input. The strip shows the message "Microphone access denied". To correct this, do these steps:

1. Select Open Microphone Settings... in the strip.
2. Turn on the switch for Dead Hand Sim.
3. Select Retry audio in the strip.

### 3.3 Connect the equipment

1. Decrease the volume of the monitor speakers or the headphones to the minimum.
2. Connect the guitar to the instrument input of the audio interface.
3. Connect the audio interface to the Mac.
4. Connect the headphones or the monitor speakers to the output of the audio interface.
5. Open the application.
6. Do the audio setup in section 5.

## 4 The window

### 4.1 Layout

The window has two parts. The panel is at the top. The strip with the window controls is below the panel.

### 4.2 The panel

| Part | Function |
|---|---|
| Display | Shows the state of the application. |
| GAIN | Encoder for the preamplifier gain. |
| BASS | Encoder for the bass tone. |
| MID | Encoder for the middle tone. |
| TREBLE | Encoder for the treble tone. |
| VOLUME | Encoder for the output level. |
| NAV | Encoder for the display menus. |
| CLEAN | Button for the CLEAN channel. |
| OVERDRIVE | Button for the OVERDRIVE channel. |
| DISTORTION | Button for the DISTORTION channel. |
| FX LOOP | Button for the FX LOOP. The lamp of the button is on when the FX LOOP is on. The default is off. |

The lit channel button shows the active channel. The shade of the lamp and 1 to 3 small dots show the variant. The filled dot is the active variant.

### 4.3 How to operate the controls with the mouse

| Action | Result |
|---|---|
| Drag up or down on an encoder | Increases or decreases the value. |
| Scroll on an encoder | Increases or decreases the value. |
| Hold Shift while you turn | Makes the steps smaller. |
| Push an encoder | Starts the push function. |
| Hold an encoder | Starts the hold function. |

Scroll direction: two fingers up on a trackpad increase the value. This is true for all settings of the Mac.

A full turn of a knob is 10 units. The value range of all tone encoders is 0 to 10. A drag of 250 pixels covers the full range. The knob sensitivity changes the scroll speed (see 4.6).

### 4.4 The display

The display shows the home screen when you do not use a menu. After you move a control, the display shows a large readout of the value for 2 seconds.

The home screen shows these items:

- the name of the preset
- the channel and the variant
- the cabinet, with the text "CAB" and its name
- the tags of the effects
- the PA tag with "6L6" or "EL34" when the power amp saturation is on
- the hints "NAV: EFFECTS" and "HOLD: MENU"

You can use the mouse on the display. Select a row to enter it. Scroll on a row to change its value. Right-click the display, or push the Esc key, to go back one level.

The display returns to the home screen after 30 seconds without use. The quick effects row returns after 5 seconds. The tuner and the rename screen stay open.

### 4.5 The NAV encoder and the menus

| Action | Result on the home screen | Result in a menu |
|---|---|---|
| Turn | No function. | Moves the selection, or changes a value. |
| Push | Opens the quick effects row. | Enters the selected row, or accepts. |
| Hold more than 0.5 s | Opens the MENU. | Same as push. |

The MENU has these rows: PRESETS, AUDIO, CALIBRATION, CABINET IR, EFFECTS, FOOTSWITCH, TUNER, POWER AMP, ABOUT, and < EXIT. Select < BACK or < EXIT to go back.

To change a value in a menu, do these steps:

1. Turn the NAV encoder to the row.
2. Push the NAV encoder. The row is now in edit mode.
3. Turn the NAV encoder to change the value.
4. Push the NAV encoder to accept the value.

The quick effects row shows 6 tiles: CMP, GATE, CHO, FLG, DLY, and REV. Turn NAV to select a tile. Push NAV to switch the effect on or off. Hold NAV for more than 0.5 seconds to open the page of the effect.

### 4.6 The Settings window

Select Settings... in the Dead Hand Sim menu, or push Cmd and the comma key. The Settings window has these items:

| Item | Range | Default |
|---|---|---|
| Buttons (footswitch) | 1 to 6 | 3 |
| Button 1 to Button 6 | A function for each button (see section 13) | See section 13 |
| Knob sensitivity | Low, Medium, High | Low |

Knob sensitivity changes how far you scroll for a full turn of an encoder. On a trackpad the full range needs 700 pixels (Low), 450 pixels (Medium), or 250 pixels (High). Shift makes the steps 4 times smaller.

### 4.7 The strip under the panel

| Control | Function |
|---|---|
| Input | Selects the input device. The default is the system default. |
| Ch | Selects the input channel of the device. |
| Output | Selects the output device. The default is the system default. |
| Buffer | Selects the buffer size: 32, 64, 128, 256, or 512 frames. |
| Oversampling | Selects 1x, 2x, 4x, or 8x. The default is 1x (no oversampling). |
| Guitar full scale | Selects the full-scale voltage of the input (see section 5). |
| In trim | Slider for the input level. Range: -24 dB to +24 dB. |
| Out trim | Slider for the output level. Range: -30 dB to +6 dB. |
| In meter | Shows the peak voltage of the input signal. |
| Out meter | Shows the output level in dB. |
| ADC CLIP | Red lamp. It shows that the input of the audio interface clips. |
| OUT CLIP | Red lamp. It shows that the output is at full scale or that the engine has too much load. |
| Calibrate... | Starts the calibration of the input level. |
| Retry audio | Starts the audio again after an error. It shows only when needed. |
| Open Microphone Settings... | Opens the macOS setting for the audio input. It shows only when needed. |
| Cabinet IR | List of cabinets and IR files. |
| On | Switches the cabinet on or off for the active sound. |
| Bypass all | Switches off the cabinet in all sounds. |
| Trim silence | Removes silence at the start of an IR file. The default is off. |
| Normalise | Sets the level of an IR file to a standard level. The default is on. |
| Cab response... | Shows the frequency response of the selected cabinet. |
| FX buttons | Six buttons: Compressor, Noise Gate, Chorus, Flanger, Delay, Reverb. |
| Edit... | Opens a window with the sliders of the effects. |

To clear a clip lamp, select the lamp.

The strip also shows two lines of text. The first line shows the CPU load, the latency, the sample rate, the buffer size, the oversampling, and the count of fallbacks. The second line shows the audio status and the names of the devices.

## 5 Audio setup and calibration

### 5.1 Select the devices

1. Decrease the VOLUME to 0.
2. Select the input device in the Input list.
3. Select the channel of your guitar input in the Ch list.
4. Select the output device in the Output list.
5. Select the Buffer size.
6. Select the Oversampling.

You can also make these settings in the AUDIO menu on the display. The rows are INPUT, IN CHANNEL, OUTPUT, BUFFER, and OVERSAMPLING. Push a row, turn NAV, and push NAV again to apply the value.

The application sets the audio device to 48 kHz. If the device does not accept 48 kHz, the application uses the own rate of the device.

### 5.2 Buffer and oversampling

A small buffer gives a short delay. A small buffer needs more CPU power. If the sound has dropouts, increase the buffer size.

Oversampling decreases the unwanted high-frequency components that distortion can make. It increases the CPU load. The value 1x (no oversampling) is the default. Each step (2x, 4x, 8x) needs about twice the CPU power of the step before.

When the engine has too much load, the OUT CLIP lamp comes on. The strip shows the message "Audio engine is overloaded". Decrease the oversampling or increase the buffer size.

### 5.3 Set the input level

The application converts the input signal to volts. The value of "Guitar full scale" is the voltage at digital full scale. Its default is 1.00 V. The options are 0.25 V, 0.5 V, 1.0 V, 1.5 V, 2.0 V, and 3.0 V. The In trim value adds to this setting.

The In meter shows the peak voltage at the input of the preamplifier. The marks are 0.1 V, 0.3 V, 1.0 V, and 2.0 V. The red marker at 1.4 V shows where the first tube stage starts to clip.

1. Play the guitar as hard as you ever play.
2. Watch the ADC CLIP lamp.
3. If the lamp comes on, decrease the gain of the audio interface.
4. Do the calibration in section 5.4.

### 5.4 Calibrate the input

The calibration sets the In trim value. Your hardest strum then gives the peak voltage of your pickup type.

1. Set the gain of the audio interface so that the ADC CLIP lamp does not come on.
2. Select Calibrate... in the strip.
3. Select your pickup type in the list.
4. Make sure that the voltage is correct. You can type a different value from 0.02 V to 5 V.
5. Select Start (5 s).
6. Strum the guitar as hard as you ever play for 5 seconds.
7. Read the result in the strip.

| Pickup type | Typical peak voltage |
|---|---|
| Single coil | 0.3 V |
| Humbucker | 0.7 V (default) |
| Hot / active | 1.2 V |

The application refuses the calibration in these cases:

- The ADC CLIP lamp came on during the measurement. Decrease the gain of the interface and do the calibration again.
- The application measured no input signal. Make sure that the input device and the channel are correct.

If the In trim reaches the limit of 24 dB, the strip shows a message. Adjust the gain of the interface or the "Guitar full scale" value.

You can also set the trims in the CALIBRATION menu. The rows are FULL SCALE =, INPUT TRIM, and OUTPUT TRIM. Each step is 0.5 dB.

### 5.5 Set the output level

1. Decrease the VOLUME to 0.
2. Increase the volume of the headphones or the monitor speakers to a low level.
3. Play the guitar.
4. Increase the VOLUME slowly to the level that you need.

If the OUT CLIP lamp comes on, decrease the Out trim or the VOLUME.

### 5.6 Status values

The strip shows the CPU load as an average of 1 second and as a peak. The strip also shows the estimated round-trip latency in ms. The estimate includes the latency of the device and the buffers. The estimate is not a measurement. When the power amp saturation is on, the strip shows the extra latency.

The count of fallbacks must stay at 0. A count above 0 shows an engine problem. Do the steps for a high load in section 5.2.

## 6 Channels and variants

### 6.1 The channels

| Channel | Variants | Default variant |
|---|---|---|
| CLEAN | Clean, Crunch | Clean |
| OVERDRIVE | Overdrive | Overdrive |
| DISTORTION | Hot, Warm, Cold | Hot |

The application has 6 sounds in total. Each sound keeps its own settings. These settings are the five tone values, BRIGHT, TIGHT, MID SHIFT, TREBLE SHIFT, the cabinet, the effects, and the power amp.

### 6.2 Select a channel or a variant

| Action | Result |
|---|---|
| Push the button of another channel | Selects that channel with the variant that you used last. |
| Push the button of the active channel | Selects the next variant of that channel. |

The OVERDRIVE channel has one variant. A push on its button, when it is active, has no effect.

Keys 1, 2, and 3 do the same as the buttons CLEAN, OVERDRIVE, and DISTORTION. The display shows the channel and the variant, for example "DISTORTION · HOT".

NOTE: The output is silent for a short time when you change a sound. The time is 0.1 s to 0.5 s. This is normal.

### 6.3 FX LOOP

Push the FX LOOP button to switch the FX LOOP on or off. The key 4 does the same. The lamp is on when the FX LOOP is on. The default is off. A preset stores the state of the FX LOOP.

### 6.4 Default values of a sound

| Setting | Default |
|---|---|
| GAIN, BASS, MID, TREBLE | 5 |
| VOLUME | 7 |
| BRIGHT, TIGHT, MID SHIFT, TREBLE SHIFT | Off in all sounds |
| NOISE GATE | Off in Clean and Crunch. On in Overdrive and the 3 Distortion variants. |
| Other effects | Off |
| Cabinet | 4x12 British, on |

## 7 Tone controls and their push and hold functions

### 7.1 Functions

A short push is a push that you release in less than 0.3 s. A hold starts after 0.3 s. A hold and turn is a turn of the encoder while you hold it.

On a mouse, move the pointer less than 4 pixels while you hold. If you move the pointer farther, the application treats the action as a normal turn.

| Control | Turn | Push | Hold | Hold and turn | LED ring |
|---|---|---|---|---|---|
| GAIN | Sets the gain (0 to 10). | Switches BRIGHT on or off. | Shows DRIVE. Hold for 0.5 s and release to switch the power amp saturation on or off. | Sets DRIVE (0 to 10, steps of 0.5). | Cyan. Amber when BRIGHT is on. The amber marker shows DRIVE when the saturation is on. |
| BASS | Sets the bass (0 to 10). | Switches TIGHT on or off. | Shows DEPTH. | Sets DEPTH (0 to 10, steps of 0.5). | Cyan. Red when TIGHT is on. The amber marker shows DEPTH. |
| MID | Sets the middle (0 to 10). | Switches MID SHIFT on or off. | No function. | No function. | Cyan. Magenta when MID SHIFT is on. No marker. |
| TREBLE | Sets the treble (0 to 10). | Switches TREBLE SHIFT on or off. | Shows PRESENCE. | Sets PRESENCE (0 to 10, steps of 0.5). | Cyan. Green when TREBLE SHIFT is on. The amber marker shows PRESENCE. |
| VOLUME | Sets the output level (0 to 10). | Switches MUTE on or off. | Hold for 0.5 s to switch the cabinet on or off. | Selects the cabinet. One step for each notch of the wheel. | Cyan. Red when MUTE is on. |
| NAV | Moves in the menus. | Selects. | Hold for 0.5 s: opens the MENU. | No function. | No LED ring. |

During a hold, the LED ring changes to amber. The ring then shows the second value. The display shows the name and the value for the second function.

If the second value is on the same LED as the main value, the LED is white.

### 7.2 Effect of the push functions

| Function | Effect on the sound |
|---|---|
| BRIGHT | Increases the level of the high frequencies. |
| TIGHT | Decreases the level of the low frequencies before the distortion. |
| MID SHIFT | Changes the voicing of the MID control. |
| TREBLE SHIFT | Changes the voicing of the TREBLE control. |
| MUTE | Makes the output silent and opens the tuner. |

TIGHT is off by default in all sounds.

### 7.3 Use the mouse for the hold and turn

1. Move the pointer to the center of the encoder.
2. Hold the mouse button down for 0.3 s.
3. Drag up or down, or scroll, while you hold the button.
4. Release the mouse button.

For the VOLUME encoder, hold the center part of the knob. A drag from the outer edge is a normal turn.

Option and scroll on the VOLUME encoder selects the cabinet without a hold.

## 8 Power amplifier section

### 8.1 Description

The power amplifier section is between the effects and the cabinet. It has two parts. Depth and Presence are always active. The saturation is the sound of the output tubes at high levels.

| Parameter | Function | Range | Default |
|---|---|---|---|
| SATURATION | Switches the output tube saturation on or off. | ON / OFF | OFF |
| DRIVE | Sets the level into the output tubes. | 0 to 10 | 5 |
| DEPTH | Increases the low-frequency resonance of the speaker. | 0 to 10 | 4 in Overdrive and Distortion. 2 in Clean and Crunch. |
| PRESENCE | Increases the high frequencies. | 0 to 10 | 5 |
| TUBE | Selects the type of output tube. | 6L6GC, EL34 | 6L6GC |

DEPTH of 10 gives an increase of 10 dB at the resonance of the cabinet. PRESENCE of 10 gives an increase of 11.9 dB at 5 kHz.

If DEPTH and PRESENCE are 0 and the saturation is off, the section does not change the sound.

Each sound keeps its own power amp settings.

### 8.2 Change the settings

Use the POWER AMP menu on the display:

1. Hold NAV to open the MENU.
2. Select POWER AMP.
3. Turn NAV to a row. Push NAV to change the row.
4. Select < BACK to leave the menu.

You can also use the encoders (see section 7). The footswitch function POWER AMP ON/OFF switches the saturation.

### 8.3 Drive marker

The marker on the GAIN LED ring shows the DRIVE value. The marker is on only when the saturation is on. When the saturation is off, the marker is off. During a hold of the GAIN encoder, the LED ring always shows DRIVE.

### 8.4 Level and CPU

At a normal level of play, the application keeps the level of the saturation equal to the off state. A very quiet signal can be louder with a high DRIVE. A very loud signal can be quieter.

The saturation uses more CPU power. If the OUT CLIP lamp comes on, decrease the oversampling or increase the buffer. The saturation adds 1.05 ms of latency at 48 kHz.

## 9 Cabinet

### 9.1 Built-in cabinets

The application has 8 built-in cabinets. They are models of cabinet types. They are not copies of a real product.

| No. | Name | Back |
|---|---|---|
| 1 | 4x12 British | Closed |
| 2 | 4x12 British Dark | Closed |
| 3 | 4x12 US Modern | Closed |
| 4 | 2x12 British Open | Open |
| 5 | 2x12 US Open | Open |
| 6 | 1x12 US Combo | Open |
| 7 | 1x12 British Closed | Closed |
| 8 | 1x10 US Small | Open |

The default cabinet is 4x12 British. The cabinets have almost the same level.

### 9.2 Select a cabinet

Each sound has its own cabinet and its own on or off state. Use one of these methods:

- Select a cabinet in the Cabinet IR list in the strip.
- Select CABINET IR in the MENU. The first row is NONE. Push a row to select it. The row IR ENABLED switches the cabinet on or off.
- Hold the VOLUME encoder and turn it.
- Push the key . (period) for the next cabinet. Push the key , (comma) for the previous cabinet.

Hold the VOLUME encoder for 0.5 s, or push the key C, to switch the cabinet on or off. The display shows CAB ON or CAB OFF.

### 9.3 Your own impulse response files

1. Put the file in the IR folder. The folder is in `~/Library/Application Support/DeadHandSim/IR/`.
2. Select the file in the Cabinet IR list.

You can also select Load... in the list, or drag a file onto the window. The application does not copy the file. It uses the file at its place.

| Item | Value |
|---|---|
| File types | wav, aif, aiff, aifc, caf |
| Channels | Mono or stereo |
| Bit depth | 16, 24, or 32 bits |
| Sample rate | Any. The application converts the rate. |
| Maximum length | 8192 samples at the sample rate of the engine. The application cuts a longer file. |

If a file is missing, the display shows "(MISSING)" and the sound plays with no cabinet.

### 9.4 Other cabinet controls

| Control | Function | Default |
|---|---|---|
| Bypass all | Switches off the cabinet for all sounds. | Off |
| Trim silence | Removes silence at the start of a file. | Off |
| Normalise | Sets the level of a file to a standard level. | On |
| Cab response... | Shows the response from 50 Hz to 10 kHz. | - |

A change of the cabinet is smooth. It makes no noise.

## 10 Effects

### 10.1 General

The application has 6 effects. All effects are off by default, except the noise gate in some sounds. Each sound keeps its own effect settings.

The signal goes through the effects in this order: noise gate, compressor, chorus, flanger, power amp, cabinet, volume, delay, and reverb. The tails of the delay and the reverb do not stop when the noise gate closes.

To switch an effect on or off, use one of these methods:

- Push NAV on the home screen. Select the tile. Push NAV.
- Select EFFECTS in the MENU. Select the effect and push NAV.
- Select the button of the effect in the strip.
- Use a key or a footswitch button (see section 13).

To change the parameters, hold NAV on a tile, or select the effect in the EFFECTS menu. Each page has the rows ENABLED and the parameters. Select Edit... in the strip to use sliders.

The Edit... window opens on the effect that you switched on last. If that effect is off, the window opens on the first effect that is on.

To type a value in the Edit... window, do these steps:

1. Double-click the slider or the value at its right.
2. Type the number.
3. Push the Return key. The Esc key cancels the entry.

The application keeps the value in the range of the parameter.

### 10.2 COMPRESSOR

| Parameter | Range | Default |
|---|---|---|
| COMP | 0 to 1 (0 shows OFF) | 0.5 |
| ATTACK | 1 to 50 ms | 10 ms |
| RELEASE | 50 to 800 ms | 200 ms |
| MIX | 0 to 100 % | 100 % |
| LEVEL | -12 dB to +12 dB | 0 dB |
| AUTO LEVEL | MANUAL, AUTO | AUTO |

The compressor is after the preamplifier. COMP sets the amount of compression. MIX at less than 100 % gives parallel compression. With AUTO LEVEL, the application keeps the level almost the same.

### 10.3 NOISE GATE

| Parameter | Range | Default |
|---|---|---|
| THRESHOLD | -80 dB to -20 dB | -52 dB |
| RELEASE | 20 to 1000 ms | 150 ms |

The gate measures the level at the guitar jack. The unit of THRESHOLD is dB relative to 1 V peak. The tile GATE shows SHUT when the gate stops the signal. The gate page shows the input level and the threshold.

### 10.4 CHORUS

| Parameter | Range | Default |
|---|---|---|
| MODE | CLASSIC, WIDE | WIDE |
| RATE | 0 to 5 Hz (0 shows OFF) | WIDE: 0 Hz. CLASSIC: 0.8 Hz |
| DEPTH | 0 to 1 | 0.5 |
| MIX | 0 to 1 | WIDE: 0.38. CLASSIC: 0.5 |
| DRIFT (WIDE) | OFF, ON | ON |

The WIDE mode makes a wide stereo image. With RATE 0, the sound is a fixed stereo doubling. DEPTH then sets the width. DRIFT adds a slow, small movement.

### 10.5 FLANGER

| Parameter | Range | Default |
|---|---|---|
| DELAY | 0.5 to 10 ms | 3.0 ms |
| RATE | 0.05 to 5 Hz | 0.30 Hz |
| DEPTH | 0 to 1 | 0.6 |
| FEEDBACK | -0.95 to +0.95 | 0.5 |
| MIX | 0 to 1 | 0.5 |

### 10.6 DELAY

| Parameter | Range | Default |
|---|---|---|
| TIME | 5 to 2000 ms | 420 ms |
| FEEDBACK | 0 to 0.95 | 0.35 |
| MIX | 0 to 1 | 0.3 |
| HIGH CUT | 500 to 16000 Hz | 4500 Hz |
| PING-PONG | OFF, ON | OFF |
| DECAY | 0 to 100 % | 29 % |

TIME has a logarithmic scale. Each step is 4 % of the value, and not less than 1 ms. Thus the steps are 1 ms at short times and larger at long times. The row DECAY is active only when PING-PONG is on. With PING-PONG on, the left echo comes at TIME. The right echo comes at 2 times TIME and has a lower level. DECAY sets the level of the right echo.

A change of TIME gives a short pitch glide. It makes no noise.

Tap tempo: push the key T, or select the row TAP TEMPO, or push the button Tap tempo (T) in the Edit... window. Do 2 or more taps. The application uses the average of the last 4 taps. A gap of more than 2.5 s starts a new count. The result is 20 ms to 2000 ms.

### 10.7 REVERB

| Parameter | Range | Default |
|---|---|---|
| DECAY | 0.2 to 10 s | 2.2 s |
| PRE-DELAY | 0 to 250 ms | 20 ms |
| DAMPING | 0 to 1 | 0.5 |
| MIX | 0 to 1 | 0.25 |

The keys [ and ] switch the delay and the reverb on or off.

## 11 Tuner

### 11.1 Open and close the tuner

| Method | Close |
|---|---|
| Push the VOLUME encoder (MUTE), or push the key M. | Push the VOLUME encoder or the key M again. |
| Select TUNER in the MENU. | Push NAV. |
| Use the footswitch function TUNER (MUTE). | Use the same function again. |

The mute is on when you open the tuner with MUTE. The output is silent. When you open the tuner from the MENU, the output stays on.

### 11.2 Read the tuner

1. Open the tuner.
2. Play one open string.
3. Read the note name on the display.
4. Turn the tuning peg until the needle is at the center.

| Display item | Meaning |
|---|---|
| Large letter | The note name. A sharp note has the sign #. |
| Small number | The octave. |
| Needle | The error from -50 cents to +50 cents. |
| Number in cents | The error as a number. |
| Hz | The frequency of the string. |
| A4 | The reference pitch. |

The note, the needle, and the center zone become green when the error is less than 3 cents. The two center LEDs of the VOLUME ring then come on in green. LEDs on the left show a note that is too low. LEDs on the right show a note that is too high. Each LED is about 8 cents.

If there is no signal, the needle goes to the left stop. After 0.5 s the display shows NO SIGNAL.

### 11.3 Set the reference pitch

Turn NAV on the tuner page. The range is 430 Hz to 450 Hz. The step is 1 Hz. The default is 440 Hz. The setting is the same for all sounds.

The tuner measures notes from 25 Hz to 1400 Hz.

## 12 Presets

### 12.1 What a preset stores

A preset stores the settings of all 6 sounds, the active channel and variant, and the state of the FX LOOP. A preset does not store the audio device settings.

The application has 4 presets at the first start: INIT, CLEAN SPARKLE, CRUNCH, and MODERN LEAD.

### 12.2 Load a preset

1. Hold NAV to open the MENU.
2. Select PRESETS.
3. Turn NAV to the preset. An asterisk (*) shows the present preset.
4. Push NAV. The display shows LOADED.

### 12.3 Save a preset

| Row | Function |
|---|---|
| + SAVE CURRENT | Saves the settings in the present preset. |
| + SAVE AS NEW... | Saves the settings in a new preset. |
| + RENAME CURRENT... | Changes the name of the present preset. |

CAUTION: + SAVE CURRENT replaces the old settings of the preset. Use + SAVE AS NEW... to keep the old settings.

To enter a name, do these steps:

1. Turn NAV to change the character at the cursor.
2. Push NAV to go to the next character.
3. Continue to the 14th character.
4. Turn NAV to select OK or CANCEL.
5. Push NAV.

The name has 14 characters at the maximum. The characters are the space, the letters A to Z, the digits 0 to 9, and the signs - + # and the point.

You can also select a character, OK, or CANCEL with the mouse.

## 13 Footswitch, keyboard, and MIDI

### 13.1 Footswitch

The application has a footswitch emulation with 1 to 6 buttons. The keys F1 to F6 are the buttons 1 to 6. On a Mac keyboard, hold the fn key if the function keys are not standard.

To set the footswitch, use the FOOTSWITCH menu on the display, or the Settings window.

1. Select the number of buttons.
2. Select a function for each button.

A new number of buttons loads the default functions for that number.

| Buttons | Default functions (button 1, 2, 3 ...) |
|---|---|
| 1 | NEXT CHANNEL |
| 2 | NEXT CHANNEL, FX LOOP |
| 3 | CHANNEL CLEAN, CHANNEL OVERDRIVE, CHANNEL DISTORTION |
| 4 | The 3 channels, NEXT VARIANT |
| 5 | The 3 channels, NEXT VARIANT, FX LOOP |
| 6 | The 3 channels, NEXT VARIANT, FX LOOP, MUTE |

The available functions are:

| Group | Functions |
|---|---|
| Channel | CHANNEL CLEAN, CHANNEL OVERDRIVE, CHANNEL DISTORTION, NEXT CHANNEL, NEXT VARIANT |
| Sound | CLEAN / CLEAN, CLEAN / CRUNCH, DISTORTION / HOT, DISTORTION / WARM, DISTORTION / COLD |
| Switch | FX LOOP, MUTE, TIGHT, POWER AMP ON/OFF |
| Effect | COMPRESSOR ON/OFF, NOISE GATE ON/OFF, CHORUS ON/OFF, FLANGER ON/OFF, DELAY ON/OFF, REVERB ON/OFF, TAP TEMPO |
| Preset | PRESET UP, PRESET DOWN |
| Tuner | TUNER (MUTE) |
| None | NONE |

A channel function does the same as the channel button on the panel. The active channel changes its variant.

### 13.2 Keyboard

| Key | Function |
|---|---|
| 1, 2, 3 | Select CLEAN, OVERDRIVE, DISTORTION. |
| 4 | FX LOOP on or off. |
| M | MUTE on or off. |
| [ | DELAY on or off. |
| ] | REVERB on or off. |
| T | Tap tempo. |
| C | Cabinet on or off. |
| . (period) | Next cabinet. |
| , (comma) | Previous cabinet. |
| Esc | Go back one level on the display. |
| F1 to F6 | Footswitch buttons 1 to 6. |
| Cmd and , | Open the Settings window. |

The Controls menu in the menu bar has the same functions.

### 13.3 MIDI

The application has no MIDI function.

## 14 Troubleshooting

| Symptom | Possible cause | Remedy |
|---|---|---|
| The macOS warning stops the first start. | The application is not notarized. | Do the procedure in section 3.2. Select "Open Anyway". |
| No sound. | MUTE is on. | Push the VOLUME encoder or the key M. |
| No sound. | The output device is not correct. | Select the correct Output in the strip. |
| No sound. | VOLUME or Out trim is too low. | Increase the VOLUME or the Out trim. |
| No input signal. The In meter does not move. | macOS blocks the microphone access. | Select Open Microphone Settings.... Turn on the switch for Dead Hand Sim. Select Retry audio. |
| No input signal. | The input device or the channel is not correct. | Select the correct Input and Ch. |
| The status line shows "Audio is not starting". | Another application uses the device, or the permission is not given. | Close the other application. Select Retry audio. |
| The ADC CLIP lamp is on. | The input of the audio interface is too high. | Decrease the gain of the audio interface. |
| The OUT CLIP lamp is on. | The output is at full scale. | Decrease the Out trim or the VOLUME. |
| The OUT CLIP lamp is on and the sound has dropouts. | The CPU has too much load. | Decrease the oversampling. Increase the buffer. Close other applications. |
| The sound is too quiet or too loud. | The In trim is not correct. | Do the calibration in section 5.4. |
| The delay of the sound is too long. | The buffer is too large. | Decrease the buffer size. |
| The sound has a howl. | Feedback from the monitor speakers. | Decrease the volume. Move the guitar away from the speakers. Use headphones. |
| The cabinet has no effect. | The cabinet is off, or the Bypass all box is on. | Hold the VOLUME encoder for 0.5 s. Clear the Bypass all box. |
| The display shows "(MISSING)" for a cabinet. | You moved or deleted the IR file. | Select a different cabinet, or put the file back. |
| A tone encoder does not follow a hold. | The pointer moved more than 4 pixels. | Keep the pointer still while you hold. |
| The tuner shows NO SIGNAL. | The input is too low or the string is silent. | Play the string louder. |
| The delay does not make a ping-pong. | PING-PONG is off. | Set PING-PONG to ON. |
| The F keys do not work. | The Mac keyboard sends special functions. | Hold the fn key. |

## 15 Specifications

| Item | Value |
|---|---|
| Computer | Mac with Apple silicon |
| Operating system | macOS 27 or later |
| Sample rate | 48 kHz (the own rate of the device if 48 kHz is not possible) |
| Buffer sizes | 32, 64, 128, 256, 512 frames |
| Oversampling | 1x (default), 2x, 4x, 8x |
| Latency | The strip shows an estimate. Saturation adds 1.05 ms at 48 kHz. |
| Guitar full scale | 0.25, 0.5, 1.0 (default), 1.5, 2.0, 3.0 V peak |
| In trim | -24 dB to +24 dB, steps of 0.5 dB |
| Out trim | -30 dB to +6 dB, steps of 0.5 dB |
| First tube stage clips at | 1.4 V peak |
| Tone encoders | 0 to 10 |
| Channels and sounds | 3 channels, 6 sounds |
| Cabinets | 8 built-in. Files of up to 8192 samples. |
| Power amp tubes | 6L6GC, EL34 |
| Effects | 6 |
| Tuner range | 25 Hz to 1400 Hz |
| Tuner reference | 430 Hz to 450 Hz, default 440 Hz |
| Preset name | 14 characters at the maximum |
| Footswitch buttons | 1 to 6 |
| Display timeout | 30 s |
| Author | Ivan Vetrohonov |

## 16 Plug-ins

### 16.1 Description

The download contains two plug-ins. Each plug-in is the same preamp as the application. A plug-in operates in a host application (a digital audio workstation).

| File | Format | Hosts |
|---|---|---|
| `DeadHand.component` | Audio Unit | Logic Pro, GarageBand, MainStage, and other Audio Unit hosts |
| `DeadHand.vst3` | VST3 | Hosts that load VST3 plug-ins |

The host shows the plug-in with the name Dead Hand and the manufacturer Ivan Vetrohonov. The plug-in is an effect. Use it on an audio track with a guitar signal.

### 16.2 Install the plug-ins

1. Stop the host application.
2. In the Finder, select Go > Go to Folder.
3. For the Audio Unit, type `~/Library/Audio/Plug-Ins/Components` and push Return. Move the file `DeadHand.component` into this folder.
4. For the VST3 plug-in, type `~/Library/Audio/Plug-Ins/VST3` and push Return. Move the file `DeadHand.vst3` into this folder.
5. If a folder does not exist, make it.

### 16.3 Remove the macOS quarantine

The plug-ins are not notarized. macOS puts a quarantine mark on downloaded files. A host does not load a plug-in that has this mark.

1. Open the Terminal application.
2. For the Audio Unit, type this command and push Return:

   `xattr -dr com.apple.quarantine ~/Library/Audio/Plug-Ins/Components/DeadHand.component`

3. For the VST3 plug-in, type this command and push Return:

   `xattr -dr com.apple.quarantine ~/Library/Audio/Plug-Ins/VST3/DeadHand.vst3`

4. Start the host application. If the host does not show the plug-in, do a plug-in scan in the host. If necessary, start the computer again.

### 16.4 Differences from the application

- The host supplies the audio. The plug-in has no device selection and no buffer setting. The sample rate and the block size are those of the host.
- The plug-in window shows the panel and a short strip: Guitar full scale, Calibrate, Oversampling, In trim, Out trim, the meters, the Cabinet IR controls, and the FX buttons.
- The host saves the full state of the plug-in in the project. This includes the Oversampling selection. The plug-in does not change the presets of the application.
- A preset that you save from the display of the plug-in stays in that plug-in instance only.
- The plug-in can read the presets of the application.
- The input can be mono or stereo. The plug-in adds the two channels of a stereo input together. The output is stereo.
- You can use more than one instance of the plug-in in a project. Each instance is independent.

### 16.5 Automation

The host can automate these parameters: Gain, Bass, Mid, Treble, Volume, the channel and the variant, FX Loop, the six effect switches, power amplifier saturation, Drive, and Mute.

> **NOTE**
> The plug-in applies an automation change one time for each audio block. The plug-in makes parameter changes smooth in real time. In an offline bounce, the time of an automation change can be different from the time in the project.

### 16.6 Latency

The plug-in reports its latency to the host. The host uses this value to align the tracks. The strip shows the value. The latency is larger with oversampling and with power amplifier saturation ON. When you change the Oversampling or set saturation to ON or OFF, the host can stop the audio for a short time.

### 16.7 Input level in a host

The calibration is the same as for the application (refer to section 5). Do not put a plug-in that changes the level before Dead Hand on the same track. If you change the level of the recorded guitar signal, do the calibration again.

### 16.8 If the host does not show the plug-in

| Condition | Procedure |
|---|---|
| The plug-in is not in the list of the host | Make sure that the file is in the correct folder (refer to 16.2). Do the procedure in 16.3. Start the host again. |
| Logic Pro shows that the validation failed | Do the procedure in 16.3. In Logic Pro, open the Plug-in Manager and select Reset & Rescan Selection for Dead Hand. |
| The computer is an Intel Mac | The plug-ins operate only on a Mac with Apple silicon. |
