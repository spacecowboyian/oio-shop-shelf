# Air conditioning (CL-1–16 and CL-19–32)

[Contents](00-index.md) · [Review notes](10-needs-review.md)

Source: Toyota RM062K, French European edition, May 1987. English tables retain printed units. Decimal commas or points follow the transcription on each page. Each page links to its original scan.

<a id="p516"></a> **[PDF p.516](../page-images/p0516.png)** · CL-1

### Air conditioning — contents

| Subject | Printed page |
|---|---|
| General description | CL-2 |
| Wiring diagrams | CL-4 |
| Component locations | CL-9 |
| Precautions, special tools and equipment | CL-10 |
| Troubleshooting | CL-11 |
| Manifold gauge checks | CL-12 |
| On-vehicle inspection | CL-13 |
| Refrigeration system, checking charge and connecting gauges | CL-14 |
| Evacuation and charging | CL-15 |
| Compressor | CL-16 |
| Receiver | CL-19 |
| Condenser | CL-20 |
| Cooling unit | CL-21 |
| Evaporator | CL-23 |
| Refrigerant lines | CL-24 |
| A/C switch and condenser fan motor | CL-25 |
| Pressure switch, coolant temperature sensor, relays | CL-27 |
| Thermistor | CL-28 |
| A/C amplifier | CL-29 |
| Vacuum switching valve | CL-32 |

