# Keypad LED Pattern Selector

A 4x4 keypad chooses one of eight LED animations on an 8-LED string. Keys 1-8
pick the pattern, any other key turns the LEDs off, and the choice is shown on a
16x2 LCD.

## Hardware

| Signal | Pin |
| --- | --- |
| 8 LEDs | PORTB |
| 4x4 keypad | `HKPD` driver pins (see `HKPD_config.h`) |
| 16x2 LCD | `HLCD` driver pins (see `HLCD_config.h`) |

Key map: `1` flash, `2` shift left, `3` shift right, `4` converge, `5` diverge,
`6` ping-pong, `7` snake, `8` converge/diverge.

## Structure

- `Main.c` — reads the keypad and dispatches to one function per animation.
- `HKPD_config.h`, `HKPD_interface.h`, `HKPD_private.h`, `HKPD_program.c` —
  keypad driver.
- `HLCD/` — LCD driver (`HLCD_interface.h`, `HLCD_config.h`, `HLCD_private.h`,
  `HLCD_program.c`); it also carries its own copy of `main.c`, a leftover from
  the course template.
- `MDIO/` — DIO driver used by both HAL drivers.
- `BIT_MATH.h`, `STD_Types.h` — copies at the project root.
- `.cproject`, `.project`, `.settings/` — Eclipse AVR project files.
- `WhatsApp Video ...mp4` — demo video.

## Build and run

Target is an AVR ATmega32 at 8 MHz.

```sh
avr-gcc -mmcu=atmega32 -DF_CPU=8000000UL -Os -I. -o main.elf Main.c MDIO/MDIO_Program.c HLCD/HLCD_program.c HKPD_program.c
avr-objcopy -O ihex main.elf main.hex
avrdude -c usbasp -p m32 -U flash:w:main.hex
```

## License

MIT, see [LICENSE](LICENSE).
