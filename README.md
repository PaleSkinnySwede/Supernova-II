# Novation Supernova II

*The Missing MIDI Implementation Manual*

Information about the Novation Supernova II synthesiser, starting with what its manual leaves out: how a program is stored in a System Exclusive dump, byte by byte.

## MIDI implementation

| File | |
|---|---|
| [MIDI-IMPLEMENTATION.md](MIDI-IMPLEMENTATION.md) | To read here on GitHub, or to search |
| [MIDI-IMPLEMENTATION.pdf](MIDI-IMPLEMENTATION.pdf) | The same, for printing (A4, 17 pages) |

It contains:

- **MIDI Implementation Chart**, in the MMA/AMEI version 2.0 layout: basic information, clock and sync, and all 128 control numbers
- **Appendix A:** bank numbers
- **Appendix B:** the System Exclusive message types
- **Appendix C:** the program data, with each byte's parameter, values and INIT setting
- **Appendix D:** the clock divisions

### Example: finding the filter frequency

A stored program is sent as two messages. The first one looks like this:

```
F0 00 20 29 01 <model> <device> 02 <bank> <slot> <16-character name> <270 data bytes> F7
```

In Appendix C, the filter frequency is byte **M195**. In a stored program, M0 is at position 26, counting `F0` as 0. The filter frequency is therefore at position 26 + 195 = **221**, with a value of 0–127.

## How the bytes were found

By changing one setting at a time, dumping the program and comparing it with the dump before. The result was then checked against the 1,024 programs of the OS 2.0 sound set.

Not every byte was tested on its own, so each one is marked:

| Mark | Meaning |
|---|---|
| T | Tested: changing this one setting moved this byte |
| P | By pattern: it sits where its tested neighbours say it should |
| I | Inferred from its values, the factory programs or the manual: likely, not certain |

## What is still missing

- The NRPN table
- The format of dump requests
- The contents of performances and arpeggiator patterns (only their message types are listed)
- Which bytes hold some of the settings added in OS 2.0, such as the new clock syncs
- A few bytes whose purpose is unknown
- Rows marked "Not documented" in the chart, which the manuals do not mention

## Contributing

Corrections and additions are welcome, especially from anyone with the hardware. Please [open an issue](https://github.com/PaleSkinnySwede/Supernova-II/issues) and include:

- the OS version, and whether it is the keyboard or the rack
- the setting you changed, with its value before and after
- a dump from before and one from after, if you can

## Disclaimer

This is an unofficial project, not connected to or endorsed by Novation. Novation and Supernova are trademarks of their respective owner. Back up your synth before sending it any System Exclusive data: a stored dump overwrites the program in that slot.

## License

[GPL-3.0](LICENSE)
