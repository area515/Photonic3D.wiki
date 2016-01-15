Creation Workshop Host can take STL files and print them directly, without needing to process them in advance with Creation Workshop or some other slicing tool.

To do so requires some setup, and this page describes that process.

# Setting Up The Printer

In a generalized sense, resin printing involves a chain of alternating exposure and lift upwards and upwards until the part is completed. So when you print, you need CWH to expose a layer, then do the lifting necessary for the printer, expose the next layer, lift, etc... until the part is done.

CWH knows how to slice and display individual slices to the projector, but it doesn't know how your printer wants to perform lifting. Most printers in the sub-$5000 range are controlled over a USB serial connection using [G-code](http://reprap.org/wiki/G-code). However, different printers need different G-code commands to complete the lifting necessary. For instance, the Muve3D (and many other tilt tray based printers) has a lift sequence involving the tray tilting mechanism to release the part of the vat and a slight lift in the Z axis to bring the part into position for the next layer. This entire sequence is controlled by the `M650` (to configure the parameters) and `M651` (to execute the lift) commands. The orchestration of the motors to tilt, untilt, and lift is handled internal to the firmware.

Some printers have other types of lift and separation mechanisms, for example they may utilize passive peeling or be top-down. They may also use the standard `G1` commands and have the software explicitly control the different motors on the printer, perhaps executing a `G1 X10 Z0.1` to slide a tray and lift the build plate, followed by `G1 X-10` or `G1 X0` to bring the build plate back to printing position, depending on whether the firmware is set in relative (`G91`) or absolute (`G90`) mode. 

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

The Non-CWS GCode Templates are freemarker templates that specify what G-code will be output at various points of the print, with parameters that will be filled in with values during the actual print sequence. Thus, what you put into these fields will mostly be output as-is, but sections inside of `${...}` will be substituted with a named parameter or computation as we'll see in the examples.

The G-code templates are:
* **Header** - G-code execute once at the beginning of the print
* **Pre-slice** - <TBD>
* **Z Lift Sequence** - G-code executed to perform lifting after exposure
* **Footer** - G-code executed once at the end of the print
* **Shutter** - Optional G-code to operate a shutter to block light when not exposing
* **Set Z Lift Speed** - G-code executed before lifting to set the lift speed
* **Set Z Lift Distance** - G-code executed before lifting to set the lift distance

Within each of the templates, there are a number of parameters you can use:
* `${ZLiftDist}` - The amount you need to lift for this layer, based on the output of the **Z Lift Distance** function in Slicing Calculators. This is typically in millimeters.
* `${ZLiftRate}` - The speed to perform the lift at, based on the output of the **Lift Speed** function in Slicing Calculators. You should be careful of the units that the function outputs. The `M650 S###` command interprets the S (speed) value as speed in mm/second. The `G1 F###` commands interprets the F (feedrate) value as speed in mm/**minute**. Being off by a factor of 60 will alternatively make your prints take a lifetime to complete or tear them apart. Make sure that the **Life Speed* function's output range is correct when fed to the G-code command you are using.
* `${ZLayerThickness}` - The **Slice Height** specified under **Ink Configuration**
* `${ZDir}` - 1/-1 for up/down
* `${(ZLayerThickness * ZDir)}` - A mathematical computation done between two or more variables. You can use more parenthesis and common math operators like +-/* to perform the computation you need.



## Slicing Calculators

## Ink Configuration

# Prepare the STL

CWH can slice and print, but does not allow you to otherwise manipulate the STL file. That means that you need to add supports and properly orient your part in another tool, like MeshMixer or Tinkercad.

# Print

This is the easy part. Now that everything is set up, go to the _Printables_ tab and click _Print_.

![image](https://cloud.githubusercontent.com/assets/2078819/12345532/d7ac3a5a-bafe-11e5-8744-51b64b6831fc.png)