# Longitudinal Forces
`VFLong = VFTraction + VFDrag + VFRollingResistance`

# Torque

```
torque = torqueCurve.evaluate(RPM)

maxEngineTorque = torqueCurve.evaluate(currentRPM)
engineTorque = maxEngineTorque * Mathf.ABS(throttle)
```