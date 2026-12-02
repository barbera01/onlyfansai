<p align="center">
  <img src="logo.png" alt="OnlyFans AI — Hot models. Cool hardware." width="850">
</p>

# OnlyFans AI

**Hot models. Cool hardware.**

*Triple-GPU cooling. Maximum airflow. No subscription required.*

OnlyFans AI is a DIY, reversible cooling modification for the Lenovo ThinkStation P920, designed for sustained local AI inference using multiple GPUs. It reuses the original steel side panel, angles it outwards at the front and uses a bank of low-speed 140 mm fans to supply fresh air directly to the workstation interior.

> **Project status:** Hardware design and prototyping. Dimensions, mounting geometry, airflow and thermal improvements are not yet validated.

## Why?

The P920 is currently equipped with two ASUS Dual RTX 3060 12GB GPUs, with a third RTX 3060 planned for the lower PCIe compartment. This would provide 36GB of aggregate VRAM for compatible multi-GPU inference engines (not a single contiguous memory pool).

During sustained inference, the existing GPUs have previously reached approximately 76–79°C, with onboard fans approaching 90–95%. A third open-air GPU could increase heat recirculation and reduce the space available for cooling.

The aim is **low and slow**: a large volume of fresh air delivered continuously at modest fan speeds, rather than relying on small GPU fans running at high RPM.

## Design concept

The original side panel remains attached at the rear, using an adapted mechanical fixing if necessary. At the front, it is spaced away from the chassis to accommodate a vertical array of three 140 mm fans. Printed triangular top and bottom sections close the resulting wedge-shaped chamber.

```text
TOP VIEW — not to scale

 REAR                                      FRONT
 ┌─────────────────────────────────────────────┐
 │                                             │
 │           Lenovo ThinkStation P920          │
 │              CPU / GPU compartment          │
 └─────────────────────────────────────────────┤
  ●  ↗            ↑             ↑              │ ← Fresh air
    ╲                                         │ ← 140 mm fans
      ╲                                       │ ← Fresh air
        ╲_____________________________________│
          Original side panel, angled outward

 ● Rear fixing      Wedge opening: ~150–160 mm (target)
```

The fans blow from the front towards the rear through the wedge, supplying air along the exposed side of the motherboard and GPUs. The existing Lenovo fans, baffles and exhaust paths remain in place. The wedge is intended to distribute air, not form an airtight enclosure.

### Original workstation

<p align="center"><img src="assets/p920-original.jpeg" alt="Original P920 interior with two RTX 3060 GPUs" width="750"></p>

The third GPU is planned for the lower compartment, subject to slot spacing, cooler clearance and available PSU connectors.

## Hardware

| Component | Specification | Status |
|---|---|---|
| Workstation | Lenovo ThinkStation P920 | Existing |
| GPUs | 2 × ASUS Dual RTX 3060 12GB | Existing |
| Additional GPU | 1 × RTX 3060 12GB | Planned |
| Cooling fans | ARCTIC P14 Pro PST, five-pack, black | Purchased |
| Active fan array | 3 × 140 mm fans, vertically mounted | Proposed |
| Spare fans | 2 × P14 Pro PST | Available |
| Printed components | Black PETG; ASA alternative | Proposed |
| Fasteners | Mechanical fixings, threaded inserts, fan screws | To specify |
| Seals | Closed-cell EPDM foam | Proposed |
| Fan guards | 140 mm wire guards | Proposed |
| Power/control | Suitable fused 12V supply and PWM controller | To specify |

### Fan specification

- 140 mm, four-pin PWM, PST daisy-chain connectors.
- Advertised speed range: 400–2,500 RPM; zero-RPM mode below 5% PWM.
- Initial operating target: 600–800 RPM, adjusted after thermal testing.
- Continuous minimum airflow preferred during inference.

## Mechanical construction

The design is split into four main assemblies:

1. **Rear adapter:** locates and mechanically retains the original side panel without cutting the chassis.
2. **Upper triangular wedge:** closes the top of the chamber and locates the side panel.
3. **Lower triangular wedge:** closes the bottom and transfers panel weight to a suitable structural mounting point.
4. **Front fan rail:** holds three independently removable 140 mm fans, with guards and vibration isolation.

Use modular printed sections where the printer build volume is insufficient. Add reinforcing ribs, captive fasteners or heat-set inserts, and foam seals at contact surfaces. PETG is the initial material choice; ASA is an alternative for greater thermal resistance. Avoid relying on printed plastic alone to suspend the heavy steel panel. Use mechanical retention and keep printed components away from hot surfaces.

### Provisional dimensions

| Parameter | Initial design target |
|---|---|
| Front wedge opening | 150–160 mm |
| Fan array height | 420 mm, excluding frame and clearances |
| Fan mounting hole pitch | Measure against actual fans |
| Printed wall thickness | 4–5 mm, with ribs, subject to testing |
| Rear fixing and panel lip | Measure from chassis |
| Panel length and height | Measure from original panel |

For a fixed-length side panel of length `L` and a perpendicular front opening `W`, the wedge angle is `asin(W/L)` and the projected length is `sqrt(L² − W²)`. The panel's front edge therefore moves rearwards when angled; the front fan rail or rear adapter must accommodate this offset. Confirm actual attachment geometry before modelling.

## Electrical and software control

The first milestone is the physical build. The fan array can initially run from a suitable independent 12V PWM controller. Check the combined rated current and startup requirements against the supply, wiring and controller channel limits before daisy-chaining fans. Provide strain relief and finger guards, and retain the original Lenovo cooling controls.

A future enhancement is USB-based fan control using a compatible controller and Ubuntu software, with fan speed driven by the hottest GPU. Configure a safe non-zero fallback speed and verify behaviour on boot, USB disconnect and software failure. This is optional and not required for the initial mechanical prototype.

## Thermal validation

1. Record a baseline with the original panel installed using a representative sustained inference workload.
2. Install the wedge with the two existing GPUs and test at 600, 800 and 1,000 RPM.
3. Fit the third GPU once PCIe clearance, power and mechanical support have been verified.
4. Repeat testing at the same ambient temperature, model, context size and power limits where practical.
5. Monitor GPU temperatures, power, onboard fan speeds, CPU temperatures and inference throughput; check for exhaust recirculation and hot spots.

```bash
nvidia-smi --query-gpu=index,temperature.gpu,power.draw,fan.speed,utilization.gpu --format=csv -l 2
```

The goal is lower GPU temperatures and onboard fan noise without sacrificing throughput. No cooling improvement is claimed until measured. Stop testing if temperatures become unsafe or airflow is obstructed.

## Roadmap

- [x] Define wedge cooling concept and project branding.
- [x] Acquire ARCTIC P14 Pro PST five-pack.
- [ ] Measure chassis, panel and mounting points.
- [ ] Design parametric CAD components and fan rail.
- [ ] Print fit-test sections and validate rear retention.
- [ ] Assemble and wire the three-fan array.
- [ ] Benchmark cooling with two GPUs.
- [ ] Install and validate third GPU.
- [ ] Add optional software-controlled fan curves.
- [ ] Publish CAD/STL files and measured thermal results.

## Repository layout

```text
onlyfans-ai/
├── README.md
└── logo.png
```

CAD, STL and benchmark data will be added as the project progresses.

## Disclaimer

Independent hobbyist project. Not affiliated with Lenovo, ARCTIC, NVIDIA or OnlyFans. The name is a parody referring to computer cooling fans. Hardware modifications are undertaken at your own risk. No licence has yet been selected for the project.

---

**OnlyFans AI — because your models deserve a better fan base.**
