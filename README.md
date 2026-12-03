# Variable Brightness LED Lamp

A custom LED lamp designed from schematic through PCB, firmware,
mechanical enclosure, and final assembly.

## Requirements

- The lamp shall provide a control mechanism that allows the user to turn the light on and off, and adjust its brightness.
- The lamp shall operate from a 5V DC input supplied from an AC-to-DC wall adapter.
- The lamp shall incorporate a custom PCB designed to fit within and mount to a 3D-printed enclosure.

## System Architecture

![System Architecture](docs/images/system_architecture.png)

## Electrical Testing

Compare theoretical and measured values at full brightness (100% PWM duty cycle).

| Quantity | Symbol | Theoretical / reference | Measured | Percent error |
| --- | --- | --- | --- | --- |
| Total collector current | I<sub>C</sub> | 100 mA design target | TBD | TBD |
| Base current | I<sub>B</sub> | ≈10 mA target at a forced beta of 10 | TBD | TBD |
| Collector–emitter voltage | V<sub>CE</sub> | 0.20 V assumed in the blue LED calculation | TBD | TBD |
| Datasheet collector–emitter saturation voltage | V<sub>CE(sat)</sub> | 0.20 V max at I<sub>C</sub> = 10 mA and I<sub>B</sub> = 1 mA<br>0.30 V max at I<sub>C</sub> = 50 mA and I<sub>B</sub> = 5 mA | — | N/A |
| Blue LED forward voltage | V<sub>F,blue</sub> | 3.2 V typical at 20 mA | TBD | TBD |
| White LED forward voltage | V<sub>F,white</sub> | 3.3 V typical at 20 mA | TBD | TBD |
| Blue LED series resistance | R<sub>LED,blue</sub> | 91 Ω nominal | TBD | TBD |
| White LED series resistance | R<sub>LED,white</sub> | 91 Ω nominal | TBD | TBD |
| Blue LED branch current | I<sub>LED,blue</sub> | 19.78 mA calculated | TBD | TBD |
| White LED branch current | I<sub>LED,white</sub> | 18.68 mA calculated | TBD | TBD |

Record the branch current alongside each measured forward voltage. For percent
error against the datasheet's typical forward voltages, use measurements taken
at the datasheet test current of 20 mA.