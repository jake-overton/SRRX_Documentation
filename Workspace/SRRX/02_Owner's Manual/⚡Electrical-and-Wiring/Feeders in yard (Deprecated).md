### Ground-Truth Electrical Netlist: West Yard Ladder
#### Note: Only applies to Peco turnouts with power-routing frogs
![[Yard ladder.png|524]]
**Polarity Invariant:**
* **North Rail (Upper on Diagram):** **Net_Rail_A** ($\text{DCC Phase A} \mid \text{DC } +$)
* **South Rail (Lower on Diagram):** **Net_Rail_B** ($\text{DCC Phase B} \mid \text{DC } -$)
---

| Segment / Track             | Compass Rail | Physical Turnout Role       | Joiner at Inbound (West)    | Polarity Net | Feeder Drop Required?     | Notes / Isolation                               |
| --------------------------- | ------------ | --------------------------- | --------------------------- | ------------ | ------------------------- | ----------------------------------------------- |
| **Boundary A (Entrance)**   | North Rail   | Mainline / Ladder Throat    | **Insulated Joiner**        | `Net_Rail_A` | **YES** (East side of A)  | Blocks power bleeding from orange district.     |
| **Boundary A (Entrance)**   | South Rail   | Mainline / Ladder Throat    | **Insulated Joiner**        | `Net_Rail_B` | **YES** (East side of A)  | Blocks power bleeding from orange district.     |
| **Turnout 1 (Main Body)**   | North Rail   | Continuous Outer Stock Rail | Metal (from A)              | `Net_Rail_A` | Powered via Entrance A    | Unbroken rail straight to spine.                |
| **Turnout 1 (Main Body)**   | South Rail   | Stock & Point Assembly      | Metal (from A)              | `Net_Rail_B` | Powered via Entrance A    | Feeds frog contact via closure wiper.           |
| **Spine B (T1 to T2)**      | North Rail   | Continuous Through Rail     | **Metal Joiner**            | `Net_Rail_A` | Optional (Feeds through)  | Continuous mechanical & electrical rail.        |
| **Spine B (T1 to T2)**      | South Rail   | Through Closure / Heel Rail | **Metal Joiner**            | `Net_Rail_B` | **Recommended Feed**      | Carries `Net_Rail_B` directly to Turnout 2 toe. |
| **Track C (Lower Siding)**  | North Rail   | Diverging Frog Exit Rail    | **Insulated Joiner (at C)** | `Net_Rail_A` | **YES** (Via SPST for DC) | Cuts wiper back-feed to T1 frog.                |
| **Track C (Lower Siding)**  | South Rail   | Continuous Outer Stock Rail | **Metal Joiner**            | `Net_Rail_B` | **YES** (Direct to Bus)   | Continuous stock rail from T1 toe.              |
| **Turnout 2 (Main Body)**   | North Rail   | Stock & Point Assembly      | Metal (from Spine B)        | `Net_Rail_A` | Powered via Spine B       | Feeds T2 frog contact via wiper.                |
| **Turnout 2 (Main Body)**   | South Rail   | Continuous Outer Stock Rail | Metal (from Spine B)        | `Net_Rail_B` | Powered via Spine B       | Continuous rail through to siding E.            |
| **Track E (Middle Siding)** | North Rail   | Through Frog Exit Rail      | **Insulated Joiner (at E)** | `Net_Rail_A` | **YES** (Via SPST for DC) | Cuts wiper back-feed to T2 frog.                |
| **Track E (Middle Siding)** | South Rail   | Continuous Outer Stock Rail | **Metal Joiner**            | `Net_Rail_B` | **YES** (Direct to Bus)   | Continuous stock rail through from Spine B.     |
| **Track D (Upper Siding)**  | North Rail   | Continuous Outer Stock Rail | **Metal Joiner**            | `Net_Rail_A` | **YES** (Direct to Bus)   | Continuous stock rail through from T2 toe.      |
| **Track D (Upper Siding)**  | South Rail   | Diverging Frog Exit Rail    | **Insulated Joiner (at D)** | `Net_Rail_B` | **YES** (Via SPST for DC) | Cuts wiper back-feed to T2 frog.                |

