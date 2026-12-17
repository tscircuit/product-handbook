# NEMA motor controller series

- **Motor-current routing.** Keep motor supply, winding outputs, and shunt load paths on the top or bottom copper layers. Check trace widths, narrow pad escapes, and vias against the expected current and copper weight.
- **Thermal vias and ground.** Verify that the driver's exposed pad connects to solid ground copper through thermal vias. Check the drill and solder mask files for the intended via-in-pad treatment.
- **Current and voltage sensing.** Run separate Kelvin sense traces directly from each shunt pad. Confirm that the MCU can read the measured supply voltage and USB-PD power-good.
- **USB-C connector placement.** On all motor controllers, place the data USB-C port on the left and the power USB-C port on the right when facing the connector openings. Use the standard 12.85 mm center-to-center spacing between the ports. Verify the placement and spacing in the PCB layout and the 1:1 mechanical template before fabrication.
- **Mechanical fit.** Use a 1:1 template or printed test plate on the actual motor to verify rear mounting holes, shaft clearance, and connector or cable exit.
- **Assembly orientation.** In JLCPCB's placement preview, check LED cathodes and IC pin 1 against the datasheets and board markings. Verify any automatic rotations before approving assembly.
- **Fabrication files.** Run DRC and check the exported copper for shorts and opens across all four layers. Review the outline, plated and nonplated drills, and copper clearances against the order settings.
