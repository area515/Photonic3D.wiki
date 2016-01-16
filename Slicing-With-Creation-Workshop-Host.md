Creation Workshop Host can take STL files and print them directly, without needing to process them in advance with Creation Workshop or some other slicing tool.

To do so requires some setup, and this page describes that process.

# Setting Up The Printer

In a generalized sense, resin printing involves a chain of alternating exposure and lift upwards and upwards until the part is completed. So when you print, you need CWH to expose a layer, then do the lifting necessary for the printer, expose the next layer, lift, etc... until the part is done.

CWH knows how to slice and display individual slices to the projector, but it doesn't know how your printer wants to perform lifting. Most printers in the sub-$5000 range are controlled over a USB serial connection using [G-code](http://reprap.org/wiki/G-code). However, different printers need different G-code commands to complete the lifting necessary. For instance, the Muve3D (and many other tilt tray based printers) has a lift sequence involving the tray tilting mechanism to release the part of the vat and a slight lift in the Z axis to bring the part into position for the next layer. This tilt sequence is controlled by the `M650` (to configure the parameters) and `M651` (to execute the tilt) commands. The orchestration of the motors to tilt and untilt is handled internal to the firmware.

Some printers have other types of lift and separation mechanisms, for example they may utilize passive peeling or be top-down. They may only use the standard `G1` commands and have the software explicitly control the different motors on the printer, perhaps executing a `G1 X10 Z0.1` to slide a tray and lift the build plate, followed by `G1 X-10` or `G1 X0` to bring the build plate back to printing position, depending on whether the firmware is set in relative (`G91`) or absolute (`G90`) mode. 

If you have an M650/M651 controlled printer, then the default CWH Machine Template is already configured and you can skip ahead to the Slicing Calculators section.

If you have a printer with a custom G-code lift sequence, you will need to figure out the commands for your printer.


In this example, I'll be setting up a G-code template for a Kudo3D Titan 1, which has a lift sequence that looks like:

