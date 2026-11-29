# 3D model

![Current assembly preview](Current%20assembly.png)

![Rear view](Current%20assembl%20rear.png)

![Pivot screenshot](Current%20pivot.png)

![Neck bracket screenshot](Current%20neck.png)

- [Complete assembly STEP](RoverBuddy%20X1.step)
- [Individual STEP files](current-parts/)
- [Download all individual parts](Current%20parts.zip)
- [Current parts list](Current%20parts.csv)

On November 24, the STEP export had to be restored after an update went wrong. The latest export includes the new shell, bearings, brackets and bolts. It opens again, but the ribbon cable route is missing.

The design started with the base. The chest screen and moving head came later. The cable hole was too restrictive for the planned moving head, so the opening was widened.

## Measurements to check

| Part | Design measurements |
| --- | --- |
| Pi tray | 58 × 49 mm board mounting pattern |
| Battery space | 108 × 35 × 27 mm space used in the model |
| Chest display | 121 × 89.48 mm space used in the model |
| Camera cable | 342 mm longest sampled route; 500 mm cable candidate |
| Pan mount | 43 mm deck-to-yoke gap in November 24 STEP; 42.7 mm modeled actuator height |
| Pan power board | 70 × 39 × 32 mm board to fit |

Check these dimensions against the actual parts before printing.

## November 27 fit check

A desktop CAD check reopened 24 individual STEP files for the chassis, battery, display, head, neck, pan mount, bearings and selected tilt parts. Each imported solid was valid. One tilt subpart (Tilt Servo 2) could not be retrieved, so this is a partial check.

- The top of the pan deck is at 157 mm and the bottom of the tilt yoke is at 200 mm. The old 41 mm gap came from an earlier design. The current 43 mm gap leaves 0.3 mm between the modeled pan servo and yoke at the exported pose. Check the real horn, coupling, bolts and tolerances before cutting the brackets.
- The two modeled head pivot bearings are 10 mm across and 3 mm thick, matching the chosen bearing size on the BOM. Check their bore, shaft retention and fit with actual parts.
- The 500 mm ribbon cable leaves 158 mm beyond the earlier 342 mm sampled path. The latest solid file does not contain the cable, so the full-motion route and bend clearance remain open.
- The battery model and tray show no solid overlap in the exported pose. The actual battery, connector and strap still have to fit.

Manufacturer drawings to compare: [ROBOTIS XM430](https://en.robotis.com/service/selection_guide.php), [Hitec D645MW](https://www.hiteccs.com/public/uploads/data_sheet/HCS_D645MW_Specsheetv2.2_102-1729815560.pdf), [500 mm camera cable](https://www.adafruit.com/product/5820).

## November 28 fitting notes

- The pan yoke was checked against the pan servo at seven angles from −180° to +180°. There was no solid overlap at those sampled positions, but clearance remained 0.3 mm. This is still too little information to choose a manufacturing tolerance.
- The head shell was checked against the tilt yoke at −30°, −15°, 0°, +15° and +30°. The smallest gap was about 5.68 mm. These checks cover only the two named solids and assumed pivot axes. The cable, fasteners and complete moving assembly still need checking.
- The front-left wheel hub and nine rollers measure about 60 mm across and 26 mm wide. The [DFRobot right wheel](https://www.dfrobot.com/product-2269.html) specification gives 60 mm diameter and 30.62 mm thickness. Check the matching left wheel and the actual mounting offset, then allow for the 4.62 mm extra width before finalizing the cradle and chassis.
- All four modeled motor shafts, couplings and wheel hubs touch their adjacent parts without solid overlap. The coupling measures 27.28 × 6.71 × 6.71 mm in CAD, matching the listed coupling length and diameter. The real shaft profile and fastening method still have to be compared.
- Both modeled neck bolts have 0.2 mm clearance to their respective brackets. Check the actual bolt head, thread engagement, nut and hole sizes before fabrication. The selected pan screws and pivot hardware also need a complete stack fit check.

The earlier cable route was 342 mm. With a 500 mm cable, 158 mm remains for bends, plugs and slack; the current STEP still has no cable to check through movement.

## November 29 fit study

Assisted desktop checks used the existing STEP parts. The physical parts and the Onshape assembly still need checking.

### Wheels and chassis

The 30.62 mm supplier wheel was represented by a solid 60 mm diameter envelope at each wheel hub. The extra 4.62 mm was placed in three different ways because the actual hub offset is not yet known.

| Extra width placement | Chassis gap | Motor cradle gap |
| --- | ---: | ---: |
| Split equally | 0.69 mm | 2.69 mm |
| All toward the chassis | Overlap | 0.38 mm |
| All away from the chassis | 3.00 mm | 5.00 mm |

All four corners gave the same results in the model. Check the actual wheel coupling depth and mounting offset before changing the chassis or moving the motor mounts. The outer position is a possible clearance solution if the shaft and coupling still engage correctly.

### Pan mount

A temporary 1 mm and 2 mm upward movement of the yoke and hub was compared with the existing pose at seven pan angles. The smallest servo-to-yoke gap changed from 0.3 mm to 1.3 mm and 2.3 mm respectively. The hub-to-servo gap also changed, so an actual spacer or mount revision would require a new coupling and fastener fit check.

### Cable route

The earlier cable loop was planned at a 45 mm radius and a height of 193 mm. A circle at this location had a minimum distance of 7 mm from the selected surrounding solids. This is a reference line check only. The actual ribbon, connector positions, end routes and twisting during head movement are still missing from the latest STEP. Keep the 500 mm cable as the test candidate.

## What changed and what needs checking

- The tilt mount has space modeled for two 6 × 10 × 3 mm bearings.
- The neck has two brackets and fasteners modeled.
- The cable opening was widened to 21.5 × 21.5 mm in the revised head shell. The cable route clears the shell with the head facing forward. The real cable still needs a movement test.
- Check real bearing fit, fastener engagement, head travel and mounting strength before building.

Custom metal parts need a supplier quote. Quote request: https://www.thanfa.com/en/rfq/

See the [build checklist](../docs/build-checklist.md) for the remaining fit checks.

[Revised head shell](current-parts/Head%20Shell.step)
