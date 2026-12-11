# Touring Bike Frame: Structural Design and Stress Analysis

Design of an eco-friendly **touring bicycle frame**, from sketch and geometry to a parametric 3D model and finite-element stress analysis under rider loads.

Team project ("Chill Team C") for the **Micromobility Structure Design** class at **Inha University**. Final presentation: 4 December 2024.

**My role:** team member (Mukhammed Yusupov).

![3D model](images/3d_model.jpg)

## Goal

A durable, comfortable touring bike for long-distance riders, daily commuters and eco-conscious buyers, designed to carry a rider of up to **120 kg**, using recyclable materials (recycled aluminium frame, recycled leather seat, recycled rubber tyres).

## Frame geometry

| Parameter | Value |
|---|---|
| Horizontal top tube | 385 mm |
| Seat tube (center to top) | 712 mm |
| Chainstay | 470 mm |
| Wheelbase | 987 mm |
| Fork length | 557 mm |
| Head tube | 87 mm |
| Head tube angle / seat tube angle | 72 deg / 74 deg |
| Bottom bracket drop | 64 mm |
| Front center / trail | 593 mm / 334 mm |
| Tube wall thickness | 1 - 1.2 mm |

![Frame dimensions](images/frame_dimensions.jpg)

## Structural analysis (3 design iterations)

| Case | Change | Result |
|---|---|---|
| 1 | First design, 1000 N on the seat tube | Safety factor very low at the seat tube; it deforms. Fix: thicker seat tube, adjusted top tube |
| 2 | New tube diameters, titanium as a test material | Seat tube still distorts under 700 N (seat) + 100 N (head tube) |
| 3 | Same geometry, **mixed materials**: steel for the weaker tubes (seat tube, seat stays, chainstays), aluminium 6061 for top and head tubes | Min safety factor **5.67** at 300 N (top tube) + 1000 N (seat tube); **4.54** at 1250 N (about 125 kg rider); still about **5.67** at 1700 N (over 200 kg total, about 175 kg on the seat) |

![Stress analysis](images/stress_analysis_1.jpg)
![Stress analysis, higher load](images/stress_analysis_2.jpg)

## 3D model

Parametric model (all tube lengths, angles and diameters are user parameters, so the frame can be resized easily).

![Model features](images/3d_model_features.jpg)
![Model parameters](images/model_parameters.jpg)

## Design features

- Triangular frame geometry spreads the rider's weight evenly.
- Low center of gravity, anti-slip tyres and a sturdy frame for stability.
- Adjustable handlebars and seat for riders of different heights.
- Gear mounting points for panniers.

## Future improvements

GPS tracking and ride monitoring, suspension for rough roads, and a modular design for swapping parts.

## Files

- `docs/Bike_frame_presentation.pdf` - full final presentation
- `images/` - key slides (geometry, analysis, 3D model)
