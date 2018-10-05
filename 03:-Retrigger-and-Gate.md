# How to Sequence the Gate out.

The gate output is controlled by the two squares on the far right of the Tracker. The left square will always output a short trigger, and the right square will put out a longer gate. If two gates are active in a row, the notes will be tied together, and the gate will be held from one step to the next. **If both retrigger and gate are active on the NEXT step on the Global Voltage Tracker, the pattern will reset.** This lets you build patterns of arbitrary length for building time signatures other than 4/4. if both are active on a following Tracker, the gate out will output a short trigger as the retrigger command overrides the gate command.

# The Specifics

A retrigger will last for 10% of the note length. A gate followed by a retrigger or empty square will last 50% of the note length. A gate followed by a gate will last 100% of the note length. This effectively gives you three gate lengths to choose from per step. There really isn't too much to using these as long as you remember how to end the pattern early on the Global Tracker by using both gate options at the same time.