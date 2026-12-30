# Automatic transaxle and front final drive

[Contents](00-index.md) · [Review notes](10-needs-review.md)

Source: Toyota RM062K, French European edition, May 1987. English tables retain printed units. Decimal commas or points follow the transcription on each page. Each page links to its original scan.

<a id="p106"></a> **[PDF p.106](../page-images/p0106.png)** · BA-1

### Automatic transaxle and differential — contents

| Subject | Printed page |
|---|---|
| Description | BA-2 |
| Troubleshooting, general notes | BA-5 |
| General troubleshooting chart | BA-6 |
| Preliminary checks | BA-8 |
| Stall test | BA-10 |
| Time lag test | BA-11 |
| Hydraulic test | BA-12 |
| Road test | BA-14 |
| Automatic shift schedules | BA-17 |
| Operating elements by gear | BA-18 |
| On-vehicle repair, valve body | BA-19 |
| Throttle cable | BA-23 |
| Governor | BA-25 |
| Speedometer driven gear | BA-26 |
| Transaxle removal and installation | BA-27 |
| Torque converter and drive plate | BA-29 |
| Oil pump | BA-30 |

[French and English by region](../translation/p0106.md)

<a id="p107"></a> **[PDF p.107](../page-images/p0107.png)** · BA-2

### A131L and A132L automatic transaxles — torque converter

Both are three-speed automatic transaxles with a lockup clutch for transverse engines. The assembly comprises a transmission and differential. The transmission has a torque converter, planetary gearset and hydraulic control unit.

