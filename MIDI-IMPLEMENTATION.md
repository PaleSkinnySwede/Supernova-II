# Novation Supernova II: MIDI Implementation

Pages 1–3 follow the *MIDI Implementation Chart v. 2.0* (MMA/AMEI RP-028). The appendices describe the program dump, byte by byte.

This is not a Novation document. The chart is filled in from Novation's own manual (OS 1.3) and its OS 1.4 and OS 2.0 addenda. No published description of the System Exclusive format was found: the appendices were worked out by comparing program dumps that differ in a single setting, and checked against the 1,024 programs of the OS 2.0 sound set.

"Not documented" means that the manuals do not say; it does not mean "No". "Keyboard" marks what only the keyboard model does.

## MIDI Implementation Chart v. 2.0 (Page 1 of 3)

**Manufacturer:** Novation  **Model:** Supernova II  **Version:** OS 2.0  **Date:** 2026-12-26

| Function | Transmit/Export | Recognize/Import | Remarks |
|---|---|---|---|
| **1. Basic Information** | | | |
| MIDI channels | 1–16 | 1–16 | Global channel, plus one per Part (1–16, Omni or Global) in Performance mode |
| Note numbers | 0–127 | 0–127 | C−2 to G8 (C3 = 60). Rack: sends arpeggiator notes only |
| Program change | 0–127 | 0–127 | Global: Prog change TX; Incoming program change (Enabled / Program map / Disabled) |
| Bank Select response? |  | Yes | LSB (CC 32) alone selects the bank; the MSB is not needed. Banks: Appendix A |
| Modes supported: Mode 1: Omni-On, Poly |  | Yes | Part MIDI channel set to Omni |
| Mode 2: Omni-On, Mono |  | Yes | The same, with Part polyphony Mono |
| Mode 3: Omni-Off, Poly |  | Yes |  |
| Mode 4: Omni-Off, Mono |  | Yes | Part or program polyphony Mono. One channel per Part |
| Multi Mode |  | Yes | Performance mode: up to 8 Parts |
| Note-On Velocity | Yes | Yes | Keyboard: can be switched off (sends 127) |
| Note-Off Velocity | Not documented | Not documented |  |
| Channel Aftertouch | Yes (Keyboard) | Yes |  |
| Poly (Key) Aftertouch | Not documented | Not documented |  |
| Pitch Bend | Yes (Keyboard) | Yes | Range per oscillator, stored in the program |
| Active Sensing | Not documented | Not documented |  |
| System Reset | Not documented | Not documented |  |
| Tune Request | Not documented | Not documented |  |
| Universal System Exclusive: Sample Dump Standard | Not documented | Not documented |  |
| Device Inquiry | Not documented | Not documented |  |
| File Dump | Not documented | Not documented |  |
| MIDI Tuning | Not documented | Not documented |  |
| Master Volume | Not documented | Not documented |  |
| Master Balance | Not documented | Not documented |  |
| Notation Information | Not documented | Not documented |  |
| Turn GM1 System On | Not documented | Not documented |  |
| Turn GM2 System On | Not documented | Not documented |  |
| Turn GM System Off | Not documented | Not documented |  |
| DLS-1 | Not documented | Not documented |  |
| File Reference | Not documented | Not documented |  |
| Controller Destination | Not documented | Not documented |  |
| Key-based Instrument Ctrl | Not documented | Not documented |  |
| Master Fine/Coarse Tune | Not documented | Not documented |  |
| Other Universal System Exclusive | Not documented | Not documented |  |
| Manufacturer or Non-Commercial System Exclusive | Yes | Yes | Novation / Focusrite, ID 00 20 29. Dumps and dump requests: Appendix B |
| NRPNs | Yes | Yes | Panel controls without a CC. The manual leaves the table out |
| RPN 00 (Pitch Bend Sensitivity) | No | No | CC 100 and 101 are used for other parameters |
| RPN 01 (Channel Fine Tune) | No | No |  |
| RPN 02 (Channel Coarse Tune) | No | No |  |
| RPN 03 (Tuning Program Select) | No | No |  |
| RPN 04 (Tuning Bank Select) | No | No |  |
| RPN 05 (Modulation Depth Range) | No | No |  |
| **2. MIDI Timing and Synchronization** | | | |
| MIDI Clock | Not documented | Yes | Global: Internal, External or Auto (OS 2.0). Drives arpeggiator, LFOs, delay and, from OS 2.0, chorus, pan, comb filter and delay times |
| Song Position Pointer | Not documented | Not documented |  |
| Song Select | Yes (Keyboard) | Not documented | Sent for External Parts |
| Start | Not documented | Yes | Arpeggiator pattern position |
| Continue | Not documented | Yes | As Start |
| Stop | Not documented | Yes | OS 2.0, clock on Auto: returns to the internal clock when the sequencer stops |
| MIDI Time Code | Not documented | Not documented |  |
| MIDI Machine Control | Not documented | Not documented |  |
| MIDI Show Control | Not documented | Not documented |  |
| **3. Extensions Compatibility** | | | |
| General MIDI compatible? | Not documented | Not documented |  |
| Is GM default power-up mode? | No | No |  |
| DLS compatible? | No | No |  |
| DLS File Type(s) | No | No |  |
| Standard MIDI Files | No | No | Novation supplies sounds and OS updates as .mid files holding SysEx, to be played in from a sequencer |
| XMF Files | No | No |  |
| SP-MIDI compatible? | No | No |  |

## MIDI Implementation Chart v. 2.0 Control Number Information (Page 2 of 3)

**Manufacturer:** Novation  **Model:** Supernova II  **Version:** OS 2.0  **Date:** 2026-12-26

Any of these can be switched off with Global: Incoming control change, or per Part (Controller filt), except Bank Select, which follows the program change filters. "Byte" is the same parameter in the program dump (Appendix C).

