# entermotor.com
Technical reference for Audi &amp; VAG OEM retrofits: chassis codes, SFD vs SFD2 diagnostic protection, ODIS / VAS 6154A interfaces, Matrix LED laser headlight OEM part numbers, and ACC prerequisites.
# Audi & VAG OEM Retrofit Technical Reference

A practitioner-maintained technical reference for **Audi, Volkswagen, and Porsche OEM retrofits**, covering chassis platforms, diagnostic tool selection (ODIS vs VCDS vs OBDeleven), SFD / SFD2 protection, verified OEM headlight part numbers, and driver-assistance prerequisites.

Maintained by [EnterMotor](https://www.entermotor.com/) — specialist in OEM-style VAG retrofit kits and [VW & Audi remote ODIS coding](https://www.entermotor.com/product/remote-matching-remote-coding-vw-audi/).

---

## Table of Contents

1. [Audi Chassis & Platform Quick Reference](#1-audi-chassis--platform-quick-reference)
2. [Diagnostic Interfaces & Coding Tools (ODIS / VCDS / OBDeleven)](#2-diagnostic-interfaces--coding-tools-odis--vcds--obdeleven)
3. [SFD vs SFD2 Diagnostic Protection Overview](#3-sfd-vs-sfd2-diagnostic-protection-overview)
4. [Audi Matrix LED & Laser Headlight OEM Part Numbers](#4-audi-matrix-led--laser-headlight-oem-part-numbers)
5. [Driver Assistance & ACC Retrofit Prerequisites](#5-driver-assistance--acc-retrofit-prerequisites)
6. [Pre-Retrofit VIN Verification Checklist](#6-pre-retrofit-vin-verification-checklist)
7. [Full Technical Guides & Documentation](#7-full-technical-guides--documentation)

---

## 1. Audi Chassis & Platform Quick Reference

Always verify fitment by **17-digit VIN** and chassis code rather than model badge or registration year alone.

| Model | Chassis Code | Platform | Common Retrofit Focus |
| :--- | :--- | :--- | :--- |
| Audi A3 / S3 / RS3 | 8V (2014–2020) / 8Y (2021+) | MQB / MQB Evo | Lane Guidance, Keyless Entry, Heated Steering Wheel, Side Assist |
| Audi Q2 / SQ2 | GA (2019–2025) | MQB | Adaptive Cruise Control (ACC), Lane Guidance, Seat Heating, Folding Mirrors |
| Audi Q3 / RSQ3 | F3 (2019–2025) | MQB | ACC, Lane Guidance, Virtual Cockpit, Rear Type-C USB, Phone Box |
| Audi A4 / S4 / RS4 | B9 / B9.5 (8W) | MLB Evo | ACC, Keyless Entry, Auto Hold, Seat Heating, Virtual Cockpit Rainbow |
| Audi A5 / S5 / RS5 | B9 / B9.5 (F5) | MLB Evo | Matrix LED Laser Headlights, ACC, Keyless Entry, Heated Steering Wheel |
| Audi Q5 / SQ5 | FY / FY Facelift | MLB Evo | Matrix LED Headlights, ACC, 360 Surround View, Keyless Entry |
| Audi A6 / S6 / RS6 & A7 / S7 / RS7 | C8 (4K) | MLB Evo | Matrix LED Laser Headlights, 360 Surround View, Night Vision, HomeLink, Seat Heating |
| Audi A8 / S8 | D5 (4N) | MLB Evo | Matrix LED Laser Headlights, Night Vision, ACC |
| Audi Q7 / SQ7 & Q8 / SQ8 / RSQ8 | 4M / 4M Facelift | MLB Evo | Matrix LED Laser Headlights, Night Vision, HomeLink, ACC |

---

## 2. Diagnostic Interfaces & Coding Tools (ODIS / VCDS / OBDeleven)

Hardware installation alone does not activate most modern Audi retrofits. Modules such as headlights, ACC radars, gateways, instrument clusters, and 360° camera control units typically require **Component Protection (CP) removal**, **dataset/parameterization flashing**, and **online SVM/coding**.

| Tool / Interface | Basic Long Coding | Component Protection (CP) | Dataset Flashing & Online SVM | Best Use Case |
| :--- | :---: | :---: | :---: | :--- |
| **VCDS / OBDeleven** | Yes (pre-SFD2) | No | No | Diagnostics, simple adaptations, basic fault reading |
| **VAS 5054A** | Via ODIS | Legacy CAN models | Legacy CAN models | Older pre-DoIP VAG platforms (A4 B8, Q3 8U, A6 C7) |
| **VAS 6154A / VNCI 6154A (DoIP)** | Via ODIS-S / ODIS-E | Yes (with online access) | Yes (with online access) | Modern MLB Evo / MQB Evo retrofits, DoIP flashing, SFD / SFD2 |

* Detailed tool comparison: [VCDS vs OBDeleven vs ODIS for Audi Retrofits](https://www.entermotor.com/blog/vcds-vs-obdeleven-vs-odis-audi-retrofits/)
* Hardware interface comparison: [VAS 6154A vs VNCI 6154A vs VAS 5054A (DoIP)](https://www.entermotor.com/blog/vas-6154a-vs-vnci-6154a-vs-vas-5054a-doip/)
* Remote session workflow: [Audi & VW Remote ODIS Coding Guide](https://www.entermotor.com/blog/audi-vw-remote-odis-coding-guide/)

---

## 3. SFD vs SFD2 Diagnostic Protection Overview

VAG vehicles produced from **2020 onward** progressively introduced **SFD (Schutz Fahrzeug Diagnose)** and **SFD2** diagnostic protection across gateways, instrument clusters, and driver-assistance modules:

* **SFD (Gen 1, ~2020–2023):** Protects selected control units (commonly 09 Central Electrics, 19 Gateway, 5F Infotainment, etc.) with time-limited unlock tokens.
* **SFD2 (Gen 2, late 2023 / MY2024+):** Enforces stricter cryptographic authorization across additional control modules and firmware/coding writes, requiring official-grade ODIS workflows and online authorization rather than offline consumer apps.

For model-year breakdowns and retrofit planning, see the [Audi SFD vs SFD2 Guide](https://www.entermotor.com/blog/audi-sfd-vs-sfd2-difference/).

---

## 4. Audi Matrix LED & Laser Headlight OEM Part Numbers

Verified OEM-spec Matrix LED and Matrix LED Laser headlight part numbers across MLB Evo platforms (sold per single side, left / right; available in brand-new **Hella OEM** or **Genuine Audi Original**):

| Audi Model | Chassis | Lighting Tier | Left Side OEM Part # | Right Side OEM Part # |
| :--- | :--- | :--- | :--- | :--- |
| Audi A5 / S5 / RS5 | B9.5 (F5) | Matrix LED with Laser | `8W6 941 085` | `8W6 941 086` |
| Audi Q5 / SQ5 | FY Facelift | Matrix LED (non-laser) | `80A 941 035` | `80A 941 036` |
| Audi A7 / S7 / RS6 / RS7 | C8 (4K) | Matrix LED with Laser | `4K8 941 085` | `4K8 941 086` |
| Audi A8 / S8 | D5 (4N) | Matrix LED with Laser | `4N0 941 113` | `4N0 941 114` |
| Audi Q7 / SQ7 | 4M Facelift | Matrix LED with Laser | `4M0 941 085` | `4M0 941 086` |
| Audi Q8 / SQ8 / RSQ8 | 4M Facelift | Matrix LED with Laser | `4M8 941 085` | `4M8 941 086` |

* Full fitment, Hella vs Genuine Audi comparison, and coding notes: [Audi Matrix LED & Laser Headlight Retrofit Guide](https://www.entermotor.com/blog/audi-matrix-led-laser-headlight-retrofit-guide-fitment-part-numbers-price/)
* Browse assemblies: [Audi Matrix LED Headlight Category](https://www.entermotor.com/product-category/lighting-lamps/headlight/)

---

## 5. Driver Assistance & ACC Retrofit Prerequisites

### Audi Q2 (GA) & Q3 (F3) Adaptive Cruise Control (2019–2025)
Fitment depends directly on whether the vehicle already left the factory with **Audi Front Assist (pre sense front)**:
* **Vehicles with Front Assist:** Reuse the existing factory front radar; requires ACC control stalk/unit + wiring harness + ODIS coding and calibration.
* **Vehicles without Front Assist:** Requires the Front Assist radar module + ACC control stalk/unit + wiring harness + ODIS coding and radar calibration.
* **No factory Lane Assist windshield camera?** Adding ACC alone does not enable active lane centering. A dedicated bracket-mounted [Audi A3 / Q2 GA / Q3 F3 Lane Guidance & Lane Departure Warning Kit](https://www.entermotor.com/product/audi-a3-8v-q2-ga-q3-f3-lane-guidance-lane-departure-warning/) can be installed without replacing the original windshield.

Reference: [Audi Q2 & Q3 Adaptive Cruise Control Retrofit FAQ](https://www.entermotor.com/blog/audi-q2-q3-adaptive-cruise-control-faq/) | [Audi Q2 GA & Q3 F3 ACC Retrofit Kit](https://www.entermotor.com/product/audi-q2-ga-q3-f3-adaptive-cruise-control/) | [All Audi ACC Retrofit Kits](https://www.entermotor.com/product-category/retrofits/acc/)

### 360° Surround View Camera Calibration
Any 360° camera retrofit or bumper/mirror removal requires static mat calibration (e.g., [VAS721001 360 Environment Camera Calibration Mat](https://www.entermotor.com/product/audi-vw-skoda-seat-original-360-environment-camera-calibration-tool/)) via ODIS so the stitched top-down view aligns accurately.

---

## 6. Pre-Retrofit VIN Verification Checklist

Before ordering any VAG retrofit hardware or booking remote coding, prepare:

1. **17-digit VIN** and production date
2. **Exact chassis code** (e.g., `Q2 GA`, `Q3 F3`, `A4 B9`, `A6 C8`)
3. **Current factory options** (Front Assist, Lane Assist windshield camera, headlight tier, steering wheel shape)
4. **Active fault scan** (resolve existing electrical/bus faults before adding new modules)
5. **Workshop & coding plan** (stable battery maintainer + VAS 6154A / VNCI 6154A interface for ODIS)

---

## 7. Full Technical Guides & Documentation

* [Audi SFD vs SFD2 Difference Explained](https://www.entermotor.com/blog/audi-sfd-vs-sfd2-difference/)
* [Audi Matrix LED & Laser Headlight Retrofit Guide](https://www.entermotor.com/blog/audi-matrix-led-laser-headlight-retrofit-guide-fitment-part-numbers-price/)
* [Audi Q2 & Q3 Adaptive Cruise Control Retrofit FAQ](https://www.entermotor.com/blog/audi-q2-q3-adaptive-cruise-control-faq/)
* [Audi Phone Box Wireless Charging Comparison Guide](https://www.entermotor.com/blog/audi-phone-box-wireless-charging-guide/)
* [Audi A6 / A7 C8 Side Assist Without ACC Guide](https://www.entermotor.com/blog/audi-a6-a7-c8-side-assist-without-acc/)
* [VW & Audi Remote ODIS Coding Service](https://www.entermotor.com/product/remote-matching-remote-coding-vw-audi/)

## 8.Interactive Retrofit Tools & Handbooks
* [Audi & VW Remote ODIS & SFD2 Handbook](https://entermotorcom.gitbook.io/audi-vw-odis-sfd2-handbook)
* [Audi SFD2 & ODIS Retrofit Compatibility Checker](https://audi-sfd2-checker.entermotorcom.workers.dev/)
* [Audi 360° Surround View Camera & Calibration Planner](https://audi-360-camera-planner.netlify.app/)
* [Audi OEM Seat Heating Retrofit Kit Selector](https://audi-oem-seat-heating-retrofit.vercel.app/)
*  [Audi Side Assist & Blind Spot Radar Lookup](https://audi-side-assist-lookup.onrender.com/)

**Contact / VIN Fitment Support:** `service@entermotor.com` | Website: [EnterMotor](https://www.entermotor.com/)
