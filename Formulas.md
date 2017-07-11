# Longitudinal Forces

`VFLong = VFTraction + VFDrag + VFRollingResistance`

# Torque

`torque = torqueCurve.evaluate(RPM)`

## Engine Torque

Ensure that the currentRPM is in the torqueCurve before evaluating.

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

## Brake Torque

maximumBrakeTorque should be something near 1000 newton meters.

brakeSeverityFactor should be from 0% to 100% (0.0 to 1.0).

```
brakingTorque = -maximumBrakeTorque * brakeSeverityFactor
```

## Engine Braking Torque

coefficientOfEngineBraking varies from one engine to the next. This can be tricky to find, but for F1 race cars it's around 0.74 (use a value from 0.5 to 0.8).

```
engineBrakingTorque = coefficientOfEngineBraking * (engineRPM / 60)
```

## Final Braking Torque

```
finalBrakingTorque = brakingTorque + engineBrakingTorque
```

# Drive Force

```
driveForceVector = -unitVector * (motorTorque / wheelRadiusInMeters)
```

# Current RPM of Drive Wheel

```
driveWheelRPM = (angularVelocity * 60) / (2 * pi)
```

# Current RPM of Engine

```
engineRPM = driveWheelRPM * currentGearRatio * differentialRatio
```