| Control # | Function | Transmitted | Recognized | Byte | Remarks |
|---|---|---|---|---|---|
| 0 | Bank Select MSB | No | Yes |  | Accepted, not needed: see CC 32 |
| 1 | Modulation Wheel | Yes (Keyboard) | Yes |  |  |
| 2 | Breath Controller | Yes | Yes |  | Can be remapped (Global: Pedal/breath control). Sent by a pedal on Pedal/sw 3 |
| 3 | Arp Pattern Select | Yes | Yes | M225 |  |
| 4 | Ring Modulator 2*3 Mix Level | Yes | Yes | M132 | Standard: Foot Controller |
| 5 | Portamento Time | Yes | Yes | M215 |  |
| 6 | Data Entry | Yes | Yes |  | The manual has no NRPN table |
| 7 | Part / Program Volume | Yes | Yes |  |  |
| 8 | Effects Config Morph Amount | Yes | Yes | M269 | Standard: Balance |
| 9 | Arp Speed (Internal Clock Rate) | Yes | Yes | M223 | Marked [\*] in the manual, unexplained |
| 10 | Pan | Yes | Yes | M245 |  |
| 11 | Osc 1 Fine Tune | Yes | Yes | M9 | Standard: Expression |
| 12 | Osc 3 Fine Tune | Yes | Yes | M77 | Standard: Effect Control 1 |
| 13 | Osc 1 Soften | Yes | Yes | M19 | Standard: Effect Control 2 |
| 14 | Osc 2 Soften | Yes | Yes | M53 |  |
| 15 | Osc 3 Soften | Yes | Yes | M87 |  |
| 16 | LFO 1 Speed | Yes | Yes | M147 | Standard: General Purpose Controller 1 |
| 17 | LFO 1 Delay | Yes | Yes | M144 | Standard: General Purpose Controller 2 |
| 18 | LFO 2 Speed | Yes | Yes | M157 | Standard: General Purpose Controller 3 |
| 19 | LFO 2 Delay | Yes | Yes | M154 | Standard: General Purpose Controller 4 |
| 20 | Osc 1 Pitch Env 2 | Yes | Yes | M13 |  |
| 21 | Osc 1 Pitch LFO 1 | Yes | Yes | M15 |  |
| 22 | Osc 1 Pulse Width | Yes | Yes | M25 |  |
| 23 | Osc 2 Fine Tune | Yes | Yes | M43 |  |
| 24 | Noise Soften | Yes | Yes | M185 |  |
| 25 | Osc 2 Pitch Env 2 | Yes | Yes | M47 |  |
| 26 | Osc 2 Pitch LFO 1 | Yes | Yes | M49 |  |
| 27 | Osc 2 Pulse Width | Yes | Yes | M59 |  |
| 28 | Osc 1 Mix Level | Yes | Yes | M108 |  |
| 29 | Osc 2 Mix Level | Yes | Yes | M114 |  |
| 30 | Noise Mix Level | Yes | Yes | M138 |  |
| 31 | Ring Modulator 1*3 Mix Level | Yes | Yes | M126 |  |
| 32 | Bank Select LSB | Yes | Yes |  | Selects the bank: Appendix A |
| 33 | Osc 3 Mix Level | Yes | Yes | M120 | Standard: Modulation Wheel LSB |
| 34 | Filter Tracking | Yes | Yes | M204 | Standard: Breath Controller LSB |
| 35 | Filter Freq LFO 2 | Yes | Yes | M201 |  |
| 36 | Osc 1 Mix Env 2 | Yes | Yes | M110 | Standard: Foot Controller LSB |
| 37 | Osc 2 Mix Env 2 | Yes | Yes | M116 | Standard: Portamento Time LSB |
| 38 | Osc 3 Mix Env 2 | Yes | Yes | M122 | Standard: Data Entry LSB |
| 39 | Noise Mix Env 2 | Yes | Yes | M140 | Standard: Channel Volume LSB |
| 40 | Osc 3 Pitch Env 2 | Yes | Yes | M81 | Standard: Balance LSB |
| 41 | Osc 3 Pitch LFO 1 | Yes | Yes | M83 |  |
| 42 | Osc 3 Pulse Width | Yes | Yes | M93 | Standard: Pan LSB |
| 43 | Osc 1 Width Env 2 | Yes | Yes | M27 | Standard: Expression LSB |
| 44 | Osc 2 Width Env 2 | Yes | Yes | M61 | Standard: Effect Control 1 LSB |
| 45 | Osc 3 Width Env 2 | Yes | Yes | M95 | Standard: Effect Control 2 LSB |
| 46 | Osc 1 Width LFO 1 | Yes | Yes | M29 |  |
| 47 | Osc 2 Width LFO 1 | Yes | Yes | M63 |  |
| 48 | Osc 3 Width LFO 1 | Yes | Yes | M97 | Standard: General Purpose Controller 1 LSB |
| 49 | Osc 1 Sync | Yes | Yes | M31 | Standard: General Purpose Controller 2 LSB |
| 50 | Osc 2 Sync | Yes | Yes | M65 | Standard: General Purpose Controller 3 LSB |
| 51 | Osc 3 Sync | Yes | Yes | M99 | Standard: General Purpose Controller 4 LSB |
| 52 | Osc 1 Sync Env 2 | Yes | Yes | M33 |  |
| 53 | Osc 2 Sync Env 2 | Yes | Yes | M67 |  |
| 54 | Osc 3 Sync Env 2 | Yes | Yes | M101 |  |
| 55 | Osc 1 Sync LFO 1 | Yes | Yes | M35 |  |
| 56 | Osc 2 Sync LFO 1 | Yes | Yes | M69 |  |
| 57 | Osc 3 Sync LFO 1 | Yes | Yes | M103 |  |
| 58 | Distortion Mod Wheel Depth | Yes | Yes | M239 |  |
| 59 | Filter Freq Env 3 | Yes | Yes | M199 |  |
| 60 | Filter Freq LFO 1 | Yes | Yes | M200 |  |
| 61 | Osc 1 Soften Env 2 | Yes | Yes | M21 |  |
| 62 | Osc 2 Soften Env 2 | Yes | Yes | M55 |  |
| 63 | Osc 3 Soften Env 2 | Yes | Yes | M89 |  |

## MIDI Implementation Chart v. 2.0 Control Number Information (Page 3 of 3)

**Manufacturer:** Novation  **Model:** Supernova II  **Version:** OS 2.0  **Date:** 2026-12-26

