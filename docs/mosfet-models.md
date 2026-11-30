# MOSFET Models

## Standalone D1–D4 circuits

```spice
.MODEL NMOS NMOS (LEVEL=1 VTO=0.7 KP=120u LAMBDA=0.02)
.MODEL PMOS PMOS (LEVEL=1 VTO=-0.7 KP=60u LAMBDA=0.02)
```

## Integrated counter transient simulation

```spice
.MODEL NMOS NMOS (LEVEL=1 VTO=0.7 KP=120u LAMBDA=0.02 CBD=50f CBS=50f CGSO=10f CGDO=10f)
.MODEL PMOS PMOS (LEVEL=1 VTO=-0.7 KP=60u LAMBDA=0.02 CBD=50f CBS=50f CGSO=10f CGDO=10f)
```

These are generic Level 1 models used for simulation, not models
calibrated to a specific fabrication process.