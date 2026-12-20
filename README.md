# Christmas LED Bauble PCB

![pcb render](images/PCB-render.png)

This is a custom PCB shaped like a bauble that flashes a series of 10 LED's in sequence using a combination of a 555 timing circuit and a 4017 IC to drive the LED's

It also has a custom silkscreen saying "Merry Christmas"

All the files in [temp/](temp/) are temporary to pass the repo checks, as it isn't picking up the EasyEDA files. (They are not full, just exactly copied from the EasyEDA .json files)

## the PCB

Was made in EasyEDA.

The entire project can be downloaded and imported from [this](EasyEDA-Christmas-PCB.zip) .zip file without need to be unzipped.

The gerber file to get the PCB made can be found [here](Gerbers.zip)

![Schematic](images/PCB-Schematic.png)

![Routing](images/PCB-routing.png)

For the unzipped zip file contents, see [Schematic.json](1-Schematic_Christmas_PCB.json) and [PCB-PCB.json](1-PCB_PCB_Christmas_PCB.json)

## BOM

![JLCPCB costs](images/PCB-cost.png)

So from JLCPCB, just the PCB is $2

Then there are 2 options for assembly
- JLCPCB PCBA, which adds another $62.21 totalling $64.21
- Buying the parts from LCSC, which adds $5.02, totalling $7.02 (Parts BOM can be seen [here](BOM_Christmas_PCB_2026-12-20.csv))

Shipping is not included in any of those prices, and will likely add on another $10 to the total.