| Control # | Function | Transmitted | Recognized | Byte | Remarks |
|---|---|---|---|---|---|
| 64 | Sustain / Arp Latch | Yes | Yes |  | Standard: Sustain Pedal |
| 65 | Arp Latch | Yes | Yes |  | Standard: Portamento On/Off |
| 66 | Osc 1 Pitch Env 3 | Yes | Yes | M14 | Standard: Sostenuto |
| 67 | Osc 2 Pitch Env 3 | Yes | Yes | M48 | Standard: Soft Pedal |
| 68 | Osc 3 Pitch Env 3 | Yes | Yes | M82 | Standard: Legato Footswitch |
| 69 | Osc 1 Width LFO 2 | Yes | Yes | M30 | Standard: Hold 2 |
| 70 | Osc 2 Width LFO 2 | Yes | Yes | M64 | Standard: Sound Controller 1 |
| 71 | Osc 3 Width LFO 2 | Yes | Yes | M98 | Standard: Sound Controller 2 |
| 72 | Filter Res Env 2 | Yes | Yes | M208 | Standard: Sound Controller 3 |
| 73 | Filter Res LFO 1 | Yes | Yes | M210 | Standard: Sound Controller 4 |
| 74 | Env 3 Delay | Yes | Yes | M171 | Standard: Sound Controller 5 |
| 75 | Env 3 Attack | Yes | Yes | M166 | Standard: Sound Controller 6 |
| 76 | Env 3 Decay | Yes | Yes | M167 | Standard: Sound Controller 7 |
| 77 | Env 3 Sustain | Yes | Yes | M168 | Standard: Sound Controller 8 |
| 78 | Env 3 Release | Yes | Yes | M169 | Standard: Sound Controller 9 |
| 79 | Env 3 Velocity | Yes | Yes | M170 | Standard: Sound Controller 10 |
| 80 | LFO 1 Speed Env 3 | Yes | Yes | M148 | Standard: General Purpose Controller 5 |
| 81 | LFO 2 Speed Env 3 | Yes | Yes | M158 | Standard: General Purpose Controller 6 |
| 82 | LFO 1 Offset | Yes | Yes | M146 | Standard: General Purpose Controller 7 |
| 83 | LFO 2 Offset | Yes | Yes | M156 | Standard: General Purpose Controller 8 |
| 84 | Reverb Mod Wheel Depth | Yes | Yes | M250 | Standard: Portamento Control |
| 85 | Filter Res Env 3 | Yes | Yes | M209 |  |
| 86 | Filter Res LFO 2 | Yes | Yes | M211 |  |
| 87 | Chorus Speed | Yes | Yes | M256 |  |
| 88 | Chorus Mod Depth | Yes | Yes | M257 |  |
| 89 | Chorus Feedback | Yes | Yes | M258 |  |
| 90 | Distortion Level | Yes | Yes | M238 |  |
| 91 | Reverb Send Level | Yes | Yes | M249 | Standard: Effects 1 Depth |
| 92 | Delay Send Level | Yes | Yes | M260 | Standard: Effects 2 Depth |
| 93 | Chorus Send Level | Yes | Yes | M254 | Standard: Effects 3 Depth |
| 94 | Chorus Mod Wheel Depth | Yes | Yes | M255 | Standard: Effects 4 Depth |
| 95 | Reverb Decay | Yes | Yes | M251 | Standard: Effects 5 Depth |
| 96 | Reverb HF Damp | Yes | Yes | M252 | Standard: Data Increment |
| 97 | Master Volume Level | Yes | Yes |  | Standard: Data Decrement. Marked [\*] in the manual, unexplained |
| 98 | NRPN Select LSB | Yes | Yes |  | The manual has no NRPN table |
| 99 | NRPN Select MSB | Yes | Yes |  | The manual has no NRPN table |
| 100 | Reverb Type / Early Ref Level | Yes | Yes | M253 | Standard: RPN LSB. Marked [\*\*] in the manual, unexplained |
| 101 | Delay Time | Yes | Yes | M262 | Standard: RPN MSB |
| 102 | Delay Feedback | Yes | Yes | M263 |  |
| 103 | Delay HF Damp | Yes | Yes | M264 |  |
| 104 | Filter Overdrive | Yes | Yes | M194 |  |
| 105 | Filter Cutoff Freq | Yes | Yes | M195 |  |
| 106 | Filter Resonance | Yes | Yes | M205 |  |
| 107 | Filter Freq Env 2 | Yes | Yes | M198 |  |
| 108 | Env 1 Attack | Yes | Yes | M178 |  |
| 109 | Env 1 Decay | Yes | Yes | M179 |  |
| 110 | Env 1 Sustain | Yes | Yes | M180 |  |
| 111 | Env 1 Release | Yes | Yes | M181 |  |
| 112 | Env 1 Velocity | Yes | Yes | M182 |  |
| 113 | Env 2 Delay | Yes | Yes | M177 |  |
| 114 | Env 2 Attack | Yes | Yes | M172 |  |
| 115 | Env 2 Decay | Yes | Yes | M173 |  |
| 116 | Env 2 Sustain | Yes | Yes | M174 |  |
| 117 | Env 2 Release | Yes | Yes | M175 |  |
| 118 | Env 2 Velocity | Yes | Yes | M176 |  |
| 119 | Delay Mod Wheel Depth | Yes | Yes | M261 |  |
| 120 | All Sound Off | Not documented | Yes |  |  |
| 121 | Reset Controllers | Not documented | Yes |  |  |
| 122 | Local Control | Not documented | Yes |  | Marked [\*] in the manual, unexplained |
| 123 | All Notes Off | Not documented | Yes |  |  |
| 124 | All Notes Off | Not documented | Yes |  | Standard: Omni Mode Off. Only All Notes Off is documented |
| 125 | All Notes Off | Not documented | Yes |  | Standard: Omni Mode On. Only All Notes Off is documented |
| 126 | All Notes Off | Not documented | Yes |  | Standard: Mono Mode On (Poly Off). Only All Notes Off is documented |
| 127 | All Notes Off | Not documented | Yes |  | Standard: Poly Mode On (Mono Off). Only All Notes Off is documented |

## Appendix A: Bank numbers

The value of CC 32 (Bank Select LSB). The same number is the `bank` byte of a stored dump.

| Value | Hex | Bank |
|---|---|---|
| 0 | 00 | Program Change table |
| 1 | 01 | Performance bank A |
| 2 | 02 | Performance bank B |
| 3 | 03 | Performance bank C |
| 4 | 04 | Performance bank D |
| 5 | 05 | Program bank A |
| 6 | 06 | Program bank B |
| 7 | 07 | Program bank C |
| 8 | 08 | Program bank D |
| 9 | 09 | Program bank E |
| 10 | 0A | Program bank F |
| 11 | 0B | Program bank G |
| 12 | 0C | Program bank H |
| 13 | 0D | Arpeggiator patterns, Mono |
| 14 | 0E | Arpeggiator patterns, Poly |
| 15 | 0F | Arpeggiator patterns, User (U) |
| 16 | 10 | Reserved in the manual. In dumps: arpeggiator patterns, User (V) |
| 17 | 11 | Reserved in the manual. In dumps: arpeggiator patterns, User (W) |
| 18 | 12 | Drum Map a |
| 19 | 13 | Drum Map b |
| 20 | 14 | Drum Map c |
| 21 | 15 | Drum Map d |
| 22 | 16 | Drum Map e |
| 23 | 17 | Drum Map f |
| 24 | 18 | Drum Map g |
| 25 | 19 | Drum Map h |

## Appendix B: System Exclusive messages

All messages have the form `F0 00 20 29 01 <model> <device> <type> … F7`. Every data byte is 0–127.

| Field | Value |
|---|---|
| `00 20 29` | Manufacturer ID: Novation / Focusrite |
| `01` | The same in every message seen |
| `<model>` | `22` or `24`. The layout is the same; accept both |
| `<device>` | `7F`: accepted whatever the Global MIDI channel. Otherwise probably the Global MIDI channel − 1 (`00` seen) |

| Type | Followed by | Contents | Total length |
|---|---|---|---|
| `00` | `<x>`, name (16), data (270) | Program, edit buffer | 296 |
| `02` | `<bank> <slot>`, name (16), data (270) | Program in bank 05–0C, slot 00–7F; Drum Map program in 12–19, slot 00–31 | 297 |
| `1E` | `<x>`, extra data (88) | Second half of `00` | 98 |
| `1F` | `<bank> <slot>`, extra data (88) | Second half of `02` | 99 |
| `07` | `<bank> <slot>`, 372 bytes, the name first | Performance in bank 01–04 (contents not mapped) | 383 |
| `1C` | `<bank> <slot>`, 16 bytes | More of the performance (not mapped) | 27 |
| `21` | `<bank> <slot>`, 464 bytes | More of the performance (not mapped) | 475 |
| `0C` | `<slot>`, 194 bytes | Arpeggiator pattern, User (U) (not mapped) | 204 |
| `22` | `<bank> <slot>`, 194 bytes | Arpeggiator pattern, bank 10 User (V) or 11 User (W) (not mapped) | 205 |
| `7D, 7E, 7F` |  | Operating system update. Do not send |  |

- A program is always two messages: `00` then `1E`, or `02` then `1F`. Older dumps may lack the second one.
- `<x>` in `00` and `1E` was `00` or `09` and does not seem to matter.
- The name is 16 ASCII characters, padded with spaces.
- Dump requests exist (Global: Sysex transmission), but their format is not known.
- The Rack receives a dump in any mode. Memory Protect must be Off and Sysex reception not Disabled.