Compressor pages **[CL-17](14b-compressor.md#p573) and [CL-18](14b-compressor.md#p574)** occur at PDF pages **573 and 574**, between Appendix C pages, in this scan.

[French and English by region](../translation/p0516.md)

<a id="p517"></a> **[PDF p.517](../page-images/p0517.png)** · CL-2

### Refrigeration cycle

1. The compressor discharges high-temperature, high-pressure refrigerant vapor carrying the heat taken up in the evaporator and the heat added by compression.
2. The vapor flows through the condenser, gives up heat and condenses to liquid.
3. The receiver/drier stores and filters liquid refrigerant until the evaporator needs it.
4. The expansion valve meters the liquid and reduces its pressure and temperature, producing a cold liquid/vapor mixture.
5. In the evaporator the liquid absorbs heat from the warm air passing over the fins and tubes and evaporates. Vapor returns through the suction port to the compressor and the cycle repeats.

The air distribution drawing labels defogger, face and foot outlets and the blower. The receiver removes moisture and traps contaminants. **Printed callout anomaly:** the compressor caption says compression lowers gas temperature and pressure. The numbered description and the discharge/suction drawing identify hot, high-pressure discharge.

Toyota’s MR2 AW11 factory manual, Air Conditioning (PDF 940), independently describes the same hot, high-pressure discharge vapor passing from compressor to condenser.

[French and English by region](../translation/p0517.md)

<a id="p518"></a> **[PDF p.518](../page-images/p0518.png)** · CL-3

### Magnetic clutch control

The schematic identifies battery, ignition switch, fuse, circuit breaker, heater relay, A/C fuse and switch, blower motor and control, A/C amplifier, dual pressure switch, clutch relay, idle-up vacuum switching valve, temperature sensor, speed sensor, thermistor and magnetic clutch.

Turn ignition ON and blower ON. The heater relay operates and the blower runs. Turning A/C ON supplies the amplifier. The dual pressure switch closes within the stated refrigerant pressure range, **2.1 kg/cm² (206 kPa) to below 27 kg/cm² (2,648 kPa)**. The thermistor signals evaporator temperature to the amplifier. The vacuum switching valve operates and raises idle speed. The clutch relay and temperature switch close (sensor below **180 °C**) and the clutch engages. The speed sensor reports compressor rotation to the amplifier. With the compressor turning freely, the clutch remains energized. The 1C starting circuit prevents intermittent clutch energization during engine starting.

[French and English by region](../translation/p0518.md)

<a id="p519"></a> **[PDF p.519](../page-images/p0519.png)** · CL-4

### A/C wiring — 4A-GE and 2E with power steering

Left-hand drive and right-hand drive. The drawing identifies separate engine power feeds, ignition switch and battery, 30 A circuit breaker, heater relay, 7.5 A A/C supply, blower motor/resistor/speed switch, dual pressure switch, A/C indicator and controls, idle-up vacuum switching valve, compressor temperature/speed sensing and magnetic clutch. The right side shows engine main relay, radiator/condenser fans, high-pressure switch, coolant temperature switch and clutch/fan relays. The amplifier drawings distinguish 4A-GE and 2E terminals. The legend distinguishes equipment with and without a heater. Retain the printed connector face orientations, terminal numbers and line styles when tracing a circuit.

**Numbered connections in the drawing.** 1 compressor/clutch connection, 2 A/C control switch, 3 thermistor, 4 dual pressure switch, 5 high-pressure switch, 6 A/C amplifier, 7 junction connector, 8 condenser fan motor, 9 five-terminal fan relay, 10 magnetic clutch relay and four-terminal fan relay (same connector type), 11 variable resistor on heaterless versions, 12 blower motor, 13 blower resistor, 14 blower speed switch, 15 engine main relay, 16 radiator fan relay, 17 coolant temperature switch, 18 radiator fan motor, 19 two-pin component marked by a circle and cross; use its printed label and the wiring on this variant. RDI and CDS fan circuits are marked 30 A. The harness and connector numbers in the original diagram identify pin positions.

In this drawing connector 9 is labeled fan relay No. 2 and the four-pin fan relay at connector 10 is labeled No. 3. The connector counts differ from the No. 2/No. 3 relay test schematics at [CL-27](14-air-conditioning.md#p540)–28.

The [CL-26](14-air-conditioning.md#p539) operating circuit also labels the five-terminal changeover relay No. 2 and the four-terminal relay No. 3. Toyota’s MR2 AW11 bench-test page (PDF 971) uses that naming. On the Corolla [CL-27](14-air-conditioning.md#p540) and [CL-28](14-air-conditioning.md#p541) test pages, identify the four-terminal and five-terminal test diagrams by contact arrangement and the markings on the actual relay. The numbers in the test headings alone do not identify the socket or its pinout.



> **Source discrepancy.** Power-steering circuit CL-4/5 and CL-26 label the five-terminal changeover fan relay No. 2 and the four-terminal fan relay No. 3. CL-27/28 reverse the bench-test headings. Verify the installed relay markings, contact diagram and terminal identification before energizing it.


The English RM062E diagram and bench pages reproduce the same numbering conflict. AC-26 identifies the five-contact changeover relay as No. 2. AC-27 labels the four-contact bench figure No. 2 and AC-28 labels the five-contact bench figure No. 3. A separate Corolla factory AC-29/30 uses No. 2 for the five-contact relay, but its coil terminals are 6 and 2; the RM062E AC-28 drawing uses 4 and 5. Identify the installed part and pin markings before applying a test. [Toyota RM062E AC-26](https://fcache1.pakwheels.com/original/4X/9/3/3/933a88448620facc41ee0a62067e058322a5ec7c.jpg) · [Toyota RM062E AC-27](https://fcache1.pakwheels.com/original/4X/1/0/d/10d0142926e9dd0926ade20cc1d1c5f2e93e382a.jpg) · [Toyota RM062E AC-28](https://fcache1.pakwheels.com/original/4X/5/8/8/588d8dc6f843e5e0c3036ef1cd4a02d48c3355a9.jpg) · [Corolla factory AC-29](https://jdmfsm.info/Auto/Japan/Toyota/Corolla/E90%20Corolla%20%281987-1992%29/1987-1992%20Corolla%20All-Trac%20Service%20Manual/1987-1992%20Corolla%20All-Trac%20Service%20Manual.pdf#page=79) · [Corolla factory AC-30](https://jdmfsm.info/Auto/Japan/Toyota/Corolla/E90%20Corolla%20%281987-1992%29/1987-1992%20Corolla%20All-Trac%20Service%20Manual/1987-1992%20Corolla%20All-Trac%20Service%20Manual.pdf#page=80)

[Source discrepancy · read before using the affected entry](10-needs-review.md#p519)

[French and English by region](../translation/p0519.md)

<a id="p520"></a> **[PDF p.520](../page-images/p0520.png)** · CL-5

### A/C wiring — right-hand drive with heater

4A-GE and 2E with power steering, right-hand-drive models except those without a heater. Follow this variant for the three-position OFF/ECONO/A/C switch, thermistor, A/C amplifier connections and blower switch. The print shows separate engine feeds and amplifier terminals for 4A-GE and 2E, idle-up valve, dual pressure switch, clutch and compressor sensors, condenser/radiator fans, fan and clutch relays, high-pressure and coolant switches. The connector faces below correspond to the circled callouts on the circuit.

**Numbered connections in the drawing.** 1 compressor/clutch connection, 2 A/C control switch, 3 thermistor, 4 dual pressure switch, 5 high-pressure switch, 6 A/C amplifier, 7 junction connector, 8 condenser fan motor, 9 five-terminal fan relay, 10 magnetic clutch relay and four-terminal fan relay (same connector type), 12 blower motor, 13 blower resistor, 14 blower speed switch, 15 engine main relay, 16 radiator fan relay, 17 coolant temperature switch, 18 radiator fan motor, 19 two-pin component marked by a circle and cross; use its printed label and the wiring on this variant. RDI and CDS fan circuits are marked 30 A. The harness and connector numbers in the original diagram identify pin positions.

In this drawing connector 9 is labeled fan relay No. 2 and the four-pin fan relay at connector 10 is labeled No. 3. The connector counts differ from the No. 2/No. 3 relay test schematics at [CL-27](14-air-conditioning.md#p540)–28.

The [CL-26](14-air-conditioning.md#p539) operating circuit also labels the five-terminal changeover relay No. 2 and the four-terminal relay No. 3. Toyota’s MR2 AW11 bench-test page (PDF 971) uses that naming. On the Corolla [CL-27](14-air-conditioning.md#p540) and [CL-28](14-air-conditioning.md#p541) test pages, identify the four-terminal and five-terminal test diagrams by contact arrangement and the markings on the actual relay. The numbers in the test headings alone do not identify the socket or its pinout.



> **Source discrepancy.** Power-steering circuit CL-4/5 and CL-26 label the five-terminal changeover fan relay No. 2 and the four-terminal fan relay No. 3. CL-27/28 reverse the bench-test headings. Verify the installed relay markings, contact diagram and terminal identification before energizing it.


The English RM062E diagram and bench pages reproduce the same numbering conflict. AC-26 identifies the five-contact changeover relay as No. 2. AC-27 labels the four-contact bench figure No. 2 and AC-28 labels the five-contact bench figure No. 3. A separate Corolla factory AC-29/30 uses No. 2 for the five-contact relay, but its coil terminals are 6 and 2; the RM062E AC-28 drawing uses 4 and 5. Identify the installed part and pin markings before applying a test. [Toyota RM062E AC-26](https://fcache1.pakwheels.com/original/4X/9/3/3/933a88448620facc41ee0a62067e058322a5ec7c.jpg) · [Toyota RM062E AC-27](https://fcache1.pakwheels.com/original/4X/1/0/d/10d0142926e9dd0926ade20cc1d1c5f2e93e382a.jpg) · [Toyota RM062E AC-28](https://fcache1.pakwheels.com/original/4X/5/8/8/588d8dc6f843e5e0c3036ef1cd4a02d48c3355a9.jpg) · [Corolla factory AC-29](https://jdmfsm.info/Auto/Japan/Toyota/Corolla/E90%20Corolla%20%281987-1992%29/1987-1992%20Corolla%20All-Trac%20Service%20Manual/1987-1992%20Corolla%20All-Trac%20Service%20Manual.pdf#page=79) · [Corolla factory AC-30](https://jdmfsm.info/Auto/Japan/Toyota/Corolla/E90%20Corolla%20%281987-1992%29/1987-1992%20Corolla%20All-Trac%20Service%20Manual/1987-1992%20Corolla%20All-Trac%20Service%20Manual.pdf#page=80)

[Source discrepancy · read before using the affected entry](10-needs-review.md#p520)

[French and English by region](../translation/p0520.md)

<a id="p521"></a> **[PDF p.521](../page-images/p0521.png)** · CL-6

### A/C wiring — 4A-F and non-power-steering 4A-GE/2E

Left- and right-hand drive. The drawing distinguishes engine-specific feeds and amplifier terminals (4A-GE versus 4A-F/2E), with/without-heater circuits, magnetic clutch and compressor temperature switch, idle-up valve, blower speed switch, resistor, dual pressure switch, indicator, thermistor and variable resistor on heaterless equipment. The fan circuits show engine main relay, radiator and condenser fans, pressure and coolant switches, clutch and fan relays. Read numbered connector faces against the original diagram.

**Numbered connections in the drawing.** 1 compressor/clutch connection, 2 A/C control switch, 3 thermistor, 4 dual pressure switch, 5 high-pressure switch, 6 A/C amplifier, 7 junction connector, 8 condenser fan motor, 9 five-terminal fan relay, 10 magnetic clutch relay and four-terminal fan relay (same connector type), 11 variable resistor on heaterless versions, 12 blower motor, 13 blower resistor, 14 blower speed switch, 15 engine main relay, 16 radiator fan relay, 17 coolant temperature switch, 18 radiator fan motor, 19 two-pin component marked by a circle and cross; use its printed label and the wiring on this variant. RDI and CDS fan circuits are marked 30 A. The harness and connector numbers in the original diagram identify pin positions.

[French and English by region](../translation/p0521.md)

<a id="p522"></a> **[PDF p.522](../page-images/p0522.png)** · CL-7

### A/C wiring — right-hand drive with heater

4A-GE without power steering, 2E without power steering, and 4A-F. Right-hand drive except models without a heater. The drawing distinguishes the OFF/ECONO/A/C switch, thermistor and amplifier connections for this variant. It includes ignition and battery feeds, blower controls, dual pressure switch, compressor clutch and temperature switch, idle-up valve, clutch/fan relays, radiator and condenser fans. The connector faces retain the numbered terminal orientation of the scan.

**Numbered connections in the drawing.** 1 compressor/clutch connection, 2 A/C control switch, 3 thermistor, 4 dual pressure switch, 5 high-pressure switch, 6 A/C amplifier, 7 junction connector, 8 condenser fan motor, 9 five-terminal fan relay, 10 magnetic clutch relay and four-terminal fan relay (same connector type), 12 blower motor, 13 blower resistor, 14 blower speed switch, 15 engine main relay, 16 radiator fan relay, 17 coolant temperature switch, 18 radiator fan motor, 19 two-pin component marked by a circle and cross; use its printed label and the wiring on this variant. RDI and CDS fan circuits are marked 30 A. The harness and connector numbers in the original diagram identify pin positions.

[French and English by region](../translation/p0522.md)

<a id="p523"></a> **[PDF p.523](../page-images/p0523.png)** · CL-8

### A/C wiring — 1C diesel

The engine-specific diagram identifies the battery/ignition feeds, circuit breaker, heater relay, blower motor, resistor and speed control, dual pressure switch and indicator, idle-up switching valve, compressor clutch and rotation sensor. The amplifier, thermistor, variable resistor on heaterless versions and starting circuit are shown with wiring variants distinguished by line style for with/without heater and power steering. Fan control identifies engine main relay, clutch relay, radiator and condenser fans, high-pressure and coolant switches, and the fan relays. Use the connector-face key and engine-specific terminal labels on the original diagram.

**Numbered connections in the drawing.** 1 compressor/clutch connection, 2 A/C control switch, 3 thermistor, 4 dual pressure switch, 5 high-pressure switch, 6 A/C amplifier, 7 junction connector, 8 condenser fan motor, 9 five-terminal fan relay, 10 magnetic clutch relay and four-terminal fan relay (same connector type), 11 variable resistor on heaterless versions, 12 blower motor, 13 blower resistor, 14 blower speed switch, 15 engine main relay, 16 radiator fan relay, 17 coolant temperature switch, 18 radiator fan motor, 19 two-pin component marked by a circle and cross; use its printed label and the wiring on this variant. RDI and CDS fan circuits are marked 30 A. The harness and connector numbers in the original diagram identify pin positions.

[French and English by region](../translation/p0523.md)

<a id="p524"></a> **[PDF p.524](../page-images/p0524.png)** · CL-9

### A/C component locations

Engine compartment: dual pressure switch, high-pressure switch, liquid and suction tubes, low- and high-pressure charging valves, condenser fan motor, idle-up vacuum switching valve, compressor, suction and discharge hoses, condenser and receiver. The cabin views distinguish 1C from other engines and locate A/C amplifier, cooling unit, circuit breaker, **7.5 A** A/C fuse, A/C switch and thermistor.

[French and English by region](../translation/p0524.md)

<a id="p525"></a> **[PDF p.525](../page-images/p0525.png)** · CL-10

### R-12 precautions, fittings and service equipment

The 1987 instructions for R-12 specify eye protection, storage of service cans at **40 °C or less**, ventilation and separation from open flame. Avoid skin contact. The source specifies slow discharge when emptying the system. For actual service, recover refrigerant with appropriate equipment. The original first-aid paragraph says not to rub the affected area, to flush with plenty of water, seek immediate medical care and avoid self-treatment. It also mentions petroleum jelly on skin as historical advice.

Apply a few drops of refrigerating oil to the O-ring joint seats. Use two wrenches to prevent twisting a line. Tighten the joint as specified.

| Connection | cm·kg | N·m |
|---|---:|---:|
| 0.31-inch pipe | 140 | 14 |
| 0.50-inch pipe | 230 | 23 |
| 0.62-inch pipe | 330 | 32 |
| Bolted compressor fitting | 250 | 25 |
| Bolted condenser fitting | 130 | 13 |
| Bolted receiver fitting | 55 | 5 |

Manifold gauge set SST **07710-58011** for evacuating/charging, ohmmeter and voltmeter for electrical diagnosis.

[French and English by region](../translation/p0525.md)

<a id="p526"></a> **[PDF p.526](../page-images/p0526.png)** · CL-11

### Troubleshooting — no cooling, intermittent cooling, or cooling at speed only

**No cool air, blower inoperative:** replace blown GAUGE fuse, fusible link or HEATER fuse and check for short circuits ([CL-4](14-air-conditioning.md#p519)–8). Check circuit breaker and wiring/grounds ([CL-4](14-air-conditioning.md#p519)–8). Test heater relay, blower motor, resistor and control switch ([EC-67](12-body-electrical.md#p377)). Repair as required.

**Clutch does not engage:** check the 30 A CDS fusible link and A/C fuse for shorts ([CL-4](14-air-conditioning.md#p519)–8), clutch relay ([CL-27](14-air-conditioning.md#p540)), clutch ([CL-16](14-air-conditioning.md#p531)), A/C switch ([CL-25](14-air-conditioning.md#p538)), thermistor ([CL-28](14-air-conditioning.md#p541)), amplifier ([CL-27](14-air-conditioning.md#p540)–31), compressor speed sensor with power steering ([CL-16](14-air-conditioning.md#p531)), compressor temperature sensor on 2E and 4A-GE ([CL-16](14-air-conditioning.md#p531)), pressure switch ([CL-27](14-air-conditioning.md#p540)), wiring/ground ([CL-4](14-air-conditioning.md#p519)–8), and loss of refrigerant pressure ([CL-12](14-air-conditioning.md#p527), 14).

**Compressor not turning normally:** adjust/replace loose or broken drive belt ([CL-13](14-air-conditioning.md#p528)), replace defective compressor ([CL-17](14b-compressor.md#p573)). Also check expansion valve ([CL-21](14-air-conditioning.md#p534)), leak-test system ([CL-15](14-air-conditioning.md#p530)) and check receiver for failed fusible plug or clogged screen ([CL-19](14-air-conditioning.md#p532)).

**Intermittent cooling:** inspect clutch slip ([CL-16](14-air-conditioning.md#p531)), expansion valve ([CL-21](14-air-conditioning.md#p534)), excessive moisture (evacuate and recharge, [CL-15](14-air-conditioning.md#p530)), speed sensor with power steering ([CL-16](14-air-conditioning.md#p531)), amplifier ([CL-29](14-air-conditioning.md#p542)–31) and wiring ([CL-4](14-air-conditioning.md#p519)–8).

**Cooling only at high speed:** inspect dirty condenser ([CL-20](14-air-conditioning.md#p533)), slipping belt ([CL-13](14-air-conditioning.md#p528)), compressor ([CL-16](14-air-conditioning.md#p531)), under/overcharge ([CL-12](14-air-conditioning.md#p527), 14), air in system (evacuate and recharge, [CL-15](14-air-conditioning.md#p530)). FL means fusible link.

[French and English by region](../translation/p0526.md)

<a id="p527"></a> **[PDF p.527](../page-images/p0527.png)** · CL-12

### Troubleshooting — insufficient cooling or airflow

**Insufficient cooling:** check condenser for dirt ([CL-20](14-air-conditioning.md#p533)), belt slip ([CL-13](14-air-conditioning.md#p528)), magnetic clutch and compressor ([CL-16](14-air-conditioning.md#p531)), expansion valve ([CL-21](14-air-conditioning.md#p534)), thermistor ([CL-28](14-air-conditioning.md#p541)), amplifier ([CL-29](14-air-conditioning.md#p542)–31), incorrect refrigerant quantity ([CL-12](14-air-conditioning.md#p527), 14), air or excess compressor oil in circuit (evacuate and recharge, [CL-15](14-air-conditioning.md#p530)), receiver obstruction ([CL-19](14-air-conditioning.md#p532)), and water valve control cable adjustment ([EC-66](12-body-electrical.md#p376)).

**Weak cold airflow:** clean dirty/frozen evaporator fins and filters ([CL-23](14-air-conditioning.md#p536)). Repair air leaks from cooling unit or duct and remove inlet restrictions. Replace faulty blower motor ([EC-67](12-body-electrical.md#p377)) and test amplifier ([CL-29](14-air-conditioning.md#p542)–31).

**Flashing A/C switch lamp:** check or replace slipping drive belt ([CL-13](14-air-conditioning.md#p528)), check compressor speed sensor on power-steering versions ([CL-16](14-air-conditioning.md#p531)), and check amplifier ([CL-29](14-air-conditioning.md#p542)–31). FL means fusible link. For manifold gauge diagnosis refer to Toyota A/C Fundamentals and Repair manual, publication **36950E**.

[French and English by region](../translation/p0527.md)

<a id="p528"></a> **[PDF p.528](../page-images/p0528.png)** · CL-13

### A/C on-vehicle inspection

Check condenser fins for damage or blockage. Wash dirty fins with pressurized water without damaging them. Confirm belt ribs seat in the pulley grooves. Check belt deflection at the positions illustrated under **10 kg (98 N)** load.

| Engine / equipment | New belt, mm | Used belt, mm |
|---|---:|---:|
| 4A-F | 6.0–7.0 | 8.5–9.5 |
| 4A-GE | 6.0–7.0 | 9.0–11.0 |
| 2E, power steering | 7.5–8.5 | 11.0–12.5 |
| 2E, without power steering | 5.0–6.0 | 7.0–8.5 |
| 1C, power steering | 11.0–14.0 | 15.0–18.0 |
| 1C, without power steering | 5.0–6.0 | 7.0–8.0 |

Reference tension using SST **09216-00020 and 09216-00030**: 4A-F/1C **55–65 kg new, 25–40 kg used**. 4A-GE/2E **70–80 kg new, 30–45 kg used**. A new belt has run less than 5 minutes, a used belt more than 5 minutes. Check seating again. PS/DA = power steering, I/P/PI = idler, C/S/Vil. = crankshaft.

Start the engine and turn A/C on. Check at every blower setting. If the clutch fails to engage, inspect the A/C fuse. Idle must rise when the clutch engages: **4A-GE, 4A-F, 2E: 950 ± 50 rpm. 1C: 800 ± 50 rpm.** Check condenser fan operation and charge at sight glass ([CL-14](14-air-conditioning.md#p529)). If cooling is poor or charge low, check all components with a leak detector ([CL-15](14-air-conditioning.md#p530)).

[French and English by region](../translation/p0528.md)

<a id="p529"></a> **[PDF p.529](../page-images/p0529.png)** · CL-14

### Sight-glass charge check and manifold installation

Run engine at about **2,000 rpm**, A/C at maximum cooling for several minutes. Observe receiver sight glass.

| Observation | Interpretation / action |
|---|---|
| 1. Bubbles visible | Insufficient refrigerant. Check for leaks with a gas detector. |
| 2. No bubbles | Check items 3 and 4 to distinguish empty, adequate or excessive charge. |
| 3. No temperature difference at compressor inlet/outlet | Empty or almost empty. Evacuate, charge and leak-test. |
| 4. Clear difference between inlet and outlet temperatures | Adequate or excessive. See items 5 and 6. |
| 5. Glass remains clear immediately after switch-off | Excess. Restore specified charge. |
| 6. Refrigerant foams then clears after switch-off | Adequate charge. |

Close both manifold hand valves. Connect low-pressure hose to low-side service port and high-pressure hose to high-side service port. Hand-tighten hose nuts. Do not oil the connecting seats with compressor oil.

[French and English by region](../translation/p0529.md)

<a id="p530"></a> **[PDF p.530](../page-images/p0530.png)** · CL-15

### Refrigeration system evacuation and charging

For evacuation and charging procedure refer to Toyota A/C Fundamentals and Repair manual, publication **36950E**. The specified R-12 charge for an empty system charged as liquid is **600–750 g**. For an empty or partially charged system charged as vapor, the specified charge is also **600–750 g**.

[French and English by region](../translation/p0530.md)

<a id="p531"></a> **[PDF p.531](../page-images/p0531.png)** · CL-16

Continue the procedure at [CL-17](14b-compressor.md#p573).

### On-vehicle compressor and clutch checks

Attach manifold gauges ([CL-14](14-air-conditioning.md#p529)), run the engine at idle and check: high-side pressure must not be below normal and low-side pressure must not be above normal. Check for metallic noise and shaft seal leaks. Repair compressor if faulty.

Check clutch pressure plate and rotor for oil, and bearings for noise or grease leakage. Stator coil resistance from clutch lead to ground: **3.4–3.8 Ω at 20 °C**. Replace coil if out of specification. Connect battery positive to terminal 1. Clutch must engage. Replace coil if it does not. **Do not short the positive lead to the vehicle.**

4A-GE, 2E and 1C with power steering: speed sensor A–B **200–260 Ω at 20 °C**. Replace if out of range. 4A-GE/2E: check continuity C–D at compressor temperature sensor. Replace if absent. The switching diagram shows opening on heating at **180 °C** and reclosing on cooling at **120 °C**. Continue at [CL-17](14b-compressor.md#p573) and [CL-18](14b-compressor.md#p574), physically at PDF 573–574.

[French and English by region](../translation/p0531.md)

<a id="p532"></a> **[PDF p.532](../page-images/p0532.png)** · CL-19

The preceding page is [CL-18](14b-compressor.md#p574).

### Compressor installation and receiver/drier service

Fit compressor mounting bolts, **250 cm·kg (25 N·m)**. Fit belt in pulley grooves, tension with adjuster bolts and verify tension and seating ([CL-13](14-air-conditioning.md#p528)). Connect both discharge and suction hoses to service fittings, **250 cm·kg (25 N·m)** each. Reconnect leads and negative battery cable, evacuate and charge ([CL-15](14-air-conditioning.md#p530)).

Leak-test receiver sight glass, fusible plug and fittings with gas detector. Repair as necessary. Recover refrigerant ([CL-15](14-air-conditioning.md#p530)), disconnect both liquid lines and immediately cap all ports against moisture. Remove receiver from bracket. Install on bracket, retaining protective caps until ready to connect. Reconnect both lines, **55 cm·kg (5 N·m)**. If replacing receiver add **20 cc** compressor oil: **DENSO OIL 7 for 4A-GE/2E**, **DENSO OIL 6 or SUNISO 5SG for 4A-F/1C**. Evacuate, charge and test ([CL-15](14-air-conditioning.md#p530)).

[French and English by region](../translation/p0532.md)

<a id="p533"></a> **[PDF p.533](../page-images/p0533.png)** · CL-20

### Condenser

Inspect fins for damage and blockage. Wash dirt away with pressurized water and dry with compressed air, protecting fins. Straighten bent fins with screwdriver or pliers. Check fittings for leaks and repair as required.

Recover refrigerant ([CL-15](14-air-conditioning.md#p530)). Remove radiator grille, hood latch and center brace, condenser fan motor, horn, bumper and (4A-GE only) oil cooler. **Do not disconnect the oil cooler hoses.** Disconnect liquid line and discharge hose and immediately cap ports against moisture. Remove two bolts and condenser.

Seat rubber stops in brackets and fit condenser with two bolts. Connect liquid line **140 cm·kg (14 N·m)** and discharge hose **250 cm·kg (25 N·m)**. Reinstall all parts listed above. If replacing the condenser add **40–50 cc** compressor oil: DENSO OIL 7 (4A-GE/2E), DENSO OIL 6 or SUNISO 5SG (4A-F/1C). Evacuate, charge and test ([CL-15](14-air-conditioning.md#p530)).

[French and English by region](../translation/p0533.md)

<a id="p534"></a> **[PDF p.534](../page-images/p0534.png)** · CL-21

### Cooling unit and expansion valve

Check refrigerant charge, connect manifold ([CL-14](14-air-conditioning.md#p529)) and run engine at **2,000 rpm for at least 5 minutes**. A clogged expansion valve causes low-side pressure to fall to **0 kg/cm² (0 kPa)**.

To remove the cooling unit, disconnect battery negative, recover refrigerant ([CL-15](14-air-conditioning.md#p530)), disconnect suction line from unit outlet and liquid line from inlet. Immediately cap openings against moisture. Remove insulating grommets from outlet and inlet, remove glove box, disconnect wiring connectors and remove three nuts, four screws and cooling unit.

[French and English by region](../translation/p0534.md)

<a id="p535"></a> **[PDF p.535](../page-images/p0535.png)** · CL-22

### Cooling unit disassembly

Disconnect the electrical connectors and remove the harness. Remove three retaining clips and five screws from the illustrated case. French [CL-22](14-air-conditioning.md#p535) prints four clips. Separate upper case, remove thermistor and its holder, then lower case. Drawing identifies amplifier, evaporator and drain tube. Disconnect liquid line from expansion valve inlet. Remove the insulation and thermostatic sensing tube from the evaporator suction line. Remove expansion valve.

The matching five-screw cooling unit has three retaining clips. English AC-22 step 1(c) removes three and AC-23 step (h) installs three. French CL-22 alone says four. [Toyota RM062E AC-22](https://fcache1.pakwheels.com/original/4X/d/c/d/dcd94ecddf0a4631ff0a1cbefb7d6f25a2d28ca1.jpg) · [Toyota RM062E AC-23](https://fcache1.pakwheels.com/original/4X/0/5/6/056023790f4ce9ece9b0f3d9064adb6304dfdb69.jpg)

[French and English by region](../translation/p0535.md)

<a id="p536"></a> **[PDF p.536](../page-images/p0536.png)** · CL-23

### Evaporator and cooling unit installation

Inspect evaporator fins for damage and blockage. Use compressed air to clean. **Never spray water onto the fins.** Inspect unions for cracks or nicks and repair as required.

Fit expansion valve to evaporator inlet, correctly seating O-rings, **230 cm·kg (23 N·m)**. Fit thermostatic tube and holder to suction line. Connect liquid line to valve fitting, **140 cm·kg (14 N·m)**. Install lower case, thermistor, upper case, five screws, three retaining clips, harness and connectors. French [CL-22](14-air-conditioning.md#p535) prints four at removal. Both matching English pages specify three.

Install unit with three nuts and four bolts. Reconnect wiring, fit glove box and brace, and install inlet/outlet grommets. Fit liquid line to inlet, **140 cm·kg (14 N·m)**, and suction hose to outlet, **330 cm·kg (32 N·m)**. If replacing evaporator, add compressor oil to compressor. [CL-23](14-air-conditioning.md#p536) gives no evaporator oil quantity. The 40–50 cc on [CL-20](14-air-conditioning.md#p533) applies to condenser replacement. Toyota’s AW11 oil figure on PDF 975 is for its own cooling unit. Reconnect battery negative, evacuate, charge and test ([CL-15](14-air-conditioning.md#p530)).



> **Source discrepancy.** Neither RM062E AC-23 nor RM062K CL-23 specifies the evaporator-replacement oil amount for this five-screw case and refrigerant circuit. Confirm the exact evaporator and compressor application before using a figure from a different system.


For this five-screw case, AC-22 and AC-23 both specify three clips. The English AC-23 installation step 7, like French CL-23, omits the oil quantity. A separate Corolla factory AC-34 lists 40–50 cc after evaporator replacement for its 4A-GE/4A-FE systems, but its case uses four screws and four clips. The oil amount for the RM062K configuration is still unverified. [Toyota RM062E AC-22](https://fcache1.pakwheels.com/original/4X/d/c/d/dcd94ecddf0a4631ff0a1cbefb7d6f25a2d28ca1.jpg) · [Toyota RM062E AC-23](https://fcache1.pakwheels.com/original/4X/0/5/6/056023790f4ce9ece9b0f3d9064adb6304dfdb69.jpg) · [Corolla factory AC-33](https://jdmfsm.info/Auto/Japan/Toyota/Corolla/E90%20Corolla%20%281987-1992%29/1987-1992%20Corolla%20All-Trac%20Service%20Manual/1987-1992%20Corolla%20All-Trac%20Service%20Manual.pdf#page=83) · [Corolla factory AC-34](https://jdmfsm.info/Auto/Japan/Toyota/Corolla/E90%20Corolla%20%281987-1992%29/1987-1992%20Corolla%20All-Trac%20Service%20Manual/1987-1992%20Corolla%20All-Trac%20Service%20Manual.pdf#page=84)

[Source discrepancy · read before using the affected entry](10-needs-review.md#p536)

[French and English by region](../translation/p0536.md)

<a id="p537"></a> **[PDF p.537](../page-images/p0537.png)** · CL-24

### Refrigerant lines

Check hoses and pipes for leakage with gas detector. Replace faulty parts. Check hose/pipe clamp security and tighten or replace as required. To replace lines, recover refrigerant ([CL-15](14-air-conditioning.md#p530)), replace damaged hoses and pipes and immediately cap open fittings to keep moisture out. Torque O-ring and bolted joints per [CL-10](14-air-conditioning.md#p525). Evacuate, recharge and test operation ([CL-15](14-air-conditioning.md#p530)).

[French and English by region](../translation/p0537.md)

<a id="p538"></a> **[PDF p.538](../page-images/p0538.png)** · CL-25

### A/C switch and condenser fan motor

Disconnect battery negative, remove center panel and switch. Check switch terminals with ohmmeter. With heater and ECONO, printed table shows ECONO joins 5/3/2, A/C joins 5/6/2 through the indicated path; follow diode symbols and check 1–4 as drawn. With heater, without ECONO, A/C joins 5/6/2, including the marked component. OFF leaves switch contacts open. The 1–4 lamp/diode path is shown independently. Replace faulty switch. The variable control graph falls from approximately 3 kΩ at OFF to 0 at MAX COOL. This two-wire resistance test is for the heaterless version. The text prints “with heater”, but the graph labels the heaterless model and [CL-4](14-air-conditioning.md#p519) and [CL-8](14-air-conditioning.md#p523) identify its two-wire variable resistor. [CL-5](14-air-conditioning.md#p520) shows the heater-equipped switch circuit separately. Reinstall switch and center panel, reconnect battery. Installation step (b) prints “remove center panel.”

Disconnect two-pin condenser fan plug. Use test leads to apply battery voltage as shown. Check smooth rotation and **6.7 ± 0.7 A** current. Replace a faulty motor.

[French and English by region](../translation/p0538.md)

<a id="p539"></a> **[PDF p.539](../page-images/p0539.png)** · CL-26

### Two-speed cooling fan operation

| A/C switch | Magnetic clutch | Coolant / refrigerant condition in CL-26 overview (engine switch test on CL-27) | Fan |
|---|---|---|---|
| OFF or ON | OFF | 90 °C or below | Stopped |
| OFF or ON | OFF | 90 °C or above | High |
| ON | ON | 90 °C or below | Low |
| ON | ON | 90 °C or above, or refrigerant pressure about 15.5 kg/cm² (1,520 kPa) or higher | High |

The original uses 90 °C at both boundaries. The example circuit shows A/C and clutch ON, coolant at or below 90 °C, fan at low speed. Figure labels IGN 10 A, ALT 80 A, engine main relay, RDI FAN 30 A and CDS FAN 30 A fusible links, condenser/radiator fan motors, radiator fan relay, A/C fan relays Nos. 2/3, high-pressure and coolant switches, and compressor.

Use the engine-specific switch chart on [CL-27](14-air-conditioning.md#p540) for a temperature test. On heating the switch opens near 90 °C for 4A-GE, 4A-F and 1C, or near 85 °C for 2E. On cooling it closes near 83 °C or 78 °C respectively. Between switching points the state depends on whether the switch has heated or cooled. [CL-26](14-air-conditioning.md#p539) therefore supplies no separate pass/fail condition at exactly 90 °C.

The English fan chart repeats the overlapping 90 °C boundary. Its adjoining switch table specifies separate heating and cooling thresholds by engine. [Toyota RM062E AC-26](https://fcache1.pakwheels.com/original/4X/9/3/3/933a88448620facc41ee0a62067e058322a5ec7c.jpg) · [Toyota RM062E AC-27](https://fcache1.pakwheels.com/original/4X/1/0/d/10d0142926e9dd0926ade20cc1d1c5f2e93e382a.jpg)

[French and English by region](../translation/p0539.md)

<a id="p540"></a> **[PDF p.540](../page-images/p0540.png)** · CL-27

### Pressure and coolant switches, clutch and fan relays

Disconnect pressure switch connector. Fit manifold hoses, observe gauges and check switch terminal continuity against the arrows in the chart. Dual pressure switch opens on falling pressure at **2.1 kg/cm² (206 kPa)**, closes on rising pressure at **2.35 (230)**, opens on rising pressure at **27 (2,648)** and recloses on falling pressure at **21 (2,059)**. For the separate high-pressure switch the printed graph gives **2.5 kg/cm² (245 kPa)** on its upper line and **15.5 kg/cm² (1,520 kPa)** on its lower line. The Corolla graph shows the separate fan switch opening at the higher pressure and returning to continuity at the lower point. [CL-26](14-air-conditioning.md#p539) corroborates the high-speed command near 15.5 kg/cm². Toyota’s MR2 AW11 Air Conditioning page (PDF 972) gives a different return point and contact-state convention. No matching switch part number is established. Reconnect after testing; do not condemn a Corolla switch from the disputed reset point.

Coolant switch: on heating, continuity breaks at B; on cooling, continuity returns at A. 4A-GE, 4A-F and 1C: A approx. **83 °C**, B approx. **90 °C**. 2E: A approx. **78 °C**, B approx. **85 °C**. Replace if incorrect. Four-terminal bench figure (headed “clutch relay / A/C fan relay No. 2”): match the relay terminal markings and diagram before testing. On [CL-4](14-air-conditioning.md#p519)/5, the corresponding four-terminal fan symbol is labeled No. 3. Check coil continuity 1–3. With battery voltage between 1 and 3, contacts 2–4 must close. Replace faulty relay.



> **Source discrepancy.** English RM062E AC-27 and French CL-27 give a 2.5 kg/cm² return point. Another Corolla factory chart gives 12.5 kg/cm². The switch part number and variant-specific calibration remain unverified.


The exact English chart also prints 2.5 kg/cm² (245 kPa) on the return branch and 15.5 kg/cm² (1,520 kPa) on opening. A separate Corolla factory AC-30, with the same illustration references AC1331/AC1332, instead gives 12.5 kg/cm² (1,226 kPa) on return. Its drawn contact states and 15.5 opening point agree. No switch part number in these charts establishes identical calibration. [Toyota RM062E AC-27](https://fcache1.pakwheels.com/original/4X/1/0/d/10d0142926e9dd0926ade20cc1d1c5f2e93e382a.jpg) · [Corolla factory AC-30](https://jdmfsm.info/Auto/Japan/Toyota/Corolla/E90%20Corolla%20%281987-1992%29/1987-1992%20Corolla%20All-Trac%20Service%20Manual/1987-1992%20Corolla%20All-Trac%20Service%20Manual.pdf#page=80)

**Fan switch part-number check.** The North American AE92 4A-GE GT-S parts list assigns position No. 2 to 88645-12030 from August 1987 to December 1988, then to 88645-16050. European fitment data lists 88645-12030 for the 4A-F AE92L-AGMDUW hatch through December 1988. The MT0390 cross-reference identifies 88645-12030 as a normally closed condenser-fan switch. Gamela rates its 88645-12030 replacement at 15.2 kg/cm² opening and 12.3 closing. These aftermarket ratings support checking a suspected 2.5 reading; they are not Toyota acceptance limits. Neither factory chart specifies the installed switch number or its production interval. Confirm the fitted part before applying a limit. [US AE92 parts catalogue](https://www.megazip.net/zapchasti-dlya-avtomobilej/toyota/corolla-38234/ae92-54042/ae92l-acmvfa-915613/heating-air-conditioning-cooler-piping-17798589) · [European application list](https://www.partsnext.com/toyota/88645-12030-switch-pressure-no.1/) · [Fan-switch function](https://donbrownbusparts.com/products/radiator-condenser-fan-pressure-switch-mt0390) · [Replacement switch data](https://www.gamela.com.tw/product/66618/Pressure-Switch-for-Toyota-OEM-88645-12030)

[Source discrepancy · read before using the affected entry](10-needs-review.md#p540)

[French and English by region](../translation/p0540.md)

<a id="p541"></a> **[PDF p.541](../page-images/p0541.png)** · CL-28

### Fan relay No. 3 and thermistor

Five-terminal relay, labeled No. 3 in this bench-test drawing. [CL-4](14-air-conditioning.md#p519)/5 label the five-terminal changeover relay No. 2. Verify the installed relay against its terminal markings and contact diagram before applying the bench test. Unenergized: continuity 2–3, and diode path from 4 to 5 as shown. Apply battery positive to 4 and negative to 5; check continuity 1–3. Replace if incorrect.

Disconnect negative battery cable and remove glove box. Measure thermistor across its two-pin plug: **1,500 Ω at 25 °C**. Replace if incorrect. For a bench test remove/disassemble cooling unit ([CL-21](14-air-conditioning.md#p534)) and remove thermistor from evaporator. Immerse in cold water as shown (over 10 cm). Vary water temperature, measure resistance at connector and record water temperature simultaneously. Compare each point with the shaded band of the factory graph, **−1 to 5 °C**. Replace if outside the band. Install on evaporator and reassemble/install cooling unit.

Factory cold-bath chart ordinates: 3,500, 4,000, 4,500, 5,000 and 5,500 Ω. Bottom scales show −1 to 5 °C, and 30 to 40 °F in 2 °F increments. Compare against the sloping band at the actual measured temperature.



> **Source discrepancy.** CL-28 labels this five-terminal fan relay No. 3. CL-4/5 identify the five-terminal relay as No. 2. The bench test requires a matching relay and pin layout.


The English RM062E diagram and bench pages reproduce the same numbering conflict. AC-26 identifies the five-contact changeover relay as No. 2. AC-27 labels the four-contact bench figure No. 2 and AC-28 labels the five-contact bench figure No. 3. A separate Corolla factory AC-29/30 uses No. 2 for the five-contact relay, but its coil terminals are 6 and 2; the RM062E AC-28 drawing uses 4 and 5. Identify the installed part and pin markings before applying a test. [Toyota RM062E AC-26](https://fcache1.pakwheels.com/original/4X/9/3/3/933a88448620facc41ee0a62067e058322a5ec7c.jpg) · [Toyota RM062E AC-27](https://fcache1.pakwheels.com/original/4X/1/0/d/10d0142926e9dd0926ade20cc1d1c5f2e93e382a.jpg) · [Toyota RM062E AC-28](https://fcache1.pakwheels.com/original/4X/5/8/8/588d8dc6f843e5e0c3036ef1cd4a02d48c3355a9.jpg) · [Corolla factory AC-29](https://jdmfsm.info/Auto/Japan/Toyota/Corolla/E90%20Corolla%20%281987-1992%29/1987-1992%20Corolla%20All-Trac%20Service%20Manual/1987-1992%20Corolla%20All-Trac%20Service%20Manual.pdf#page=79) · [Corolla factory AC-30](https://jdmfsm.info/Auto/Japan/Toyota/Corolla/E90%20Corolla%20%281987-1992%29/1987-1992%20Corolla%20All-Trac%20Service%20Manual/1987-1992%20Corolla%20All-Trac%20Service%20Manual.pdf#page=80)

[Source discrepancy · read before using the affected entry](10-needs-review.md#p541)

[French and English by region](../translation/p0541.md)

<a id="p542"></a> **[PDF p.542](../page-images/p0542.png)** · CL-29

### A/C amplifier — 4A-GE and 2E with power steering

Disconnect amplifier, test the **harness-side** connector shown. Baseline: ignition ON, temperature MAX COOL, blower HI. “Battery” below means battery voltage. Check these terminals to ground unless two pins are specified.

| Pin(s) | Condition | Expected |
|---|---|---|
| 13, 8; also 15 on 4A-GE | Baseline | Continuity |
| 1 with heater | A/C ON / OFF | Battery / no voltage |
| 1 without heater | Baseline / A/C control OFF | Battery / no voltage |
| 18, LHD with heater | A/C ON / OFF | Battery / no voltage |
| 18 and 9, RHD with heater | A/C and ECONO ON / both OFF | Battery / no voltage |
| 4 | Baseline / ignition OFF | Battery / no voltage |
| 3, 5; also 12 on 4A-GE | Baseline / blower OFF | Battery / no voltage |
| 10 | Engine running / stopped | About 10–14 V / no voltage |
| 2–14 | Resistance | About 1.7 kΩ at 25 °C |
| 17–14 | Resistance | About 250 Ω |

If all harness circuit checks are normal, replace the amplifier.

[French and English by region](../translation/p0542.md)

<a id="p543"></a> **[PDF p.543](../page-images/p0543.png)** · CL-30

### A/C amplifier — 4A-F, 4A-GE without power steering, 2E without power steering

Use the illustrated harness-side connector. Baseline per [CL-29](14-air-conditioning.md#p542): ignition ON, MAX COOL, blower HI. Unless a pair is specified, measure pin to ground.

| Pin(s) | Condition | Expected |
|---|---|---|
| 10, also 7 on 4A-GE | Baseline | Continuity |
| 4 with heater | A/C ON / OFF | Battery voltage / none |
| 4 without heater | Baseline / A/C control OFF | Battery voltage / none |
| 12, RHD with heater | A/C and ECONO ON / both OFF | Battery voltage / none |
| 2 | Baseline / ignition OFF | Battery voltage / none |
| 3 and 5, also 1 on 4A-GE | Baseline / blower OFF | Battery voltage / none |
| 14 | Engine running / stopped | About 10–14 V / none |
| 6–11 | Resistance | About 1.7 kΩ at 25 °C |

Replace the amplifier if harness readings are correct.

[French and English by region](../translation/p0543.md)

<a id="p544"></a> **[PDF p.544](../page-images/p0544.png)** · CL-31

### A/C amplifier — 1C diesel

Baseline per [CL-29](14-air-conditioning.md#p542): ignition ON, MAX COOL and blower HI. Unless paired, terminals are measured to ground. “Battery” means battery voltage.

| With power steering | Condition | Expected |
|---|---|---|
| 10, 11; also 13–14 | Baseline | Continuity |
| 2 | Baseline / ignition OFF | Battery / none |
| 6, with or without heater | Baseline / A/C switch or control OFF | Battery / none |
| 9 with heater | Baseline / A/C OFF | Battery / none |
| 3 and 4 | Baseline / blower OFF | Battery / none |
| 12 | Engine running / stopped | About 10–14 V / none |
| 11–13 | Resistance | About 1.7 kΩ at 25 °C |
| 8–11 | Resistance | About 250 Ω |

| Without power steering | Condition | Expected |
|---|---|---|
| 10 | Baseline | Continuity |
| 2 | Baseline / ignition OFF | Battery / none |
| 6, with or without heater | Baseline / A/C switch or control OFF | Battery / none |
| 3 and 4 | Baseline / blower OFF | Battery / none |
| 8 | Engine running / stopped | Battery / none |
| 11–14 | Resistance | About 1.7 kΩ at 25 °C |

For either version replace amplifier if the harness readings are correct.

[French and English by region](../translation/p0544.md)

<a id="p545"></a> **[PDF p.545](../page-images/p0545.png)** · CL-32

### Vacuum switching valve

Remove valve (location [CL-9](14-air-conditioning.md#p524)). Connect valve terminals to battery as shown. Blow into port A. With valve energized, air must exit B and must not exit filter C. Disconnect battery and blow into A again: air must exit filter C and must not exit B. Replace if incorrect. Check for a short: neither terminal should have continuity to the valve body. Repair or replace if shorted. Check coil for an open circuit: **37–44 Ω at 20 °C** across the terminals. Replace if outside specification.

[French and English by region](../translation/p0545.md)
