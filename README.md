# Amplifier-to-ADC Board

A small mixed-signal board that takes an analog input through an op-amp stage and feeds it to an **8-bit ADC**. The converter's eight digital outputs are brought out to individual LEDs, making the conversion state easy to inspect visually.

The schematic provides differential input terminals, a 5 V supply, an op-amp front end, ADC reference connections, and LED output indicators. The project is documented in Altium Designer.

## Schematic

![Amplifier and 8-bit ADC schematic with LED outputs](docs/images/adc-schematic.jpg)

## PCB views

**Routed board**

![Routed amplifier-to-ADC PCB layout](docs/images/adc-pcb.jpg)

**3D assembly preview**

![3D preview of the amplifier-to-ADC board](docs/images/adc-3d.jpg)

These are CAD views of the design, not photographs of a manufactured or tested board.

## Bill of materials

- [Download the supplied BOM CSV](BOM.csv)

The supplied export contains generic component descriptions rather than fully specified purchasing details. Confirm the op-amp, ADC, resistor values, capacitor values, and footprints against the schematic before procurement.

## Project files

- [Altium project](AmpToADC_Project.PrjPcb)
- [Schematic](Sheet1.SchDoc)
- [PCB document](PCB1.PcbDoc)