## Appendix C: Program data

**M** is a byte of the first message, **X** a byte of the second, both counted from 0 after the name or the slot. Counted from the `F0` as 0:

| | Edit buffer | Stored program |
|---|---|---|
| Name | 9–24 | 10–25 |
| M*n* | 25 + *n* | 26 + *n* |
| X*n* | 9 + *n* | 10 + *n* |

"INIT" is the byte in the instrument's INIT program. "Basis" says how a byte was identified:

- **T**, tested: changing this one setting moved this byte.
- **P**, by pattern: it sits where its neighbours' tested order puts it, and its INIT value fits.
- **I**, inferred: from its value range, the factory programs or the manual. Treat as likely, not certain.

Modulation sources always come in the order Wheel, Env 2, Env 3, LFO 1, LFO 2. The filter adds Aftertouch after the Wheel.

### Program header
| Byte | Parameter | Value | INIT | Basis |
|---|---|---|---|---|
| M0 | Unknown | 0 in all but one factory program | 0 | – |
| M1 | Category | 0 + (Bass, Hard Bass, Soft Lead, Hard Lead, Porta Lead, Arpeggio, Motion, Bell, Pad, Strings, Keyboard, SFX, Drums, Piano, Organ, Brass, User 1, User 2, User 3, User 4) | 2 = Soft Lead | I |
| M2 | Unknown | Small packed values, perhaps the state of panel buttons | 2 | – |
| M3 | Unknown | Small packed values, perhaps the state of panel buttons | 35 | – |
| M4 | Unknown | Small packed values, perhaps the state of panel buttons | 48 | – |
| M5 | Unknown | Small packed values, perhaps the state of panel buttons | 16 | – |

### Oscillator 1
| Byte | Parameter | Value | INIT | Basis |
|---|---|---|---|---|
| M6 | Waveform | 0 + (Square, Saw, In 1, In 2, Double Saw) | 1 = Saw | T |
| M7 | Octave | 32 + octave | 32 = 0 | T |
| M8 | Semitone | 57 + semitones (−12…+12) | 57 = 0 | T |
| M9 | Fine tune (cents) | −64…+63 (byte − 64) | 64 = 0 | T |
| M10 | Pitch bend range | 64 + semitones | 66 = +2 | T |
| M11 | Pitch level (key tracking); +63 = full | −64…+63 (byte − 64) | 127 = +63 | T |
| M12 | Pitch mod: Wheel | −64…+63 (byte − 64) | 64 = 0 | T |
| M13 | Pitch mod: Env 2 | −64…+63 (byte − 64) | 64 = 0 | T |
| M14 | Pitch mod: Env 3 | −64…+63 (byte − 64) | 64 = 0 | T |
| M15 | Pitch mod: LFO 1 | −64…+63 (byte − 64) | 64 = 0 | T |
| M16 | Pitch mod: LFO 2 | −64…+63 (byte − 64) | 64 = 0 | T |
| M17 | Pitch: Mod Wheel LFO 1 amount | −64…+63 (byte − 64) | 70 = +6 | T |
| M18 | Pitch: Aftertouch LFO 1 amount | −64…+63 (byte − 64) | 70 = +6 | T |
| M19 | Harden / soften | 0–127 | 127 | T |
| M20 | Harden / soften mod: Wheel | −64…+63 (byte − 64) | 64 = 0 | T |
| M21 | Harden / soften mod: Env 2 | −64…+63 (byte − 64) | 64 = 0 | P |
| M22 | Harden / soften mod: Env 3 | −64…+63 (byte − 64) | 64 = 0 | P |
| M23 | Harden / soften mod: LFO 1 | −64…+63 (byte − 64) | 64 = 0 | T |
| M24 | Harden / soften mod: LFO 2 | −64…+63 (byte − 64) | 64 = 0 | P |
| M25 | Pulse width, 64 = centre | 0–127 | 64 | T |
| M26 | Width mod: Wheel | −64…+63 (byte − 64) | 64 = 0 | P |
| M27 | Width mod: Env 2 | −64…+63 (byte − 64) | 64 = 0 | P |
| M28 | Width mod: Env 3 | −64…+63 (byte − 64) | 64 = 0 | P |
| M29 | Width mod: LFO 1 | −64…+63 (byte − 64) | 64 = 0 | T |
| M30 | Width mod: LFO 2 | −64…+63 (byte − 64) | 64 = 0 | P |
| M31 | Sync level | 0–127 | 0 | T |
| M32 | Sync mod: Wheel | −64…+63 (byte − 64) | 64 = 0 | P |
| M33 | Sync mod: Env 2 | −64…+63 (byte − 64) | 64 = 0 | P |
| M34 | Sync mod: Env 3 | −64…+63 (byte − 64) | 64 = 0 | P |
| M35 | Sync mod: LFO 1 | −64…+63 (byte − 64) | 64 = 0 | T |
| M36 | Sync mod: LFO 2 | −64…+63 (byte − 64) | 64 = 0 | P |
| M37 | Sync key follow | 0–127 in the manual, 0 / 1 on the display. 0 in nearly all factory programs | 0 | T |
| M38 | Sync skew | −64…+63 (byte − 64) | 64 = 0 | T |
| M39 | Formant width; the INIT 127 leaves the wave as it is | 0–127 | 127 | T |

### Oscillator 2
| Byte | Parameter | Value | INIT | Basis |
|---|---|---|---|---|
| M40 | Waveform | 10 + (Square, Saw, In 1, In 2, Double Saw) | 11 = Saw | T |
| M41 | Octave | 37 + octave | 37 = 0 | P |
| M42 | Semitone | 82 + semitones (−12…+12) | 82 = 0 | T |
| M43 | Fine tune (cents) | −64…+63 (byte − 64) | 64 = 0 | T |
| M44 | Pitch bend range | 64 + semitones | 66 = +2 | T |
| M45 | Pitch level (key tracking); +63 = full | −64…+63 (byte − 64) | 127 = +63 | P |
| M46 | Pitch mod: Wheel | −64…+63 (byte − 64) | 64 = 0 | P |
| M47 | Pitch mod: Env 2 | −64…+63 (byte − 64) | 64 = 0 | P |
| M48 | Pitch mod: Env 3 | −64…+63 (byte − 64) | 64 = 0 | P |
| M49 | Pitch mod: LFO 1 | −64…+63 (byte − 64) | 64 = 0 | T |
| M50 | Pitch mod: LFO 2 | −64…+63 (byte − 64) | 64 = 0 | P |
| M51 | Pitch: Mod Wheel LFO 1 amount | −64…+63 (byte − 64) | 70 = +6 | P |
| M52 | Pitch: Aftertouch LFO 1 amount | −64…+63 (byte − 64) | 70 = +6 | P |
| M53 | Harden / soften | 0–127 | 127 | P |
| M54 | Harden / soften mod: Wheel | −64…+63 (byte − 64) | 64 = 0 | T |
| M55 | Harden / soften mod: Env 2 | −64…+63 (byte − 64) | 64 = 0 | P |
| M56 | Harden / soften mod: Env 3 | −64…+63 (byte − 64) | 64 = 0 | P |
| M57 | Harden / soften mod: LFO 1 | −64…+63 (byte − 64) | 64 = 0 | P |
| M58 | Harden / soften mod: LFO 2 | −64…+63 (byte − 64) | 64 = 0 | P |
| M59 | Pulse width, 64 = centre | 0–127 | 64 | T |
| M60 | Width mod: Wheel | −64…+63 (byte − 64) | 64 = 0 | P |
| M61 | Width mod: Env 2 | −64…+63 (byte − 64) | 64 = 0 | P |
| M62 | Width mod: Env 3 | −64…+63 (byte − 64) | 64 = 0 | P |
| M63 | Width mod: LFO 1 | −64…+63 (byte − 64) | 64 = 0 | P |
| M64 | Width mod: LFO 2 | −64…+63 (byte − 64) | 64 = 0 | P |
| M65 | Sync level | 0–127 | 0 | P |
| M66 | Sync mod: Wheel | −64…+63 (byte − 64) | 64 = 0 | P |
| M67 | Sync mod: Env 2 | −64…+63 (byte − 64) | 64 = 0 | P |
| M68 | Sync mod: Env 3 | −64…+63 (byte − 64) | 64 = 0 | P |
| M69 | Sync mod: LFO 1 | −64…+63 (byte − 64) | 64 = 0 | P |
| M70 | Sync mod: LFO 2 | −64…+63 (byte − 64) | 64 = 0 | P |
| M71 | Sync key follow | 0–127 in the manual, 0 / 1 on the display. 0 in nearly all factory programs | 0 | P |
| M72 | Sync skew | −64…+63 (byte − 64) | 64 = 0 | P |
| M73 | Formant width; the INIT 127 leaves the wave as it is | 0–127 | 127 | P |

