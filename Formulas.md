# Longitudinal Forces
VFLong = VFTraction + VFDrag + VFRollingResistance

# Torque

Torque = TorqueCurve.evaluate(RPM)

MaxEngineTorque = TorqueCurve.Evaluate(CurrentRPM)
EngineTorque = MaxEngineTorque * Mathf.ABS(Throttle)

