# Longitudinal Forces

`VFLong = VFTraction + VFDrag + VFRollingResistance`

# Torque

`torque = torqueCurve.evaluate(RPM)`

## Engine Torque

```
maxEngineTorque = torqueCurve.evaluate(currentRPM)
engineTorque = maxEngineTorque * Mathf.ABS(throttle)
```

## Transmission

Find gear ratio and differential ratio for each car in manufacturer's website.

## Motor Torque

Default sane transmission efficiency is 70% (0.7).

```
motorTorque = engineTorque * currentGearRatio * 
                     differentialRatio * transmissionEfficiency
```

# Drive Force

```
driveForceVector = -unitVector * (motorTorque / wheelRadiusInMeters)
```

# Traction Force

## Current RPM of Wheel

```
wheelRPM = (angularVelocity * 60) / (2 * pi)
```

## Current RPM of Engine

```

```