### Oscillator 3
| Byte | Parameter | Value | INIT | Basis |
|---|---|---|---|---|
| M74 | Waveform | 20 + (Square, Saw, In 1, In 2, Double Saw) | 21 = Saw | T |
| M75 | Octave | 42 + octave | 42 = 0 | P |
| M76 | Semitone | 107 + semitones (−12…+12) | 107 = 0 | T |
| M77 | Fine tune (cents) | −64…+63 (byte − 64) | 64 = 0 | T |
| M78 | Pitch bend range | 64 + semitones | 66 = +2 | T |
| M79 | Pitch level (key tracking); +63 = full | −64…+63 (byte − 64) | 127 = +63 | P |
| M80 | Pitch mod: Wheel | −64…+63 (byte − 64) | 64 = 0 | P |
| M81 | Pitch mod: Env 2 | −64…+63 (byte − 64) | 64 = 0 | P |
| M82 | Pitch mod: Env 3 | −64…+63 (byte − 64) | 64 = 0 | P |
| M83 | Pitch mod: LFO 1 | −64…+63 (byte − 64) | 64 = 0 | T |
| M84 | Pitch mod: LFO 2 | −64…+63 (byte − 64) | 64 = 0 | P |
| M85 | Pitch: Mod Wheel LFO 1 amount | −64…+63 (byte − 64) | 70 = +6 | P |
| M86 | Pitch: Aftertouch LFO 1 amount | −64…+63 (byte − 64) | 70 = +6 | P |
| M87 | Harden / soften | 0–127 | 127 | P |
| M88 | Harden / soften mod: Wheel | −64…+63 (byte − 64) | 64 = 0 | T |
| M89 | Harden / soften mod: Env 2 | −64…+63 (byte − 64) | 64 = 0 | P |
| M90 | Harden / soften mod: Env 3 | −64…+63 (byte − 64) | 64 = 0 | P |
| M91 | Harden / soften mod: LFO 1 | −64…+63 (byte − 64) | 64 = 0 | P |
| M92 | Harden / soften mod: LFO 2 | −64…+63 (byte − 64) | 64 = 0 | P |
| M93 | Pulse width, 64 = centre | 0–127 | 64 | T |
| M94 | Width mod: Wheel | −64…+63 (byte − 64) | 64 = 0 | P |
| M95 | Width mod: Env 2 | −64…+63 (byte − 64) | 64 = 0 | P |
| M96 | Width mod: Env 3 | −64…+63 (byte − 64) | 64 = 0 | P |
| M97 | Width mod: LFO 1 | −64…+63 (byte − 64) | 64 = 0 | P |
| M98 | Width mod: LFO 2 | −64…+63 (byte − 64) | 64 = 0 | P |
| M99 | Sync level | 0–127 | 0 | P |
| M100 | Sync mod: Wheel | −64…+63 (byte − 64) | 64 = 0 | P |
| M101 | Sync mod: Env 2 | −64…+63 (byte − 64) | 64 = 0 | P |
| M102 | Sync mod: Env 3 | −64…+63 (byte − 64) | 64 = 0 | P |
| M103 | Sync mod: LFO 1 | −64…+63 (byte − 64) | 64 = 0 | P |
| M104 | Sync mod: LFO 2 | −64…+63 (byte − 64) | 64 = 0 | P |
| M105 | Sync key follow | 0–127 in the manual, 0 / 1 on the display. 0 in nearly all factory programs | 0 | P |
| M106 | Sync skew | −64…+63 (byte − 64) | 64 = 0 | P |
| M107 | Formant width; the INIT 127 leaves the wave as it is | 0–127 | 127 | P |

