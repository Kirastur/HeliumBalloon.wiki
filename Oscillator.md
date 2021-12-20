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
    public void setSpinState(boolean newSpinState)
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
    public EulerAngle getCurrentSpin(Element element)
The same like getCurrentDeflection, but for the spin.

# SimpleOscillator
This is an abstract implementation of the Oscillator Interface to help you developing you own oscillator. The idea is to precalculate all positions and direction. The SimpleOscillator then handles the _incrementCounters_ and deliver each step the next entry from this precalculated list. For this, the SimpleOscillator manage three indepenend lists (Deflection, Rotation for Minecart-Style Elements, Rotation for ArmorStand-like Elements)

### _abstract_ prepare()
    protected abstract void prepare()
Override this function in you implementation to fill the precalculated the movement and spin lists. HeliumBalloon calls this function only once (except a missing _setPrepared_, see below). See the _PendulumOscillatorForHeliumBalloon_ Demo.

### addDeflection
    protected void addDeflection(Vector newDeflection)
Use this function to add a precalculated movement step. 

### addMinecartSpin
    protected void addMinecartSpin(EulerAngle newMinecartSpin)
Use this function to add a precalculated spin step for Minecart-like Elements. Minecart use _Yaw_ and _Pich_ instead of an EulerAngle. The conversion is as follows:
* X: Not used
* Y: Yaw (You must set the angle in Rad, not in Degree)
* Z: Pitch (You must set the angle in Rad, not in Degree)

### addArmorStandSpin
    protected void addArmorStandSpin(EulerAngle newArmorStandSpin)
Use this function to add a precalculated spin step for ArmorStand-like Elements. ArmorStands use native EulerAngles, so no conversion is needed. Remember to give the angle in Rad.

### setPrepared
    protected void setPrepared()
You MUST call this functon when all precalcluated fields are filled, e.g. as last step in your _prepare_ function. This should help you to make asynchronous preparations.

# Link the Oscillator to a Balloon
If a new Osciallator is needed, HeliumBalloon sends a [[BalloonOscillatorCreateEvent]]. The assignment is done there.

# Example
The following implements a linear Y-Move as an oscillator:

    public class DemoOscillator extends SimpleOscillator {
        @Override
        protected void prepare() {
            for (int i = 0; i < 20; i++) {
                addDeflection(new Vector (0, i/10.0, 0);
            }
            for (int i = 20; i > 0; i--) {
                addDeflection(new Vector (0, i/10.0, 0);
            }
            setPrepared();
      }
    }

You can find a more detailed example in the _PendulumOscillatorForHeliumBalloon_ Demo.
