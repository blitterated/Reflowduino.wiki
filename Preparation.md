## Parts List
You will need the following parts to turn a toaster oven into a PCB reflow oven:
- Reflowduino Pro OR Reflowduino Basic + relay
- Optional LiPo battery
- K-type thermocouple (included with the Reflowduino)
- Toaster Oven
- Smartphone or Bluetooth-enabled device. For now, the app is only for Android. Maybe you all can help me develop apps for other platforms!
- Some scrap wire (wire size can vary depending on what you're using it for)

You will also likely need the following tools:
- Soldering iron
- Solder (do I even need to mention?)
- Heat shrink tubing (for covering solder joints). Remember, we’re dealing with dangerous mains voltages here!
- Small flat-head screwdriver (for screw terminals)
- Pliers
- Your brain! Please don’t do anything stupid and use common sense…

Below is a description of each item in more detail.
### Reflowduino Board
The easiest way to get started is to use the Reflowduino Pro since it comes with a solid-state relay already mounted, which means the only wiring you need to worry about are two output wires of the relay. However, if you want more flexibility in physical mounting or want a beefier relay you can choose your own and use a Reflowduino Basic instead.

### Thermocouple
The thermocouple measures the temperature inside the oven (yes, very hot!) and needs to be a K-type thermocouple.

[[https://github.com/botletics/Reflowdiuno/blob/master/Media/Thermocouple%20Picture.jpg]]

- Loosen the screw terminal on the Reflowduino board with a small screwdriver
- Slightly peel back the outer insulation of the thermocouple covering the insulation of the two individual wires. You should then be able to see 
- Take note of the polarity written next to the screw terminal (red and yellow)
- Insert the wires into the screw terminal and secure by tightening the screws

### Solid-State Relay
The Reflowduino Pro is equipped with a solid-state relay that operates within a control voltage range of 3-15VDC and can handle up to 25A with proper forced convection cooling. Normally it can handle 10A at 240VAC (or 20V at 120VAC) continuously, which is enough for any appliance in the US since the breakers trip at 15A. If you’re simply happy with this you may skip this section, but feel free to read it to enlarge your noggin!

[[https://github.com/botletics/Reflowdiuno/blob/master/Media/Relay%20Closeup.jpg]]

If you have a Reflowduino Basic and want to interface it with a relay, a good option is [this IoT enclosed relay module](https://www.amazon.com/Iot-Relay-Enclosed-High-power-Raspberry/dp/B00WV7GMA2/ref=sr_1_2?s=electronics&ie=UTF8&qid=1508611825&sr=1-2&keywords=iot+relay) which allows you to simply connect the "RLY+" and "RLY-" pins on the Reflowduino to the control pins on the relay module via the provided screw terminals. However, please note that this module isn't a solid-state relay so it may make clicking sounds every time it switches and is not suitable for fast switching, but you won't need fast switching for a reflow oven due to "thermal inertia" of the resistive heating elements.

#### Control Voltage
If you are selecting your own Solid-State Relay (SSR) you will need to make sure that it can be controlled at low voltages since the Reflowduino operates at 3.3V, especially since most large relays that control mains power (120V/240VAC) don’t operate at low control voltages, especially 3.3V. However, as mentioned in the product overview tutorial you have the option of cutting a trace and soldering a jumper to select 5V instead of 3.3V to control the relay, but you will need to plug in the Reflowduino via micro USB since a LiPo battery alone won’t be sufficient.

#### Output Rating
Another thing you should consider is the output current and voltage ratings of relay. The Reflowduino Pro’s relay can handle up to 25A at 240VAC with proper forced convection cooling. Without such cooling it can handle 10A/240VAC continuously, which should be adequate for most purposes, especially in the US where 120VAC is the standard. Additionally, the PCB design incorporates wide top and bottom copper planes to dissipate heat through a multitude of vias. Please note that these planes may get hot during normal operation.

#### Zero-Crossing
Zero-crossing is a feature that some relays have to minimize load spikes and ensure smooth control of a device by waiting until the AC waveform crosses zero, at which point the relay turns it on. Usually these relays can cost a pretty penny (like $8-$10) more than others without zero-crossing. Since the Reflowduino control scheme uses a discrete on/off control of the relay and not a continuous PWM control, zero-crossing isn’t critical and the relay on the Reflowduino Pro doesn’t have this feature. However, if you select your own 

### Toaster Oven
#### Oven Hardware
When shopping for a toaster oven you will need to look for a few things:
- **Heating elements:** The more heating elements the better, as this will give a more uniform heat distribution. If you look at Amazon reviews and people say it can’t even toast a slice of bread in 10 minutes, please don’t buy it. Try to avoid 
- **Metal tray:** You will need a flat metal tray on which to put the PCB if the toaster oven doesn’t already come with one. This is because placing the PCB directly on the grill piece will not heat up the PCB uniformly (the spots directly on top of the grill lines will be hotter than the rest).
- **Simple:** Unless you’re wanting to make your project look like a futuristic space craft you really don’t need tons of knobs, switches, and controls. This will likely just make your life harder because these functions might need to be disabled or bypassed in order to control it with the Reflowduino. Simple and small also usually means less expensive!
- **Small:** The smaller the oven, the more efficient and the more responsive to the control. Choose the right size for the kinds of PCB’s you will be making!
- **Power rating:** Generally 1000W – 1500W should be good enough but it could depend on the configuration.

Personally I used [this 1100W Hamilton Beach toaster oven](https://www.walmart.com/ip/Hamilton-Beach-Toaster-Oven-Model-31148/54056103) from Walmart which I bought for about $21 at the time.

[[https://github.com/botletics/Reflowdiuno/blob/master/Media/Toaster%20Oven%20Box%20Front.jpg]]
[[https://github.com/botletics/Reflowdiuno/blob/master/Media/Toaster%20Oven%20Box%20Back.jpg]]

#### Oven Insulation
Depending on how well your toaster oven performs you may want to consider retrofitting your oven with some thermal insulation like fiberglass blankets placed around the oven cage when you take the oven apart, or some aluminum foil on the door (with a slot to peer through). This will allow your toaster oven to heat up better and cool down more slowly, thus saving some energy. However, if your toaster oven works just fine without the insulation, I’d say just leave it!

#### Reflow Theory
In order to properly reflow your PCB, the temperature must follow a certain profile which depends on if you are using leaded or lead-free solder paste. The profile will also depend on the exact composition of your solder paste, so please refer to the manufacturer's spec sheet to determine the thermal profile set points yourself. Typically there are a few categories of solder paste:

- **Leaded vs lead-free** - Lead-free is becoming very popular with RoHS certification and this is what I use personally, and I'll be focusing on it in this tutorial
- **No clean vs water wash** - Please see [this article](http://www.indium.com/blog/water-soluble-water-washable-water-cleanable-solder-paste-part-3-compared-to-no-clean-solder-paste.php) for more info about the differences
- **Normal vs low temperature** - Low temperature solder pastes typically have a melting point of 138°C or lower and are advantageous if there are thermally-sensitive components on the PCB

Normally you should always store your solder paste in refrigerator unless you buy "no fridge" solder paste. This extends the lifetime of the paste and also allows the components to "stick" to the PCB better when you place the components.

In the Reflowduino Demo code there is a set of temperatures for generic lead-free solder paste and another set of values for low-temperature lead-free solder which has a much lower melting point. Since this is becoming the norm nowadays with all the red tape and RoHS, I’ll be using lead-free solder and it has worked great from my experience.

Generic lead-free solder paste reflow curve (provided by Chip Quik®):

[[https://github.com/botletics/Reflowdiuno/blob/master/Media/Lead%20Free%20No%20Clean%20Reflow%20Curve.JPG]]

Low temperature lead-free solder paste reflow curve:

[[https://github.com/botletics/Reflowdiuno/blob/master/Media/Lead%20Free%20Low%20Temp%20No%20Clean%20Reflow%20Curve.JPG]]

The reflow process is typically summarized into four phases:
- **Preheat** (from room temperature to a soaking point)
- **Soak** ("soaking" at the preheat temperature but increasing slowly to the reflow temperature)
- **Reflow** (a short period in which the temperature reaches the reflow temperature and the magic happens!)
- **Cooldown** (the period after reflow where it cools back down to a comfortable temperature)

If you want to take a look at different types of solder paste, [Chip Quik®](http://www.chipquik.com/store/index.php?cPath=500) has a variety of solder pastes with datasheets for each one, including reflow curves for each type.

The Reflowduino controls the temperature (measured by the thermocouple) to match the thermal profile by switching the toaster oven on or off with varying duration calculated by a PID algorithm. The temperature is controlled such that it reaches the set point temperature values by increasing or decreasing at the predefined rates of increase/decrease in temperature for the phases of the reflow process.