### Mixer
| Byte | Parameter | Value | INIT | Basis |
|---|---|---|---|---|
| M108 | Osc 1 level | 0–127 | 64 | T |
| M109 | Osc 1 level mod: Wheel | −64…+63 (byte − 64) | 64 = 0 | P |
| M110 | Osc 1 level mod: Env 2 | −64…+63 (byte − 64) | 64 = 0 | P |
| M111 | Osc 1 level mod: Env 3 | −64…+63 (byte − 64) | 64 = 0 | P |
| M112 | Osc 1 level mod: LFO 1 | −64…+63 (byte − 64) | 64 = 0 | T |
| M113 | Osc 1 level mod: LFO 2 | −64…+63 (byte − 64) | 64 = 0 | P |
| M114 | Osc 2 level | 0–127 | 64 | T |
| M115 | Osc 2 level mod: Wheel | −64…+63 (byte − 64) | 64 = 0 | P |
| M116 | Osc 2 level mod: Env 2 | −64…+63 (byte − 64) | 64 = 0 | P |
| M117 | Osc 2 level mod: Env 3 | −64…+63 (byte − 64) | 64 = 0 | P |
| M118 | Osc 2 level mod: LFO 1 | −64…+63 (byte − 64) | 64 = 0 | P |
| M119 | Osc 2 level mod: LFO 2 | −64…+63 (byte − 64) | 64 = 0 | P |
| M120 | Osc 3 level | 0–127 | 64 | T |
| M121 | Osc 3 level mod: Wheel | −64…+63 (byte − 64) | 64 = 0 | P |
| M122 | Osc 3 level mod: Env 2 | −64…+63 (byte − 64) | 64 = 0 | P |
| M123 | Osc 3 level mod: Env 3 | −64…+63 (byte − 64) | 64 = 0 | P |
| M124 | Osc 3 level mod: LFO 1 | −64…+63 (byte − 64) | 64 = 0 | P |
| M125 | Osc 3 level mod: LFO 2 | −64…+63 (byte − 64) | 64 = 0 | P |
| M126 | Ring Mod 1*3 level | 0–127 | 0 | T |
| M127 | Ring Mod 1*3 level mod: Wheel | −64…+63 (byte − 64) | 64 = 0 | T |
| M128 | Ring Mod 1*3 level mod: Env 2 | −64…+63 (byte − 64) | 64 = 0 | P |
| M129 | Ring Mod 1*3 level mod: Env 3 | −64…+63 (byte − 64) | 64 = 0 | P |
| M130 | Ring Mod 1*3 level mod: LFO 1 | −64…+63 (byte − 64) | 64 = 0 | T |
| M131 | Ring Mod 1*3 level mod: LFO 2 | −64…+63 (byte − 64) | 64 = 0 | P |
| M132 | Ring Mod 2*3 level | 0–127 | 0 | T |
| M133 | Ring Mod 2*3 level mod: Wheel | −64…+63 (byte − 64) | 64 = 0 | P |
| M134 | Ring Mod 2*3 level mod: Env 2 | −64…+63 (byte − 64) | 64 = 0 | P |
| M135 | Ring Mod 2*3 level mod: Env 3 | −64…+63 (byte − 64) | 64 = 0 | P |
| M136 | Ring Mod 2*3 level mod: LFO 1 | −64…+63 (byte − 64) | 64 = 0 | T |
| M137 | Ring Mod 2*3 level mod: LFO 2 | −64…+63 (byte − 64) | 64 = 0 | P |
| M138 | Noise level | 0–127 | 0 | T |
| M139 | Noise level mod: Wheel | −64…+63 (byte − 64) | 64 = 0 | T |
| M140 | Noise level mod: Env 2 | −64…+63 (byte − 64) | 64 = 0 | P |
| M141 | Noise level mod: Env 3 | −64…+63 (byte − 64) | 64 = 0 | P |
| M142 | Noise level mod: LFO 1 | −64…+63 (byte − 64) | 64 = 0 | T |
| M143 | Noise level mod: LFO 2 | −64…+63 (byte − 64) | 64 = 0 | P |
| M185 | Noise harden / soften | 0–127 | 127 | T |
| M186 | Noise harden / soften mod: Wheel | −64…+63 (byte − 64) | 0 = −64 | T |
| M187 | Noise harden / soften mod: Env 2 | −64…+63 (byte − 64) | 64 = 0 | P |
| M188 | Noise harden / soften mod: Env 3 | −64…+63 (byte − 64) | 64 = 0 | P |
| M189 | Noise harden / soften mod: LFO 1 | −64…+63 (byte − 64) | 64 = 0 | T |
| M190 | Noise harden / soften mod: LFO 2 | −64…+63 (byte − 64) | 64 = 0 | P |
| X3 | Switches, added together | 1 Ring Mod 1*3 FM, 2 Ring Mod 2*3 FM, 4 Noise FM, 8 LFO 1 delay fade Out, 16 LFO 2 delay fade Out (inferred), 32 Oscs filter bypass | 0 | T |

### Filter
| Byte | Parameter | Value | INIT | Basis |
|---|---|---|---|---|
| M191 | Type (6–14: the Special filters) | 3 + (Low, Band, High, Res LPF, Res BPF, Res HPF, Notch, LPF+LPF, BPF+BPF, HPF+HPF, LPF+BPF, BPF+LPF) | 3 = Low | T |
| M192 | Slope | 0 + (12 dB, 18 dB, 24 dB) | 0 = 12 dB | T |
| M193 | Special filter width, coarse | Rounded copy of X7; use X7 when there is a second message | 64 | T |
| X7 | Special filter width | 0–127 | 64 | T |
| M194 | Overdrive | 0–127 | 16 | T |
| X30 | Overdrive curve | −64…+63 (byte − 64) | 64 = 0 | T |
| M195 | Frequency | 0–127 | 127 | T |
| M196 | Frequency mod: Wheel | −64…+63 (byte − 64) | 64 = 0 | T |
| M197 | Frequency mod: Aftertouch | −64…+63 (byte − 64) | 64 = 0 | T |
| M198 | Frequency mod: Env 2 | −64…+63 (byte − 64) | 64 = 0 | T |
| M199 | Frequency mod: Env 3 | −64…+63 (byte − 64) | 64 = 0 | T |
| M200 | Frequency mod: LFO 1 | −64…+63 (byte − 64) | 64 = 0 | T |
| M201 | Frequency mod: LFO 2 | −64…+63 (byte − 64) | 64 = 0 | T |
| M202 | Frequency: Mod Wheel LFO 2 amount | −64…+63 (byte − 64) | 64 = 0 | T |
| M203 | Frequency: Aftertouch LFO 2 amount | −64…+63 (byte − 64) | 64 = 0 | T |
| M204 | Key tracking | −64…+63 (byte − 64) | 127 = +63 | T |
| M205 | Resonance | 0–127 | 0 | T |
| M206 | Resonance mod (Special filters: width): Wheel | −64…+63 (byte − 64) | 64 = 0 | T |
| M207 | Resonance mod (Special filters: width): Aftertouch | −64…+63 (byte − 64) | 64 = 0 | T |
| M208 | Resonance mod (Special filters: width): Env 2 | −64…+63 (byte − 64) | 64 = 0 | P |
| M209 | Resonance mod (Special filters: width): Env 3 | −64…+63 (byte − 64) | 64 = 0 | P |
| M210 | Resonance mod (Special filters: width): LFO 1 | −64…+63 (byte − 64) | 64 = 0 | T |
| M211 | Resonance mod (Special filters: width): LFO 2 | −64…+63 (byte − 64) | 64 = 0 | P |
| M212 | Resonance: Mod Wheel LFO 2 amount | −64…+63 (byte − 64) | 64 = 0 | T |
| M213 | Resonance: Aftertouch LFO 2 amount | −64…+63 (byte − 64) | 64 = 0 | T |
| M214 | Q normalise | 0–127 | 0 | T |

### Envelope 1
| Byte | Parameter | Value | INIT | Basis |
|---|---|---|---|---|
| M178 | Attack | 0–127 | 8 | T |
| M179 | Decay | 0–127 | 0 | T |
| M180 | Sustain | 0–127 | 127 | T |
| M181 | Release | 0–127 | 8 | T |
| M182 | Velocity | −64…+63 (byte − 64) | 64 = 0 | T |
| M183 | Mod Wheel amount | −64…+63 (byte − 64) | 64 = 0 | T |
| M184 | Aftertouch amount | −64…+63 (byte − 64) | 64 = 0 | T |
| X4 | Key track | −64…+63 (byte − 64) | 64 = 0 | T |
| X13 | Attack–decay repeat | 0–127 | 0 | T |
| X16 | Sustain time | 0–127 | 127 | T |
| X19 | Sustain rate | −64…+63 (byte − 64) | 64 = 0 | T |
| X22 | Level track | −64…+63 (byte − 64) | 64 = 0 | T |
| X25 | Level track note | MIDI note number | 60 = C3 | T |

