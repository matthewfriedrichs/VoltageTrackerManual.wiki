# Voltage Tracker Quick Start!

![alt text](https://github.com/matthewfriedrichs/VoltageTrackerManual/blob/master/Pictures/QuickStartPicture.png "Quick Start Patch")

Hello and welcome to this quick start tutorial made for Voltage Tracker. [Be sure to download the example patchs by clicking this link as it has preset sequencer data that we will be exploring.](https://github.com/matthewfriedrichs/VoltageTrackerManual/blob/master/Example%20Patches/VoltageTrackerExamplePatches.zip?raw=true) Once you have that file, please open VoltageTrackerQuickStart.vcv to get started.

## How is the patch set up?
As you can see, there are two Voltage Trackers in the patch. The one on the left is the global Voltage Tracker that acts as the master clock. The voltage Tracker on the right has its voltage inputs being fed by a Scale Palette module to generate a C Major scale. The Gate and CV outs of the right Voltage Tracker are controlling the Macro Osc 2 module that will generate out audible output.

**The Most Important Connection In The Patch!**
The Step out of the global Voltage Tracker must be run to the Ext. Step input of all Voltage Trackers in the patch to keep them all in perfect sync! This handy connection carries a lot of useful control data including the current position of tracker in the song, the running state, and the copy and paste commands for quick pattern cloning with any number of down stream Voltage Trackers. More on that later.

## Where is the play/stop button?
The play/stop button is tucked right in under the text that reads "PLAY/MODE" and is above another semi hidden button that currently reads "PATRN". Press the play button to start the tracker playing in pattern mode! You should hear a C major scale play in a loop. Press the play button again to stop the tracker. You can also hook up an external CV to the input to the right of the button if you would like to remotely run the tracker.

Before we move on with the rest of the tutorial, I would recommend pressing the button that reads "PATRN" below the play button. The tracker will now be in song mode! Press the play button, and the tracker will play through the patterns in order. Why not take a quick listen to the 6 patterns we will be exploring to get a sneak peek of what we will be discussing. You may even be able to guess at what the columns of squares do before I even explain how they work! Once you pass pattern 6, please stop the tracker and put it back into pattern mode by clicking the button that reads "SONG".

## OK, what do those squares do?
First we will talk about the global Voltage Tracker on the left that is acting as our master timing source. The four squares on the left allow you to select what BPM is currently being used to step the sequencer forward. The left square is the base BPM that has a range of 10 to 240 BPM. The three to the right of it are either multiplications or divisions of the base BPM. These multipliers are set by the three knobs under note lengths. The text at the top of the module will read out the BPM as you adjust the knobs. I have left the knob on the far right unused in any of the preset pattern data. Why not adjust this knob and see how the read out works?

Obviously, reading numbers is kind of dull. It's great to confirm the numbers, but why don't we hear the changes? Click and drag down the fourth square in the left most column until you reach the halfway point of the pattern. Don't worry if you drag too far, you can always undo the change by pressing the undo button. When you have that done, play the pattern and move the far right BPM / Note Length knob again. When you are done with experimenting, you can click undo to set the pattern back to the way it started before moving on.

While we are talking about BPM, I feel it is important to mention that you have 8 steps per quarter note! The highlighted lines on Voltage Tracker mark the beginning of each quarter note. The lines that are a bit brighter than the other marks the down beats in a standard 4/4 pattern. The 64 steps essentially give you two bars to work with, but that can be changed how ever you wish.

Now to talk about the two squares all the way on the right. As I am sure you have already figured out, when both columns are active the pattern ends early. Go ahead and turn off one or both by clicking on them to let the full 64 step pattern play out. These two squares control the gate out of Voltage Tracker. The left square acts as a trigger source, and the right square acts as a held gate when many adjacent squares are highlighted.

**Advanced Global Timing Tracker Topic**
You may think that you are limited to just 4 BPM options per step, but that is completely false if you use the power of feedback patching! We are leaving lock step western territory and entering the weird world of modular sequencing here, so be advised! Turn the BPM knob all the way down, then run the CV out of the global Voltage Tracker to the BPM CV input. Use the 8 Voltage attenuverter knobs to set 8 BPMs to select from. You can still multiply or divide these BPM signals, so you now have 32 total BPMs or note lengths to choose from! If you want to try this technique out a bit, save a new version of this patch, and then come back to the original quick start patch when you want to finish the rest of the tutorial.

## How does the Voltage Tracker on the right work?
This Voltage Tracker is what many people would consider the actual sequencer as it generates the gate and CV that is running Macro Osc 2. The middle 8 squares select one of the 8 voltage inputs to output on the CV out. The CV inputs can be any source, but in this case the inputs are just static voltages that make up a C Major scale with the help of the Scale Palette module. You can even move the knob on the bottom of Scale Palette to change the base octaves of the sequence.

The lone square to the right of the 8 in the middle is the slide parameter. When this square is active, the voltages will smoothly blend between each other. You can slide between notes or even quickly fade into and out of an LFO for some unique types of vibrato. Why not try adding some slide to the default pattern that I have made for you?

As previously mentioned, the two squares to the right act as a trigger and held gate source that will be output from the gate out. The major difference here is that when both are active, the pattern will still continue, and a trigger will be output overriding any held gate signal.

Finally, this brings us back to the four squares on the left. This time they offset the voltage by a fixed amount via addition instead of multiplying the BPM. In short, this will let us transpose octaves easily, and the default knob positions on Voltage Tracker give us an offset of +1, +2, and +3 Volts. This gives us a nice four octave range to write music in! The base BPM knob will do nothing on this tracker. **When an External Step is used, the BPM multipliers become voltage offsets for octave switching!**

_You are not stuck with using fixed octave spacing. If you use the non integer voltages, you can also generate ranges of micro tones._