The ATF-filled converter has an engine-driven pump impeller, turbine and lockup clutch connected to the transmission input shaft, and stator carried on its shaft through a one-way clutch. The impeller circulates ATF against the turbine to drive the input shaft. Return flow from the turbine would oppose impeller rotation. The stator redirects it to assist the impeller, multiplying torque. If the stator one-way clutch fails to hold, the stator turns with the flow, fluid is no longer redirected and torque multiplication is lost. The printed note then says “no acceleration failure occurs,” which conflicts with the loss of torque multiplication and with the stall diagnosis on [BA-10](05-automatic-transaxle.md#p115). Hydraulic pressure applies the lockup clutch against the front cover so engine rotation is transmitted mechanically to the input shaft.

**External source check.** A stator that freewheels during torque multiplication can cause **poor acceleration from a stop**. BA-2 correctly describes the loss of multiplication, but its last clause denies an acceleration symptom. Toyota training identifies poor acceleration with a slipping stator; the A132L factory diagnostic chart also lists the converter under poor acceleration. This corrects the symptom wording only. [Toyota automatic transmission training, torque converter](https://gt4.mwp.id.au/Toyota%20Manuals/Mechanics%20Training/Toyota%20-%20Automatic%20Transmissions%20-%2002%20Torque%20Converter.pdf#page=11) · [Toyota RM440U, A132L diagnostic chart AX-11](https://trull.org/~alex/pubmirror/toyota.aitnet.org/Toyota/Tercel_Paseo/1996_Tercel_Repair_Manual.pdf#page=764).

[French and English by region](../translation/p0107.md)

<a id="p108"></a> **[PDF p.108](../page-images/p0108.png)** · BA-3

### Planetary gearset operation

Two planetary gearsets receive power through two clutches. Three brakes and two one-way clutches hold the planet carriers and sun gear as required. Converter torque reaches the gearset through the input shaft and clutch. Holding the appropriate carrier or sun gear changes the gear ratio. Each shift changes the combination of clutches and brakes applied. Hydraulic pressure operates the elements. Throttle opening and vehicle speed determine the automatically selected ratio.

The six diagrams show power flow in first in D or 2, second in range 2, first in L, second in D, third in D, and reverse in R. The clutch/brake application chart is on [BA-18](05-automatic-transaxle.md#p123).

[French and English by region](../translation/p0108.md)

<a id="p109"></a> **[PDF p.109](../page-images/p0109.png)** · BA-4

### Hydraulic control system

The engine-driven oil pump supplies pressure, the valve body regulates it and routes fluid through selected passages, and the governor produces pressure in proportion to road speed. Regulated pump pressure is **line pressure**. It supplies the throttle and governor circuits and applies the planetary clutches and brakes. Throttle pressure rises with accelerator opening; governor pressure rises with road speed. The balance between these pressures moves the shift valves, directing fluid to the required elements.

**2–3 shift valve example:** at low speed, governor pressure is low. Throttle pressure and spring force hold the valve down, closing the line-pressure passage to the direct clutch, and second gear remains engaged. As speed rises, governor pressure overcomes throttle pressure and spring force, lifting the valve and admitting line pressure to the direct clutch for third gear.

[French and English by region](../translation/p0109.md)

<a id="p110"></a> **[PDF p.110](../page-images/p0110.png)** · BA-5

### Troubleshooting sequence

First distinguish an engine problem from an internal transmission fault. Start with the simplest checks.

1. Preliminary checks ([BA-8](05-automatic-transaxle.md#p113)): tire pressures, idle speed, fluid level and condition, throttle cable marks, shift linkage and neutral start switch.
2. Stall test ([BA-10](05-automatic-transaxle.md#p115)): engine and torque converter performance.
3. Time lag test ([BA-11](05-automatic-transaxle.md#p116)): wear in clutch, brake and transmission elements.
4. Hydraulic test ([BA-12](05-automatic-transaxle.md#p117)): measure line pressure to check the hydraulic circuit.
5. Road test ([BA-14](05-automatic-transaxle.md#p119)): establish whether the transmission causes the symptom. Noise and vibration can originate in the compressor, engine, axle shafts, tires or other components.

[French and English by region](../translation/p0110.md)

<a id="p111"></a> **[PDF p.111](../page-images/p0111.png)** · BA-6

### General troubleshooting chart

| Symptom | Cause and action |
|---|---|
| Fluid discolored or smells burnt | Contamination: replace fluid (printed BA-5; service procedure BA-8). Failed converter: replace (BA-29). Internal failure: dismantle and inspect. |
| No movement in forward or reverse range | Adjust selector cable (BA-9). Check valve body/primary regulator. Dismantle and inspect transmission if internally faulty. |
| No movement in any range | Inspect parking pawl and valve body/primary regulator. Replace failed converter (BA-29). For a broken converter drive plate, replace the damaged plate. BA-6 repeats “replace converter” on this row, but its own reference, BA-29 step 2, identifies the drive plate as the replacement part. BA-29 steps 1 and 3 give separate criteria for replacing the converter. Clean obstructed oil pump pickup strainer. Dismantle/inspect internally as needed. |
| Abnormal selector position | Adjust selector cable (BA-9). Inspect manual valve/lever and valve body. Dismantle and inspect transmission if necessary. |
| Harsh engagement into any gear | Adjust throttle cable (BA-9). Inspect valve body/primary regulator and accumulator pistons. Dismantle and inspect if necessary. |
| Delayed 1–2 or 2–3 upshift, or 3–2 downshift followed by return to 3 | Adjust throttle cable (BA-9). Check governor (BA-25) and valve body. |
| Slip on 1–2 or 2–3 upshift, or slip/shudder on acceleration | Adjust selector and throttle cables (BA-9). Inspect valve body. Dismantle and inspect if necessary. |

[French and English by region](../translation/p0111.md)

<a id="p112"></a> **[PDF p.112](../page-images/p0112.png)** · BA-7

### General troubleshooting chart, continued

| Symptom | Checks and remedy |
|---|---|
| Shudder, drag or binding on 1–2 / 2–3 upshifts | Adjust selector cable (BA-9). Inspect valve body. Dismantle/inspect transmission if required. |
| Harsh downshift | Adjust throttle cable (BA-9). Inspect accumulator pistons and valve body. Dismantle/inspect transmission. |
| No coast downshift | Inspect governor (BA-25) and valve body. |
| Early or late coast downshift | Adjust throttle cable (BA-9). Inspect governor (BA-25) and valve body. Dismantle/inspect transmission. |
| No 3–2 or 2–1 kickdown | Adjust throttle cable (BA-9). Inspect governor (BA-25) and valve body. |
| No engine braking in 2 | Inspect valve body and internal transmission. |
| Vehicle not held in P | Adjust selector cable (BA-9). Inspect parking pawl and rod for damage. |

[French and English by region](../translation/p0112.md)

<a id="p113"></a> **[PDF p.113](../page-images/p0113.png)** · BA-8

### Preliminary ATF checks and replacement

Drive until engine and transmission are warm, fluid **70–80 °C**. Park level, apply parking brake, idle engine, select each range from P through L and return to P. Withdraw dipstick, wipe, reseat fully, withdraw and read HOT range. Add fluid if low. **Do not overfill.** Use **ATF DEXRON II**. Replace fluid if black or burnt-smelling.

Remove drain plug with SST **09043-38100**. Drain and reinstall plug securely with SST. Add new ATF through dipstick tube. Total capacity **5.5 L**, drain-and-refill **2.5 L**. Start engine, cycle P through L, return to P and check level at idle. Use COOL marks for preliminary adjustment, then recheck at **70–80 °C** and top up as needed without overfilling.

[French and English by region](../translation/p0113.md)

<a id="p114"></a> **[PDF p.114](../page-images/p0114.png)** · BA-9

### Throttle cable, selector, neutral start switch and idle

Fully depress the accelerator and verify full throttle opening. Adjust accelerator linkage length if necessary. With pedal fully down, loosen cable adjusting nuts and position the housing so clearance from rubber boot end to cable stop (or paint mark) is **0–1 mm**. Tighten nuts and recheck.

Loosen manual lever nut, move lever fully toward vehicle right, then back two detents to neutral. Set selector to N. Hold lever lightly toward R and tighten nut. If the engine starts outside P or N, loosen neutral start switch bolts and select N. Align groove with neutral baseline, hold and tighten **55 cm·kg (5.4 N·m)**. Check idle in N: **2E 850 rpm; 4A-F without power steering 800 rpm, with power steering 900 rpm**.

[French and English by region](../translation/p0114.md)

<a id="p115"></a> **[PDF p.115](../page-images/p0115.png)** · BA-10

### Stall test

Check engine and converter performance by comparing maximum engine speeds in D and R. ATF must be **50–80 °C**. **Do not continue any single stall test for more than 5 seconds.** Chock front and rear wheels, connect tachometer, fully apply parking brake and hold service brake firmly with left foot. Start engine, select D, fully depress accelerator with right foot and read rpm promptly. Repeat in R.

| Engine | Europe | Except Europe |
|---|---:|---:|
| 2E | 2,050 ± 150 rpm | 2,000 ± 150 rpm |
| 4A-F | 2,150 ± 150 rpm | 2,100 ± 150 rpm |

Equally low in both ranges: low engine output or faulty stator one-way clutch. High in D only: low line pressure, slipping forward clutch or faulty No. 2 one-way clutch. High in R only: low line pressure, slipping direct clutch or first/reverse brake. High in D and R: low line pressure or low ATF.

[French and English by region](../translation/p0115.md)

<a id="p116"></a> **[PDF p.116](../page-images/p0116.png)** · BA-11

### Engagement time lag test

At idle measure the delay from range selection to felt engagement to evaluate forward clutch, direct clutch and first/reverse brake. ATF **50–80 °C**. Allow **one minute** between tests. Take **three readings and average**.

Fully apply parking brake, run engine and check idle: 2E **850 rpm**, 4A-F **800 rpm without power steering / 900 rpm with**. Time engagement N→D with a stopwatch: **less than 1.2 s**. Repeat N→R: **less than 1.5 s**. Excess N→D time indicates low line pressure or worn forward clutch. Excess N→R time indicates low line pressure, worn direct clutch or worn first/reverse brake.

[French and English by region](../translation/p0116.md)

<a id="p117"></a> **[PDF p.117](../page-images/p0117.png)** · BA-12

### Hydraulic test — line pressure

Warm ATF to **50–80 °C**. Replace case test plug with pressure gauge SST **09992-00094**. Fully apply parking brake, chock all four wheels, start engine and check idle. Select D, hold brake firmly with left foot and operate accelerator with right foot to measure line pressure at idle and stall. Repeat in R. Observe [BA-10](05-automatic-transaxle.md#p115) stall time limit.

| Range | Idle, kg/cm² (kPa) | Stall, kg/cm² (kPa) |
|---|---|---|
| D | 3.7–4.3 (363–422) | 9.2–10.7 (902–1,049) |
| R | 5.4–7.2 (530–706) | 14.4–16.8 (1,412–1,648) |

If incorrect, recheck throttle cable adjustment and repeat. High throughout: misadjusted cable, faulty throttle valve or regulator valve. Low throughout: same causes or defective oil pump. Low only in D: D-range circuit leak or forward clutch fault. Low only in R: R-range circuit leak, first/reverse brake or direct clutch fault.

[French and English by region](../translation/p0117.md)

<a id="p118"></a> **[PDF p.118](../page-images/p0118.png)** · BA-13

### Hydraulic test — governor pressure

Warm ATF to **50–80 °C**. Replace case test plug with pressure gauge SST **09992-00094**. Release parking brake, start engine, select D and check governor pressure against the stated speedometer drive gear speeds. Abnormal readings indicate incorrect line pressure, a governor circuit leak or defective governor valve.

| Speedometer drive gear | Road speed A131L / 4A-F | Road speed A132L / 2E | Governor pressure, kg/cm² (kPa) |
|---|---:|---:|---|
| 1,000 rpm | 30 km/h | 28 km/h | 0.9–1.7 (88–167) |
| 1,800 rpm | 54 km/h | 51 km/h | 1.4–2.2 (137–216) |
| 3,500 rpm | 105 km/h | 99 km/h | 3.8–4.6 (373–451) |

[French and English by region](../translation/p0118.md)

<a id="p119"></a> **[PDF p.119](../page-images/p0119.png)** · BA-14

### D-range road test

ATF temperature **50–80 °C**. In D, hold full throttle. Check 1–2 and 2–3 upshifts and compare shift speeds with [BA-17](05-automatic-transaxle.md#p122). No 1–2 shift: governor fault or sticking 1–2 valve. No 2–3 shift: sticking 2–3 valve. Incorrect shift point: throttle cable out of adjustment, faulty throttle valve, 1–2 or 2–3 shift valve, or related parts.

Check each upshift for shock and slip. Harsh shock may indicate excessive line pressure, defective accumulator or check ball. Check for noise and vibration in third gear in D. Trace the source carefully, including driveshaft imbalance, differential, tires and torque converter. From third in D, compare 3–1 and 3–2 kickdown speeds with [BA-17](05-automatic-transaxle.md#p122). Incorrect speeds can indicate throttle cable, throttle valve or shift valve faults. Check for abnormal shock or slipping on kickdown.

[French and English by region](../translation/p0119.md)

<a id="p120"></a> **[PDF p.120](../page-images/p0120.png)** · BA-15

### Road tests — downshift, lockup, 2 and L ranges

In D third gear at **60 km/h**, release accelerator and select L. Compare 2–1 downshift speed to [BA-17](05-automatic-transaxle.md#p122). For lockup, drive steadily in D near **70 km/h** with lockup applied. Press accelerator lightly. Engine speed should not jump sharply; a sudden rise indicates no lockup.

In second gear in range 2, release accelerator and check engine braking. No engine braking suggests a faulty second coast brake. Check for noise under acceleration/deceleration and shock on upshifts/downshifts. Drive in L and check there is no upshift into second.

[French and English by region](../translation/p0120.md)

<a id="p121"></a> **[PDF p.121](../page-images/p0121.png)** · BA-16

### Road tests — low, reverse and park

In L, release accelerator and check for engine braking. Lack of braking suggests the first/reverse brake is faulty. Check for unusual noises on acceleration/deceleration. In R check for slip under maximum acceleration. For P, park on an incline of **more than 9°**, select P and release the parking brake. Verify the parking pawl holds the vehicle.

[French and English by region](../translation/p0121.md)

<a id="p122"></a> **[PDF p.122](../page-images/p0122.png)** · BA-17

### Automatic shift curves

All shift speeds are in km/h. Range D uses full throttle except the starred columns, which use fully closed throttle.

| Transaxle / engine | Final drive ratio | D 1→2 | D 2→3 | D speed limiting ON* | D speed limiting OFF* | D 3→2 | D 2→1 | L 2→1 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| A132L / 2E | 3.722 | 50–66 | 97–114 | 50–60 | 46–56 | 91–110 | 36–47 | 39–59 |
| A131L / 4A-F | 3.526 | 53–70 | 102–120 | 53–66 | 49–62 | 96–117 | 38–49 | 41–52 |

**Printed conflict.** For A132L with the 2E engine, the L-range 2→1 entry differs between A-10 (PDF 555), 39–50, and BA-17 (PDF 122), 39–59 km/h. Both readings were checked on the scans. The correct upper limit is unresolved. 

> **Source discrepancy.** A132L/2E, L 2→1, final drive 3.722: A-10 prints 39–50 and BA-17 prints 39–59 km/h. The plotted D-range curves cannot decide the L-range limit. No matching independent factory table on the shelf.


**Graph.** Vertical axis: throttle opening, 0, 50 and 100%. Horizontal axes: vehicle speed in km/h, with separate scales for final drive ratios 3.722 and 3.526. Solid lines show upshifts and dashed lines downshifts. Labels identify 1→2, 2→3, 3→2 and 2→1 shifts and speed limiting engagement and release. Use the original plot for intermediate throttle positions.

**External source check.** The EE90 2E/A132L 3.722 final-drive L-range table still has two different upper limits. The Tercel RM440U table covers a different calibration, and the All-Trac-hosted service specifications identify an A131L, 3.526 final drive. Neither settles 39–50 versus 39–59 km/h. Toyota names RM058E as a transmission-family reference. [Toyota RM440U, SS-28](https://www.valvulita.com/sites/default/files/manual%20de%20mecanica%20toyota%20tercel.pdf#page=158) · [A131L comparison table](https://jdmfsm.info/Auto/Japan/Toyota/Corolla/E90%20Corolla%20%281987-1992%29/Corolla%20All-Trac%20Service%20Manual.pdf#page=27) · [Toyota publications table](https://www.rollaclub.com/hosted/AE92_Wiring_Diagram_Supp.pdf#page=2).

[Source discrepancy · read before using the affected entry](10-needs-review.md#p122)

[French and English by region](../translation/p0122.md)

<a id="p123"></a> **[PDF p.123](../page-images/p0123.png)** · BA-18

### Elements applied in each gear

The circles reproduce the applied elements in the printed matrix. A dash represents an empty cell.

| Selector | Gear | C₁ | C₂ | B₁ | B₂ | B₃ | F₁ | F₂ |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| P | Park | — | — | — | — | — | — | — |
| R | Reverse | — | ○ | — | — | ○ | — | — |
| N | Neutral | — | — | — | — | — | — | — |
| D | 1st | ○ | — | — | — | — | — | ○ |
| D | 2nd | ○ | — | — | ○ | — | ○ | — |
| D | 3rd | ○ | ○ | — | ○ | — | — | — |
| 2 | 1st | ○ | — | — | — | — | — | ○ |
| 2 | 2nd | ○ | — | ○ | ○ | — | ○ | — |
| L | 1st | ○ | — | — | — | ○ | — | ○ |
| L | 2nd* | ○ | — | ○ | ○ | — | ○ | — |

* In L, second is available only on downshift. There is no upshift.

[French and English by region](../translation/p0123.md)

<a id="p124"></a> **[PDF p.124](../page-images/p0124.png)** · BA-19

### On-vehicle valve body removal

Clean the transaxle exterior thoroughly before opening it to prevent internal contamination. Use SST **09043-38100** to remove the drain plug and collect ATF in a suitable container. Remove all pan bolts and lower pan carefully, since oil remains inside. Discard gasket. Remove three strainer bolts and strainer, allowing for fluid draining from it. Remove two bolts and oil tube retainer. Use a large screwdriver to pry up the ends of the two tubes illustrated and remove all four tubes.

[French and English by region](../translation/p0124.md)

<a id="p125"></a> **[PDF p.125](../page-images/p0125.png)** · BA-20

### Valve body removal, continued

Remove the manual detent spring. Remove the manual valve body assembly shown. Remove the fourteen main valve body bolts, disconnect the throttle cable and remove the valve body. Remove the second brake apply gasket and governor oil strainer.

[French and English by region](../translation/p0125.md)

<a id="p126"></a> **[PDF p.126](../page-images/p0126.png)** · BA-21

### Valve body installation

Install governor strainer and second brake apply gasket. Hold throttle cam down and engage the cable end in its slot. Position valve body without trapping the kickdown switch or solenoid cable. Hand-start all fourteen bolts, then torque to **100 cm·kg (10 N·m)**. Match lengths to the figure: top row 25/20/50/20 mm, right 50/50 mm, lower row 20/25/36/25 mm, left row 36/36/36 mm and lower-left 25 mm.

Align manual valve with manual shift lever pin, fit the manual valve body, hand-start four bolts and tighten **100 cm·kg (10 N·m)**. Diagram distinguishes 36 and 20 mm bolts. Hand-start detent spring bolts (36 and 14 mm as illustrated) and tighten **100 cm·kg (10 N·m)**. Check manual lever contacts the middle of the detent spring roller.

[French and English by region](../translation/p0126.md)

<a id="p127"></a> **[PDF p.127](../page-images/p0127.png)** · BA-22

### Oil tubes, strainer, magnets and pan

Seat oil tubes at the locations shown with a plastic mallet. Do not bend or damage the tubes. Fit the retainer using two **20 mm** bolts. Fit strainer: two **45 mm** bolts on left and one **50 mm** at right as drawn. Fit magnets to the three locations shown in the pan. Install pan with a new gasket, making sure magnets do not interfere with oil tubes. Tighten pan bolts **50 cm·kg (4.9 N·m)**.

[French and English by region](../translation/p0127.md)

<a id="p128"></a> **[PDF p.128](../page-images/p0128.png)** · BA-23

### Drain plug, fluid and throttle cable removal

Install plug with new gasket using SST **09043-38100**. Torque **500 cm·kg (49 N·m)**. After valve body work add approximately **2 L ATF DEXRON II** initially, then check level. Do not overfill.

To remove throttle cable disconnect it from engine throttle linkage. Disconnect shift cable from manual shaft lever, remove lever and neutral start switch. Remove valve body ([BA-19](05-automatic-transaxle.md#p124)).

[French and English by region](../translation/p0128.md)

<a id="p129"></a> **[PDF p.129](../page-images/p0129.png)** · BA-24

### Throttle cable installation and adjustment

Remove retaining bolt and plate, then withdraw old cable from transmission case. Fully insert replacement cable and secure plate and bolt. Refit valve body ([BA-21](05-automatic-transaxle.md#p126)). New cables have no stop: bend cable to approximately **200 mm radius**, pull gently until slight resistance is felt and hold. Fit stop or paint mark **0.8–1.5 mm** from the housing end. Reconnect at engine and adjust per [BA-9](05-automatic-transaxle.md#p114). Install and adjust neutral start switch ([BA-9](05-automatic-transaxle.md#p114)), refit manual shaft lever, reconnect selector cable and road-test.

[French and English by region](../translation/p0129.md)

<a id="p130"></a> **[PDF p.130](../page-images/p0130.png)** · BA-25

### Governor removal and installation

Remove transaxle dust cover. Disconnect left driveshaft ([SE-15](06-suspension-and-axle.md#p151)). Remove governor retainer plate, cover and O-ring, governor body with thrust ring, flat washer and intermediate governor member. Reassemble in sequence: intermediate member, washer, governor body with thrust ring, cover and O-ring, retainer plate. Install left driveshaft ([SE-22](06-suspension-and-axle.md#p158)) and transaxle dust cover.

[French and English by region](../translation/p0130.md)

<a id="p131"></a> **[PDF p.131](../page-images/p0131.png)** · BA-26

### Speedometer driven gear oil seal

Withdraw the driven gear oil seal with SST **09921-00010**. Install the new seal with SST **09201-60011** to a press-in depth of **19 mm**, as illustrated.

[French and English by region](../translation/p0131.md)

<a id="p132"></a> **[PDF p.132](../page-images/p0132.png)** · BA-27

### Automatic transaxle removal and installation

The exploded view identifies starter, drive plate, converter, speedometer cable, ground strap, shift cable, dust cover, axle shaft ([SE-14](06-suspension-and-axle.md#p150)), exhaust pipe and non-reusable gaskets, engine and transaxle undercovers, center member, lower arm and crossmember. Reinstall components in the positions indicated.

**Specified torques in cm·kg (N·m):** starter attachment **470 (46)**; engine/transaxle and drive plate/converter area **470 (46), 280 (27), 650 (64)** at their individual illustrated fasteners; dust cover **185 (18)**; lower bracket shown **230 (23)**; exhaust joint **630 (62)**; undercovers **100 (10)**; center member **620 (61)** at marked points; lower arm/crossmember **1,300 (127)** and **1,450 (142)** at their separate locations. Use the diagram leaders and its non-reusable gasket symbols.

[French and English by region](../translation/p0132.md)

<a id="p133"></a> **[PDF p.133](../page-images/p0133.png)** · BA-28

### Torque converter installation depth

Install converter into transaxle. Use vernier caliper and straightedge as shown to measure the converter mounting surface setback from the front face of the transaxle case. Minimum clearance: **2E 13.5 mm; 4A-F 23.0 mm**.

[French and English by region](../translation/p0133.md)

<a id="p134"></a> **[PDF p.134](../page-images/p0134.png)** · BA-29

### Torque converter and drive plate checks

If the transmission is contaminated, thoroughly flush converter and ATF cooler with transmission cleaning fluid. Insert SST **09350-32013 (09351-32010)** in the one-way clutch inner race. Fit SST **09350-32013 (09351-32020)** into the converter hub notch and outer race. With converter held steady, clutch must lock counterclockwise and turn freely clockwise. Clean and retest if needed. Replace converter if it fails.

Measure drive plate runout with a dial indicator and inspect ring gear. Replace plate if runout **exceeds 0.20 mm** or ring gear is damaged. Preserve spacer orientation on installation and torque bolts **650 cm·kg (64 N·m)**. Temporarily fit converter to drive plate and indicate converter sleeve runout. If **over 0.30 mm**, reposition converter to reduce runout. If still excessive replace converter. Mark converter installation position and remove it from drive plate.

[French and English by region](../translation/p0134.md)

<a id="p135"></a> **[PDF p.135](../page-images/p0135.png)** · BA-30

### Oil pump seal and O-ring replacement

Remove seal with SST **09350-32013 (09308-10010)**. Apply MP grease to the new seal lip and press it in with SST **09350-32013 (09351-32140)**.

For the O-ring, position transmission with pump upward. Remove seven mounting bolts. With SST **09350-32013 (09351-32061)** withdraw pump only far enough to remove O-ring. Temporarily fit a mounting bolt. Remove old O-ring and install new one. Tighten the seven bolts progressively and evenly to **225 cm·kg (22 N·m)**.

[French and English by region](../translation/p0135.md)
