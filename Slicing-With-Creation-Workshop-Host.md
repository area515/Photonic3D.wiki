Creation Workshop Host can take STL files and print them directly, without needing to process them in advance with Creation Workshop or some other slicing tool.

To do so requires some setup, and this page describes that process.

# Setting Up The Printer

In a generalized sense, resin printing involves a chain of alternating exposure and lift upwards and upwards until the part is completed. So when you print, you need CWH to expose a layer, then do the lifting necessary for the printer, expose the next layer, lift, etc... until the part is done.

CWH knows how to slice and display individual slices to the projector, but it doesn't know how your printer wants to perform lifting. Most printers in the sub-$5000 range are controlled over a USB serial connection using [G-code](http://reprap.org/wiki/G-code). However, different printers need different G-code commands to complete the lifting necessary. For instance, the Muve3D (and many other tilt tray based printers) has a lift sequence involving the tray tilting mechanism to release the part of the vat and a slight lift in the Z axis to bring the part into position for the next layer. This entire sequence is controlled by the `M650` (to configure the parameters) and `M651` (to execute the lift) commands. The orchestration of the motors to tilt, untilt, and lift is handled internal to the firmware.

Some printers have other types of lift and separation mechanisms, for example they may utilize passive peeling or be top-down. They may also use the standard `G1` commands and have the software explicitly control the different motors on the printer, perhaps executing a `G1 X10 Z0.1` to slide a tray and lift the build plate, followed by `G1 X-10` or `G1 X0` to bring the build plate back to printing position, depending on whether the firmware is set in relative (`G91`) or absolute (`G90`) mode. 

![image](https://cloud.githubusercontent.com/assets/2078819/12345542/10bbb7c6-baff-11e5-9568-9485c979590f.gif)


## Non-CWS GCode Templates

## Slicing Calculators

## Ink Configuration

# Prepare the STL

CWH can slice and print, but does not allow you to otherwise manipulate the STL file. That means that you need to add supports and properly orient your part in another tool, like MeshMixer or Tinkercad.

# Print

This is the easy part. Now that everything is set up, go to the _Printables_ tab and click _Print_.

![image](https://cloud.githubusercontent.com/assets/2078819/12345532/d7ac3a5a-bafe-11e5-8744-51b64b6831fc.png)
