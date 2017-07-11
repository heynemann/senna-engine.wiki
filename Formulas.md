# Longitudinal Forces
`VFLong = VFTraction + VFDrag + VFRollingResistance`

# Torque
`torque = torqueCurve.evaluate(RPM)`

## Engine Torque
```
maxEngineTorque = torqueCurve.evaluate(currentRPM)
engineTorque = maxEngineTorque * Mathf.ABS(throttle)
```