### Envelope 2
| Byte | Parameter | Value | INIT | Basis |
|---|---|---|---|---|
| M172 | Attack | 0–127 | 0 | T |
| M173 | Decay | 0–127 | 0 | T |
| M174 | Sustain | 0–127 | 127 | T |
| M175 | Release | 0–127 | 0 | T |
| M176 | Velocity | −64…+63 (byte − 64) | 64 = 0 | T |
| M177 | Delay | 0–127 | 0 | T |
| X5 | Key track | −64…+63 (byte − 64) | 64 = 0 | P |
| X14 | Attack–decay repeat | 0–127 | 0 | P |
| X17 | Sustain time | 0–127 | 127 | P |
| X20 | Sustain rate | −64…+63 (byte − 64) | 64 = 0 | P |
| X23 | Level track | −64…+63 (byte − 64) | 64 = 0 | P |
| X26 | Level track note | MIDI note number | 60 = C3 | P |

### Envelope 3
| Byte | Parameter | Value | INIT | Basis |
|---|---|---|---|---|
| M166 | Attack | 0–127 | 0 | T |
| M167 | Decay | 0–127 | 0 | P |
| M168 | Sustain | 0–127 | 127 | P |
| M169 | Release | 0–127 | 0 | T |
| M170 | Velocity | −64…+63 (byte − 64) | 64 = 0 | P |
| M171 | Delay | 0–127 | 0 | P |
| X6 | Key track | −64…+63 (byte − 64) | 64 = 0 | P |
| X15 | Attack–decay repeat | 0–127 | 0 | P |
| X18 | Sustain time | 0–127 | 127 | P |
| X21 | Sustain rate | −64…+63 (byte − 64) | 64 = 0 | P |
| X24 | Level track | −64…+63 (byte − 64) | 64 = 0 | P |
| X27 | Level track note | MIDI note number | 60 = C3 | T |

### LFO 1
| Byte | Parameter | Value | INIT | Basis |
|---|---|---|---|---|
| M144 | Delay | 0–127 | 0 | T |
| M145 | Waveform | 16 + (Square, Saw, Triangle, Sample & Hold) | 18 = Triangle | T |
| M146 | Offset | 0–127 | 0 | I |
| M147 | Speed | 0–127 | 0 | T |
| M148 | Speed mod: Env 3 | −64…+63 (byte − 64) | 64 = 0 | T |
| M149 | Speed mod: Mod Wheel | −64…+63 (byte − 64) | 64 = 0 | T |
| M150 | Speed mod: Aftertouch | −64…+63 (byte − 64) | 64 = 0 | T |
| M151 | Clock sync | 0 = Off, 1–34 = Appendix D number + 1 | 0 = Off | T |
| M152 | Triggering | 24 + (Freewheel, Keysync) | 25 = Keysync | T |
| M153 | Delay trigger | 124 + (Multi, Single) | 124 = Multi | T |
| M164 | Speed range | 28 + (Slow, Normal, Fast) | 28 = Slow | T |
| X0 | Slew | 0–127 | 0 | T |

### LFO 2
| Byte | Parameter | Value | INIT | Basis |
|---|---|---|---|---|
| M154 | Delay | 0–127 | 0 | T |
| M155 | Waveform | 20 + (Square, Saw, Triangle, Sample & Hold) | 22 = Triangle | T |
| M156 | Offset | 0–127 | 0 | I |
| M157 | Speed | 0–127 | 0 | T |
| M158 | Speed mod: Env 3 | −64…+63 (byte − 64) | 64 = 0 | P |
| M159 | Speed mod: Mod Wheel | −64…+63 (byte − 64) | 64 = 0 | P |
| M160 | Speed mod: Aftertouch | −64…+63 (byte − 64) | 64 = 0 | P |
| M161 | Clock sync | 0 = Off, 1–34 = Appendix D number + 1 | 0 = Off | P |
| M162 | Triggering | 26 + (Freewheel, Keysync) | 27 = Keysync | T |
| M163 | Delay trigger | 126 + (Multi, Single) | 126 = Multi | P |
| M165 | Speed range | 31 + (Slow, Normal, Fast) | 31 = Slow | P |
| X1 | Slew | 0–127 | 0 | P |

Delay fade In / Out of both LFOs: see X3 under Mixer.

### Voice and pitch
| Byte | Parameter | Value | INIT | Basis |
|---|---|---|---|---|
| M215 | Portamento time | 0–127 | 0 | T |
| M216 | Glide type | 42 + (Normal, Auto, 2 semitones down, 2 up, 5 down, 5 up, 7 down, 7 up, 12 down, 12 up) | 42 = Normal | T |
| M217 | Portamento type | 120 + (Portamento, Glissando) | 120 = Portamento | T |
| M218 | Portamento mode | 122 + (Linear, Exponential) | 123 = Exponential | T |
| M219 | Envelope triggering | 34 + 4 (Env 1 Single) + 2 (Env 2 Single) + 1 (Env 3 Single) | 34 = all Multi | T |
| M220 | Program level | 0–127 | 63 | T |
| M221 | Osc / poly mode, added together | 1 Ensemble (else Percussive), 2 Poly mode 2 (else 1). Higher bits, up to 64, are used in factory programs: unknown | 0 = Percussive, Poly mode 1 | T |
| M222 | Polyphony and unison | Bits 0–1: 1 Mono, 2 Poly. Bits 2–4: unison voices − 2. Bit 5: unison on. Bit 6: always 1 | 66 = Poly, unison off, 2 voices | T |
| X2 | Unison detune | 0–127 | 0 | T |
| X8 | VCO drift | 0–127 | 0 | T |
| X28 | Osc start phase | 0–127 | 0 | T |
| X29 | Drum played as | MIDI note number. Varies between the programs of the Drum Maps | 60 = C3 | I |

### Arpeggiator
| Byte | Parameter | Value | INIT | Basis |
|---|---|---|---|---|
| M223 | Speed | BPM − 64 (64–191 BPM) | 56 = 120 BPM | T |
| M224 | Pattern bank (V, W inferred) | 76 + (Mono, Poly, User U, User V, User W) | 76 = Mono | T |
| M225 | Pattern number | 0–127 | 0 | T |
| M226 | Velocity | 86 + (Played, Full, Half, Programmed) | 86 = Played | T |
| M227 | Key sync | 74 + (On, Off) | 75 = Off | T |
| M228 | Fill in | 122 + (Off-Up, On-Up, Off-Down, On-Down, Off-Played, On-Played) | 123 = On-Up | I |
| M229 | Quantise | 81 + (Off, Mode 1, Mode 2, Mode 3, Mode 4) | 85 = Mode 4 | I |
| M230 | Octaves | Number of octaves | 1 = 1 octave | T |
| M231 | Latch | 0 + (Off, On) | 0 = Off | T |
| M232 | Latch type | 79 + (Constant, Pattern) | 79 = Constant | I |
| M233 | Mute | 4 + (Off, On) | 4 = Off | T |
| M234 | Arpeggiator on | 72 + (On, Off) | 73 = Off | T |
| M235 | Unknown | 92 in every factory program | 92 | – |
| M236 | Clock division | Appendix D number (no Off) | 4 = 8th triplet | T |
| X32 | Gate time | 0–127 | 0 | T |

Gate time steps up to OS 1.x: 0–33 = 25%, 34–49 = 50%, 50–67 = 75%, 68–83 = 99%, 84–127 = Tied. OS 2.0 has 1–99%.