---
### Step-by-Step Movement Simulation & Reality Check
*Locomotive Configuration: 4-axle Diesel (Left wheels pick up North Rail; Right wheels pick up South Rail).*
#### Route 1: Eastbound Run into Track C (Lower Siding)
1. **Traversing Boundary A:**
* Left wheel crosses North insulated joiner (`Net_Rail_A` to `Net_Rail_A`).
* Right wheel crosses South insulated joiner (`Net_Rail_B` to `Net_Rail_B`).
* *Check:* Polarities match across the gap. Zero phase short.
2. **Entering Turnout 1 (Thrown Diverging):**
* Left wheel rolls onto the curved closure rail. Internal wiper routes `Net_Rail_A` to the frog.
* Right wheel stays on the solid continuous stock rail (`Net_Rail_B`).
3. **Crossing Frog & Joiner C:**
* Left wheel rolls over the plastic Insulfrog tip and onto the North rail of Track C (past Insulator C). Left rail pickup sees `Net_Rail_A` from the siding feeder.
* Right wheel rolls along continuous stock rail through standard metal joiner, maintaining `Net_Rail_B`.
* *Check:* As wheel bridges Insulator C, both sides of the gap are `Net_Rail_A`. Zero short. Locomotive proceeds cleanly into siding C.
#### Route 2: Eastbound Run into Track E (Middle Siding)
1. **Traversing Boundary A & Turnout 1 (Thrown Normal/Through):**
* Left wheel follows continuous North stock rail (`Net_Rail_A`).
* Right wheel follows straight closure rail (`Net_Rail_B`) through the frog.
2. **Traversing Spine B:**
* Left wheel crosses standard metal joiner into Turnout 2 toe (`Net_Rail_A`).
* Right wheel crosses standard metal joiner into Turnout 2 toe (`Net_Rail_B`).
* *Check:* Both rails maintain uninterrupted power down the ladder throat.
3. **Entering Turnout 2 (Thrown Normal/Through to E):**
* Left wheel rolls over the plastic Insulfrog tip, crossing Insulator E onto Track E North rail (`Net_Rail_A` from siding feeder).
* Right wheel follows continuous South stock rail across standard metal joiner (`Net_Rail_B`).
* *Check:* As metal wheel bridges Insulator E, both sides of the gap are `Net_Rail_A`. Zero short circuit.
#### Route 3: Eastbound Run into Track D (Upper Siding)
1. **Traversing Spine B & Entering Turnout 2 (Thrown Diverging to D):**
* Left wheel follows continuous North stock rail through standard metal joiner onto Track D North rail (`Net_Rail_A`).
* Right wheel follows curved closure rail toward Track D. Wiper energizes frog.
2. **Crossing Frog & Joiner D:**
* Right wheel rolls over the plastic Insulfrog tip, crossing Insulator D onto Track D South rail (`Net_Rail_B` from siding feeder).
* Left wheel remains on continuous outer stock rail (`Net_Rail_A`).
* *Check:* As metal wheel bridges Insulator D, both sides of the gap are `Net_Rail_B`. Zero short circuit.
---
### Mechanical & Electrical Hardware Verification
1. **Verify Point Blade Contact Pressure:** Pre-install check.
Before pinning or gluing down ST-5/ST-6 turnouts, verify that the internal over-center spring snaps the point blades firmly against the stock rail in both positions.
*Verification:* Feeler gauge or thin card cannot slide between the closed point blade and the stock rail without resistance.
2. **Verify Frog Rail Isolation on Sidings:** Continuity check.
With insulators installed at C, D, and E, place multimeter probes across each insulated gap with siding feeders disconnected.
*Verification:* Multimeter reads open loop (O.L.) across the gap regardless of which direction the turnout points are thrown.
3. **Verify Invariant Bus Polarity:** Track feed test.
Power the track bus and measure DC/DCC voltage on every track segment: red probe on North rail, black probe on South rail.
*Verification:* Multimeter indicates positive polarity on every track without reversing probe leads.