# Overview
All Elements of a Balloon share the same Oscillator, so the move and spin together. When a new balloon is created, a new Oscillator is needed. Then HeliumBalloon sends this Event to find a suitable Oscillator. 

# Functions
### getHint
    public String getHint()
Returns the value of the Rule-Parameter _oscillatorHint_. You can use the hint to determine if the user is requesting an Oscillator of your type. You should consider that the user wants the DefaultOscillator if he let the String empty.

public ConfigRule getConfigRule() {
All Elements of a Balloon share the same rule. This is mandantory. So regardless which Element of the Balloon is created first, the rule is always the same. You can take the oscillator-specific pareters from here (or all others you want):

* oscillatorPeriod
* oscillatorAmplitude
* rotatorPeriod

### setOscillator
    public void setOscillator(Oscillator oscillator)
Set the new oscillator. The Default Oscillator is set with Event-Priority LOW, so you should use NORMAL or better.

# 



