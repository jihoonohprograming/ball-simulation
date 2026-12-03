# Orbital Space Program

Live app: https://orbital-forge-jihoon.levelscone.chatgpt.site/

An original browser spacecraft simulator with a KSP-inspired assembly bay and flight interface. It does not reproduce the complete KSP games or original art assets.

## 3D assembly

The full-screen vehicle assembly bay has a categorized part palette, perspective hangar viewport, transform gizmos, numeric position/rotation/scale inspector, parent-child attachment tree, stack/radial attachment, 1/2/3/4/6/8-way symmetry, stage groups, undo/redo, duplication/deletion, command/probe root selection, center-of-mass and thrust-axis markers, and persisted designs. The library displays thumbnails from the same meshes used on the vehicle. Search for part names, filter by category, or sort by mass or cost. Drag a part onto a visible parent, or select a parent and click the card. Drag empty space to orbit and scroll to zoom. Drag colored axes to move the selected part. Groups require an engine and propellant; up to 80 parts and 8 groups are supported. The part catalogue is representative, not the full original catalogue.

Assembly compiles into flight stages. The same transformed geometry is rendered in flight. Engine positions and directions affect net thrust, torque and inertia; fuel consumption moves the estimated center of mass. Stage separation drops the corresponding mass and geometry. Launch funds use assembled catalogue costs. If the assembly costs more than the career balance, select **Fund launch** in the assembly bay or on the pad. **Start engine test** runs a three-second agency-funded ground test and pays 6,000 funds. Repeat it while the launch is underfunded. A standard 4,940-fund vehicle can fly after one test from a zero balance. Colliders, flexible connections, compound articulations and fuel routing remain simplified; this is not a full per-part rigid-body solver.

## Flight and progression

The flight instruments show altitude, vertical speed, elapsed mission time, throttle setting, fuel, attitude and crew G. Click the speed readout above the navball to switch between surface-relative and orbital speed and velocity markers. The primary flight control ignites engines and advances the active stage. A rotating planet-fixed launch facility and altitude-dependent atmospheric horizon give the close camera a surface reference. Existing power, RCS, EVA, hardware science and transmission/recovery, deployed solar science, robotics, rover controls, vessel switching/docking, one-goal custom mission builder, and Career/Science/Sandbox choices remain. The 17-body system uses circular planetary ephemerides and patched-conic frame transitions; safe bound coast warp uses an analytic elliptic solution. Maneuver nodes are predictions and do not auto-burn. Planetary parameters, terrain, biomes, radio links, aerodynamics, heating and robotics are approximations.

Removed legacy systems: colony/population growth, passive funds, Astrophage, infinite stars, practice/altitude money generation, automatic point-to-point planetary flight, over-100% thrust and powered extreme warp. Pre-conversion browser progress is retained in an exportable backup.

## Hosting and saves

`../spacecraft.html` is the self-contained client export. `worker.mjs` includes client assets and account-save endpoints. The Worker requires the existing Sites project, trusted dispatch identity, and an R2 binding named BUCKET. Never expose it directly to untrusted identity headers. Cloud writes check Origin and saved revisions; imports require validation and explicit application. Login is supplied by Sites and no credentials are stored in source.

## Validation

Tests cover 3D tree compilation, offsets changing center of mass and engine torque, angular/fuel response, preservation of flight geometry, subtree rotation, duplicate/delete behavior, malformed tree rejection, stage mass/geometry removal, save validation, and assembled-part launch cost. Existing checks cover science and duplicate protection, analytic coast, EVA crew conservation, docking mass/momentum, paid ignition, no idle income and authenticated save isolation/CSRF/conflicts. Checks also cover every part mesh, the launch facility, cockpit ignition, surface and orbital references, instrument changes during powered ascent and stage separation. Browser interaction verified finding and dragging the satellite dispenser onto a tank, undoing the attachment and reaching the instrumented launchpad.