![image](https://cloud.githubusercontent.com/assets/2078819/12345542/10bbb7c6-baff-11e5-9568-9485c979590f.gif)

This sequence will need to perform:
* Lift the amount necessary to passively peel the part off the vat, and do so slowly
* Lower back into position for the next layer, and do so quickly
* Delay a few seconds to allow the resin to settle

Let's take a look at what the templates give us and see what we'll need to change.

## Non-CWS GCode Templates

The Non-CWS GCode Templates are freemarker templates that specify what G-code will be output at various points of the print, with macros that will be filled in with values during the actual print sequence. Thus, what you put into these fields will mostly be output as-is, but sections inside of `${...}` will be substituted with a named variable or computation as we'll see in the examples.

The G-code templates are:
* **Header** - G-code execute once at the beginning of the print
* **Pre-slice** - <TBD>
* **Z Lift Sequence** - G-code executed to perform lifting after exposure
* **Footer** - G-code executed once at the end of the print
* **Shutter** - Optional G-code to operate a shutter to block light when not exposing
* **Set Z Lift Speed** - G-code executed before lifting to set the lift speed
* **Set Z Lift Distance** - G-code executed before lifting to set the lift distance

Within each of the templates, there are a number of macros and variables you can use:
* `${ZLiftDist}` - The amount you need to lift for this layer, based on the output of the **Z Lift Distance** function in Slicing Calculators. This is typically in millimeters.
* `${ZLiftRate}` - The speed to perform the lift at, based on the output of the **Lift Speed** function in Slicing Calculators. You should be careful of the units that the function outputs. The `M650 S###` command interprets the S (speed) value as speed in mm/second. The `G1 F###` commands interprets the F (feedrate) value as speed in mm/**minute**. Being off by a factor of 60 will alternatively make your prints take a lifetime to complete or tear them apart. Make sure that the **Lift Speed** function's output range is correct when fed to the G-code command you are using.
* `${ZLayerThickness}` - The **Slice Height** specified under **Ink Configuration**
* `${ZDir}` - 1/-1 for up/down
* `${(ZLayerThickness * ZDir)}` - A mathematical computation done between two or more variables. You can use more parenthesis and common math operators like +-/* to perform the computation you need.

The **Test** button next to each field will try to evaluate the template and display you an example of the output where all of variables are zero.

Based on this, what do we need for the example lift sequence for our printer? Let's break down each template step by step.

### Header
The default header is the following:
```
G21 ;Set units to be mm
G91 ;Relative Positioning
G28 ; Home Printer
M650 D${ZLiftDist} S${ZLiftRate} P0; CWH Template Preferences
M17 ;Enable motors
```

You'll want to look at those commands line by line and see if they are appropriate for your printer.

My example Titan 1 machine has no endstops and thus can't be homed with `G28`, so we'll need to take that out. Instead, users need to use the G92 command to set software zero, and alternate G92 and G1 to nudge the printer down to the point where the build plate is flush against the vat. So we'll either want to put in a `G90` to switch to absolute mode followed by `G1 Z0 F300` to quickly move down to Z=0, or put in nothing and expect the user to go to the right level before printing.

M650 is the macro for integrated peeling. The Titan 1 doesn't have this macro, so we'll need to take it out.

Since I feel somewhat uncomfortable with non-user-initiated moves, I'll settle on the following G-code:

```
G21 ;Set units to be mm
G91 ;Relative Positioning
M17 ;Enable motors
```

### Z Lift Sequence

The default Z lift sequence template is:
```
M651; Do CWH Template Peel Move
G1 Z${((LayerThickness) * ZDir)}
```

For the Titan 1, we're going to need to make some significant changes since we need to make a couple of different moves at different speeds. I need to think carefully here, because if I am printing with a 0.1mm layer height and start at Z=0 with a 10mm lift, I need to end up at Z=0.1, which is higher than where I started by the amount of the layer height.

I'll start conservative and take the layer height lift first and then do a slow lift and fast drop of the full lift distance:
```
G1 Z${LayerThickness} F${ZLiftRate} ; lift by layer height
G1 Z${ZLiftDist} F${ZLiftRate)} ; lift sequence distance and height
G1 Z-${ZLiftDist} F180 ; lower at fixed 180mm/m speed
G4 S2 ; Dwell to make CWH wait until sequence is done until proceeding, plus 2 seconds for settling 
```

Then, using the math expressions that I'm allowed to use inside the macros, I can optimize this to the following:
```
G1 Z${ZLiftDist} F${ZLiftRate} ; lift sequence distance and height
G1 Z-${(ZLiftDist - LayerThickness)} F180 ; lower, minus layer thickness, at fixed 180mm/m speed
G4 S2 ; Dwell to make CWH wait until sequence is done until proceeding, plus 2 seconds for settling 
```

Make particular note of the `G4 S2` - this is very important. By default movement commands like G0 and G1 are buffered, meaning the firmware will acknowledge the processing of the command before the movement actually occurs. That means that CWH will keep on going and expose the next layer while the motors may still be in the middle of a lift sequence! The `G4` command is blocking, and will not acknowledge the command until all buffered moves are processed, plus the delay specified by the `P` or `S` parameters. This ensures that CWH waits until all of the lift moves are done before proceeding to the next layer.

### Footer
The default footer template is:
```
M18 ;Disable Motors
```

There's no reason to change this, no special end-of-print activity is necessary for most printers.

### Shutter

This is blank by default. If you printer has a shutter, then you'll need to add the commands to control the shutter. In some cases this might be an `M280` command if the shutter is servo based, or your shutter may be connected to one of the axis stepper controls.

### Set Z Lift Speed

The default Set Z Lift Speed template is:

```
M650 D${ZLiftDist} S${ZLiftRate}
```

Which sets both the lift speed and distance prior to a lift for M650/651 based printers. It is possible to set speed separate from movement in a `G1` based lift sequence by doing a `G1 F${ZLiftRate}` here and then omitting the F parameter in the lift sequence.

However in the case of my Titan 1 example, I use different speeds and distances for lift and lower, so I use the F parameter inline. Thus, for my case, I will make this section blank.

### Set Z Lift Distance

The default Set Z Lift Distance template is:

```
M650 D${ZLiftDist} S${ZLiftRate}
```

which is the same as the Set Z Lift Speed template. For the same reason as above, I will also make this blank for my example.

## Slicing Calculators

Now comes the math. If we had build plates with extremely powerful adhesion, vats with zero adhesion, and resin that cured totally hard with just a little light exposure yet no light bleed or overcure, we could use easy static values for all of these. Unfortunately, we live in a physically and chemically imperfect world and need a variety of variable factors relating to layer thickeness, layer height, and slice surface area in order to get a decent print out. A discussion of all of these factors is beyond the scope of this document, so as I proceed through each calculator, I will simply state the features that my example printer needs (which you will need to figure out on your own for your printer) and then describe the process of creating a function that has the necessary numerical properties.

First and foremost, how do these functions work? In math class, you might recall that a function takes some parameters as input and then returns a value as an output. Yet in these calculator functions, there are no clear inputs or outputs, just a bunch of JavaScript code. Basically, the input parameters to our functions are all implicit variables, and then the value of the last line of the function is the output value.

The implicit variables that we can use are:

* `$CURSLICE` - layer number of the current slice
* `$buildAreaMM` - surface area of the current slice
* `$NumFirstLayers` - value set for **Number Of First Layers** under **Ink Configuration**
* `$FirstLayerTime` - value set for **Exposure Time For First Layers** under **Ink Configuration**
* `$LayerTime` - value set for **Exposure Time** under **Ink Configuration**

## Ink Configuration

# Prepare the STL

CWH can slice and print, but does not allow you to otherwise manipulate the STL file. That means that you need to add supports and properly orient your part in another tool, like MeshMixer or Tinkercad.

# Print

This is the easy part. Now that everything is set up, go to the _Printables_ tab and click _Print_.

![image](https://cloud.githubusercontent.com/assets/2078819/12345532/d7ac3a5a-bafe-11e5-8744-51b64b6831fc.png)