# Overview
An oscillator is a periodical change in position and direction. For example to make a flying lantern to swing up and down. Or to place a Block which is rotating around its own axis. In technical terms the **deflection** is the movement away from the normal position (this a _Vector_), and the **spin** is the direction the block is facing to (an _EulerAngle_).

# Interface Oscillator
The oscillator is a generic interface. You can implement your own oscillator by implementing this interface, or you can use the default Oscillator integrated in the HeliumBalloon Plugin.

### setDeflectionState
    public void setDeflectionState(boolean newDeflectionState);
Enable or disable the deflection-component of the oscillator. This is normally set by the template _oscillating_ parameter. Not all Elements are movable (e.g. not an ArmorStand). If you use a default Balloon purpose (Pet, Wall, Rotator), the system check this automatically. So the oscillator can rely on this.

### hasDeflection
    public boolean hasDeflection()
Returns if the oscillator has currently deflection enabled. If not, the oscillator will now calculate a movement.

### setSpinState
    public void setSpinState(boolean newSpinState);
Enable or disable the spin (rotating) component of the oscillator. This is normally set by the Balloon Purpose (e.g. Pets and Walls cannot spin because Falling Blocks are not able to do this). So the oscillator can rely on this.

### hasSpin
    public boolean hasSpin()
Returns if the oscillator has currently spin enabled. If not, the oscillator wil not calculate a spin.

### incrementCounters()
    public void incrementCounters()
This function is called by HeliumBalloon on every Minecraft tick. The oscillator must now calculate the next movement step and spin step.

### getCurrentDeflection
    public Vector getCurrentDeflection(Element element)
After HeliumBalloon has called incrementCounters to let the oscillator calculate the new deflection and spin, he cycles through all Elements using this oscillator to get the new deflection for each element. (You must deliver the absolute deflection here, not the difference to the last tick). If all Elements should move synchronously, you shoud return the same values for all Elements.

### getCurrentSpin
    public EulerAngle getCurrentSpin(Element element);
The same like getCurrentDeflection, but for the spin.