### Effects: distortion, EQ, comb filter
| Byte | Parameter | Value | INIT | Basis |
|---|---|---|---|---|
| M238 | Distortion level | 0–127 | 0 | T |
| M239 | Distortion Mod Wheel depth | −64…+63 (byte − 64) | 64 = 0 | I |
| X58 | Distortion output level | 0–127 | 64 | T |
| X59 | Distortion gain compensate | −64…+63 (byte − 64) | 112 = +48 | T |
| X60 | Distortion curve | −64…+63 (byte − 64) | 64 = 0 | I |
| M240 | EQ bass | −64…+63 (byte − 64) | 64 = 0 | T |
| M241 | EQ treble | −64…+63 (byte − 64) | 64 = 0 | T |
| M242 | Comb frequency | 0–127 | 64 | T |
| M243 | Comb boost | −64…+63 (byte − 64) | 64 = 0 | T |
| X64 | Comb speed | 0–127 | 30 | T |
| X65 | Comb depth | −63…+64, 64 near the centre; which way it runs is not settled | 64 = about 0 | T |
| X63 | Comb spread | −64…+63 (byte − 64) | 64 = 0 | T |
| X62 | Comb frequency Mod Wheel amount | −64…+63 (byte − 64) | 64 = 0 | T |
| X61 | Comb boost Mod Wheel amount | −64…+63 (byte − 64) | 64 = 0 | T |

### Effects: chorus / flanger / phaser
| Byte | Parameter | Value | INIT | Basis |
|---|---|---|---|---|
| M254 | Level | 0–127 | 0 | T |
| M255 | Mod Wheel depth | −64…+63 (byte − 64) | 64 = 0 | I |
| M256 | Speed | 0–127 | 27 | T |
| M257 | Mod depth | 0–127 | 33 | T |
| M258 | Feedback | −64…+63 (byte − 64) | 64 = 0 | T |
| M259 | Type | Bits 0–1: 0 Quad chorus, 1 Chorus / Flanger, 2 Phaser. Higher bits (usually 36) unknown | 37 = Chorus / Flanger | T |
| X56 | Wheel mode | 0 FX amount, 2 Threshold | 0 = FX amount | T |
| X57 | Unknown | 0–2 in factory programs | 0 | – |
| X66 | Delay | 0–127 | 0 | T |
| X67 | LFO wave | −64…+63 (byte − 64); −24 shows Sine, +24 shows Triangle | 64 = 0 | T |
| X68 | Stereo width | 0–127 | 127 | T |
| X69 | Speed 2 | 0–127 | 60 | T |
| X70 | Inertia | 0–127 | 64 | T |

### Effects: delay
| Byte | Parameter | Value | INIT | Basis |
|---|---|---|---|---|
| M260 | Level | 0–127 | 0 | T |
| M261 | Mod Wheel depth | −64…+63 (byte − 64) | 64 = 0 | T |
| M262 | Time | 0–127 | 75 | T |
| M263 | Feedback | 0–127 | 20 | T |
| M264 | HF damp | 0–127 | 20 | T |
| M265 | Ratio (107, 108: OS 2.0, inferred) | 96 + (1:1, 1:0.75, 0.75:1, 1:0.66, 0.66:1, 1:0.5, 0.5:1, 1:0.33, 0.33:1, 1:0.25, 0.25:1, 1:Off, Off:1) | 101 = 1:0.5 | T |
| M266 | Stereo width | 0–127 | 127 | T |
| M267 | Clock sync | 0 = Off, 1–34 = Appendix D number + 1 | 7 = 8th | T |

### Effects: reverb
| Byte | Parameter | Value | INIT | Basis |
|---|---|---|---|---|
| M249 | Level | 0–127 | 0 | T |
| M250 | Mod Wheel depth | −64…+63 (byte − 64) | 64 = 0 | T |
| M251 | Decay | 0–127 | 80 | T |
| M252 | HF damp | 0–127 | 20 | T |
| M253 | Type and early reflections | 8 × type + early ref level (0–7); types below | 78 = Medium type 2, 6 | T |

Reverb types: 0 Gated reverse, 1 Gated rising, 2 Gated gentle, 3 Gated falling, 4 Dry chamber, 5 Echo chamber, 6 Small room, 7 Big room, 8 Medium type 1, 9 Medium type 2, 10 Medium plate 1, 11 Medium plate 2, 12 Large type 1, 13 Large type 2, 14 Large plate 1, 15 Large plate 2.

### Effects: pan and routing
| Byte | Parameter | Value | INIT | Basis |
|---|---|---|---|---|
| M244 | Dry level | 0–127 | 127 | I |
| M245 | Pan position | −64…+63 (byte − 64) | 62 = −2 | T |
| M246 | Pan speed | 0–127 | 34 | T |
| M247 | Pan depth | 0–127 | 0 | T |
| M248 | Pan type (57, 58 inferred) | 55 + (Autopan, Tremolo, L–R, R–L) | 55 = Autopan | T |
| M268 | Fx configuration | 0–18, probably in the order below | 0 = D+R+C | I |
| M269 | Configuration morph | 0–127 | 0 | I |
| M237 | Unknown | 2 in most factory programs | 2 | – |

Configurations (D delay, R reverb, C chorus): 0 D+R+C, 1 D>R>C, 2 D>C>R, 3 R>D>C, 4 R>C>D, 5 C>D>R, 6 C>R>D, 7 D+[R>C], 8 D+[C>R], 9 R+[D>C], 10 R+[C>D], 11 C+[D>R], 12 C+[R>D], 13 D>[R+C], 14 R>[D+C], 15 C>[D+R], 16 [R+C]>D, 17 [D+C]>R, 18 [D+R]>C.

### Not identified

| Bytes | What is known |
|---|---|
| X9 | 64 in most programs, 61–66 in others |
| X10, X11, X12 | 60, 36 and 76 in every program |
| X31 | 0, except in one factory program |
| X38–41, X72–74 | 0 in nearly all programs, else 2–23. Probably the seven clock syncs new in OS 2.0 (LFO 1 and 2 delay, Env 2 and 3 delay, chorus, pan, comb); which is which is not known |
| X33–37, X42–55, X71, X75–87 | 0 in every program |

Other OS 2.0 settings without a known byte: LFO delay mode (Fade / Gate), Drum one-shot and Pan effects.

## Appendix D: Clock divisions

T = triplet, D = dotted.

| No. | Division | No. | Division | No. | Division |
|---|---|---|---|---|---|
| 0 | 32nd T | 12 | 2nd | 24 | 7 bar T |
| 1 | 32nd | 13 | 1 bar T | 25 | 5 bars |
| 2 | 16th T | 14 | 2nd D | 26 | 8 bar T |
| 3 | 16th | 15 | 1 bar | 27 | 6 bars |
| 4 | 8th T | 16 | 2 bar T | 28 | 7 bars |
| 5 | 16th D | 17 | 1 bar D | 29 | 5 bar D |
| 6 | 8th | 18 | 2 bars | 30 | 8 bars |
| 7 | 4th T | 19 | 4 bar T | 31 | 6 bar D |
| 8 | 8th D | 20 | 3 bars | 32 | 7 bar D |
| 9 | 4th | 21 | 5 bar T | 33 | 8 bar D |
| 10 | 2nd T | 22 | 4 bars |  |  |
| 11 | 4th D | 23 | 3 bar D |  |  |
