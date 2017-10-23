## Schematic
The only thing you need to do to control the oven is connect the two relay output wires appropriately. All the Reflowduino does is control the live (L) wire from the AC outlet on/off while the other neutral (N) prong is always connected. In the US the live prong is the straight, narrower prong whereas the neutral one widens at the end. When the controlled "leg" is connected, power flows to the oven. The following diagram shows the general wiring scheme:

[[https://github.com/botletics/Reflowdiuno/blob/master/Media/General%20Wiring%20Diagram.jpg]]

For the Reflowduino Basic you will have to connect an external relay to the relay control pads on the Reflowduino.

## Wiring
The first thing to do is find the wires from the toaster oven's power cord on the inside. They should be spliced or soldered somewhere inside and the goal is to undo the live wire and stick the Reflowduino in series with that line.