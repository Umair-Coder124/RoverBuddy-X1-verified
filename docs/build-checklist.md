# Build checklist

## Shopping

- [ ] Check Fallen funding, then confirm stock, shipping and tax for the [parts list](../BOM.md).
- [ ] Check which screws and X3P cables come with the FR12-H101K pan bracket and R-ML25 tilt horn.
- [ ] Get a quote for the tilt bracket, neck brackets, bearing plates and pivot hardware.
- [ ] Check the D645MW signal voltage and whether it needs a PWM buffer.

## CAD and fitting

- [x] Export the assembly, individual parts and pictures. The November 24 file opened successfully.
- [x] Widen the camera cable opening and check the route with the head facing forward.
- [ ] Check the ribbon in Onshape. The STEP leaves it out. Try the full head movement with the real 500 mm cable and allow room for bends and plugs.
- [ ] Check the 43 mm pan gap and 0.3 mm modeled clearance against the real servo, shaft, coupling and screws.
- [ ] Check the tilt servo and horn against the supplier drawing. Ask someone to check how the bearings, shaft, neck and bolts fit.
- [ ] Compare the 26 mm modeled wheel width with the 30.62 mm supplier wheel. Check the actual hub offset, shaft fit and roller clearance on all four corners.
- [ ] Check wheel clearance, camera alignment, shell strength and access to the plugs. Leave space for the 70 × 39 × 32 mm power board, wires and airflow.

## Assembly order (planned)

1. Check the delivered parts against the BOM and CAD measurements.
2. Dry-fit the chassis, motor cradles and wheel couplings with power off.
3. Check the battery tray, board mounts and display frame.
4. Dry-fit the neck brackets, bearings, servo mounts and head shell.
5. Check the ribbon path with the head moved by hand while disconnected, including plugs, bend clearance and cable guides.
6. Ask a qualified adult to review the complete electrical layout and supervised bench-test plan before connecting any power.

## Parts to test when they arrive

| Test | What to check | Status |
| --- | --- | --- |
| Wheels and motors | Shaft fit, left/right roller layout, cradle and free clearance | Pending |
| Pan mount | Actual actuator, horn, screw positions and clearance | Pending |
| Tilt mount | Bearing and shaft fit, bracket holes, free movement and cable guides | Pending |
| Camera ribbon | Connector orientation, slack and bends throughout the intended motion | Pending |
| Power and stop | Qualified adult checks protection, power branches and complete stop circuit | Pending |
| Drive control | Supervised bench check of wheel direction and stop behavior after electrical approval | Pending |

## First real tests

- [ ] Finish the pin-to-pin drawing and power budget. Assemble with power off.
- [ ] Have a qualified adult check the battery protection, independent stop, wire ratings, regulators, grounds and isolation.
- [ ] Check signal levels, startup, servo travel and wheel direction during supervised bench tests. Keep actuators disabled until the relevant checks pass.
- [ ] Record what happens in each real test before trying a driving demo.

[Wiring notes](WIRING.md) · [CAD measurements](../cad/README.md)
