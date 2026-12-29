# CAN-Tenna
2.4 GHz Circular Waveguide Wi-Fi Cantenna (DIY Long-Range Antenna)

A technical build guide and engineering reference for a directional **2.4 GHz circular waveguide Wi-Fi antenna ("Cantenna")** constructed from a **95 mm inner-diameter metal coffee tin** (such as the Orion 9.5 cm coffee canister), paired with a short RF pigtail and an external-antenna USB Wi-Fi adapter (e.g., **TP-Link TL-WN722N v2/v3** or **ALFA AWUS036ACH** in single-chain/MIMO test configurations).

> **Legal & RF Safety Notice (EU / Slovakia):** On the 2.4 GHz band, the maximum permitted Equivalent Isotropically Radiated Power (EIRP) is **20 dBm (100 mW)**. Directional antenna gain adds to transmitter output power (minus cable/connector losses). Always verify local regulatory compliance before active transmission; passive monitoring/receive experiments avoid TX EIRP violations, and transmitting into an open/unterminated RF port can damage PA stages.

---

## Table of Contents

1. [Physics & Design Limitations](#physics--design-limitations)
2. [Calculated Dimensions & Equations](#calculated-dimensions--equations)
3. [Bill of Materials (BOM)](#bill-of-materials-bom)
4. [Step-by-Step Build Procedure](#step-by-step-build-procedure)
5. [Adapter & MIMO Notes (TP-Link v2/v3 & AWUS036ACH)](#adapter--mimo-notes-tp-link-v2v3--awus036ach)
6. [Length Scaling (150 mm vs. 300 mm)](#length-scaling-150-mm-vs-300-mm)
7. [Expected Performance & Link Budget](#expected-performance--link-budget)
8. [Alignment, Polarization & Field Tuning](#alignment-polarization--field-tuning)
9. [Troubleshooting Checklist](#troubleshooting-checklist)

---

## Physics & Design Limitations

- **Why not a Pringles tube?** Standard Pringles cans have an inner diameter of roughly **73–75 mm**, which sits below/at the cutoff region for 2.4 GHz $\text{TE}_{11}$ propagation, causing severe attenuation. Thin metallized foil/Mylar liners also add resistive losses compared to solid steel/aluminum/tinplate.
- **Never insert the USB adapter inside the waveguide:** Placing the adapter body, PCB antenna, or USB hardware inside the cylinder detunes impedance matching, increases VSWR, and causes reflections. Keep the adapter outside and feed only a short, straight bare-copper monopole probe through the connector.

---

## Calculated Dimensions & Equations

Baseline design values for center frequency $f = 2.44\text{ GHz}$ ($\lambda_0 \approx 123\text{ mm}$) and inner diameter $D = 95\text{ mm}$:

- **Cutoff wavelength ($\text{TE}_{11}$):**
  $$\lambda_c = 1.706 \cdot D = 1.706 \cdot 95 \approx 162.1\text{ mm}$$
- **Guide wavelength:**
  $$\lambda_g = \frac{\lambda_0}{\sqrt{1 - \left(\frac{\lambda_0}{\lambda_c}\right)^2}} \approx \frac{123}{\sqrt{1 - \left(\frac{123}{162.1}\right)^2}} \approx 188.8\text{ mm}$$
- **Probe hole offset from inner closed bottom ($\lambda_g / 4$):**
  $$d_{\text{hole}} = \frac{\lambda_g}{4} \approx 47.2\text{ mm} \rightarrow \mathbf{47\text{ mm}}$$
- **Probe length inside the can ($\lambda_0 / 4$):**
  $$l_{\text{probe}} = \frac{\lambda_0}{4} \approx 30.75\text{ mm} \rightarrow \mathbf{31\text{ mm}}$$

| Parameter | Value | Measurement Reference |
| :--- | :--- | :--- |
| Inner diameter ($D$) | `95 mm` | Smooth interior wall (verify with calipers) |
| Total canister length | `~150 mm` (baseline) | Open front end; optional `200–300 mm` extension |
| Connector center offset | `47 mm` | From **inner** closed bottom wall |
| Copper probe length | `31 mm` | From inner wall/flange plane to wire tip |
| Probe wire gauge | `1.5–2.5 mm` | Bare solid copper (wider bandwidth tolerance) |

---

## Bill of Materials (BOM)

- **Waveguide body:** Smooth cylindrical metal coffee tin, `Ø 95 mm` inner diameter, `~150 mm` length (closed back, open front).
- **RF bulkhead connector:** Panel-mount **N-female** 4-hole flange connector.
- **Radiating probe:** Solid bare copper wire, `Ø 1.5–2.5 mm` (e.g., stripped core from installation cable).
- **RF pigtail:** Short (`10–15 cm`), low-loss **N-male to RP-SMA** jumper (e.g., LMR-195 or RG-316; verify connector gender/pinout against your adapter).
- **Hardware & prep:** M3 machine screws, nuts, star/lock washers, fine sandpaper (to strip paint for RF ground), calipers, soldering iron, active/quality USB extension cable.
- **Wi-Fi adapter:** External-antenna 2.4 GHz / dual-band adapter (e.g., TP-Link TL-WN722N v2/v3 or ALFA AWUS036ACH).

---

## Step-by-Step Build Procedure

1. **Verify geometry:** Measure the exact inner diameter and bottom-wall thickness with calipers. Mark the center of the probe hole at **47 mm** from the **inside** closed bottom.
2. **Prepare ground plane:** Sand away exterior paint/lacquer around the mounting zone down to bare metal so the N-female flange makes a low-impedance RF ground bond around its full perimeter.
3. **Drill & deburr:** Drill the center feedthrough hole (sized to your N-female barrel) and four M3 flange holes. Deburr both sides with a file.
4. **Solder the probe:** Cut a straight piece of copper wire (~38 mm), solder it cleanly into the N-female center cup with minimal solder blob, and trim **after** soldering so it extends **31 mm** from the inner mounting plane.
5. **Assemble & verify continuity:** Mount the N-female connector with M3 fasteners and star washers. Confirm the probe is straight and perpendicular to the wall, and verify **open circuit ($\infty\text{ }\Omega$)** between center pin and shell/can, plus solid continuity between the shell and can.
6. **Mount adapter externally:** Attach the adapter outside near the rear of the can using a short pigtail (`10–15 cm`), and run USB back to the host via a USB extension cable rather than lengthening 2.4 GHz coax.

---

## Adapter & MIMO Notes (TP-Link v2/v3 & AWUS036ACH)

- **TP-Link TL-WN722N v2/v3:** Uses **Realtek RTL8188EUS** (single external RP-SMA antenna). Antenna gain is identical regardless of revision; for Linux monitor/injection workflows, confirm external driver support (`rtl8188eus`).
- **ALFA AWUS036ACH:** Uses **Realtek RTL8812AU** with **2×2 MIMO** and two identical dual-band (2.4 / 5 GHz) RP-SMA antennas.
  - **1 Cantenna + 1 stock 5 dBi antenna:** Asymmetric chains; one chain gets directional gain while the other hears omnidirectional noise (and is mismatched on 5 GHz).
  - **2 Cantennas:** Required to preserve 2×2 MIMO directional gain across both RF chains.
  - Keep unused TX-capable RF ports terminated or fitted with an antenna.

---

## Length Scaling (150 mm vs. 300 mm)

Doubling the `95 mm` canister length from `~150 mm` to `~300 mm`:

- **Keep `d_hole = 47 mm` and `l_probe = 31 mm` unchanged** (governed by diameter $D$ and frequency, not overall length).
- **Expected effect:** Modest gain bump (~`10 dBi` toward `11–12 dBi`) and better rear/side rejection, with diminishing returns beyond ~`200–300 mm` because aperture diameter primarily sets beamwidth while longer walls add resistive loss.
- If joining two tins, ensure a smooth, electrically continuous 360° seam (soldered or copper-foil taped inside) to avoid reflections.

---

## Expected Performance & Link Budget

- **Typical antenna gain:** ~`10–12 dBi` (net ~`9–10.5 dBi` at the adapter port after `~1–1.5 dB` short pigtail/connector loss).
- **Sample 2.4 GHz link budget (2440 MHz):**
  - $P_{\text{TX}} = +20\text{ dBm}$, $G_{\text{TX}} = +2\text{ dBi}$, $G_{\text{RX}} = +11\text{ dBi}$, $L_c = -1.5\text{ dB}$, sensitivity $= -75\text{ dBm}$
  - $\text{FSPL}_{\max} = 20 + 2 + 11 - 1.5 - (-75) = 106.5\text{ dB} \Rightarrow d_{\text{FSPL}} \approx 2.06\text{ km}$
  - Subtracting $\ge 10\text{ dB}$ real-world fade/fading/build margin yields practical estimates:
    - **Clear Line-of-Sight (to stock AP):** ~`500 m – 1.5 km` stable (up to ~`2–3 km` beacon/low-rate)
    - **Directional-to-directional LOS:** ~`3–6+ km`
    - **Partial foliage / suburban clutter:** ~`100–300 m`
    - **Indoor / through walls:** ~`40–100 m` (heavy reinforced concrete blocks links)

---

## Alignment, Polarization & Field Tuning

- **Polarization:** Orient the canister so the internal probe sits **vertically** (connector straight down or straight up) to match standard vertical Wi-Fi polarization.
- **Fresnel zone:** Keep the first Fresnel zone clear (at 2.4 GHz over 1 km, midpoint radius is ~`5.5 m`); elevate the antenna.
- **Aiming:** Sweep azimuth and elevation slowly while logging RSSI (e.g., `iwconfig` or `wavemon` on Linux) to peak negative dBm.

---

## Troubleshooting Checklist

- **No improvement over stock antenna:** Check for paint under the N-flange, short/bent probe, loose pigtail, or long thin coax cable.
- **High noise / unstable link on AWUS036ACH:** Check mixed-antenna chain behavior and verify channel/band matching (2.4 GHz waveguide is not tuned for 5 GHz).
- **Channel-edge drop (Ch 1 vs. Ch 13):** `47 mm` is a broadband compromise around 2.44 GHz; fine-tune probe offset by a few millimeters while monitoring RSSI.
