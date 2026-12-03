# Orbital Space Program

Live app: https://orbital-forge-jihoon.levelscone.chatgpt.site/

An original browser spacecraft simulator with a KSP-inspired assembly bay and flight interface. It does not reproduce the complete KSP games or original art assets.

## 3D assembly

The full-screen vehicle assembly bay has a categorized part palette, perspective hangar viewport, transform gizmos, numeric position/rotation/scale inspector, parent-child attachment tree, stack/radial attachment, 1/2/3/4/6/8-way symmetry, stage groups, undo/redo, duplication/deletion, command/probe root selection, center-of-mass and thrust-axis markers, and persisted designs. Empty-space/right dragging orbits the camera; the wheel zooms. Part clicks select; dragging the colored axes changes placement. Groups require an engine and propellant; up to 80 parts and 8 groups are supported. The part catalogue is representative, not the full original catalogue.

Assembly compiles into flight stages. The same transformed geometry is rendered in flight. Engine positions and directions affect net thrust, torque and inertia; fuel consumption moves the estimated center of mass. Stage separation drops the corresponding mass and geometry. Launch funds use assembled catalogue costs. Colliders, flexible connections, compound articulations and fuel routing remain simplified; this is not a full per-part rigid-body solver.

## Flight and progression

The flight layout has a navball, altitude display, mission time, throttle indicator, fuel and staging stack. Existing power, RCS, EVA, hardware science and transmission/recovery, deployed solar science, robotics, rover controls, vessel switching/docking, one-goal custom mission builder, and Career/Science/Sandbox choices remain. The 17-body system uses circular planetary ephemerides and patched-conic frame transitions; safe bound coast warp uses an analytic elliptic solution. Maneuver nodes are predictions and do not auto-burn. Planetary parameters, terrain, biomes, radio links, aerodynamics, heating and robotics are approximations.

Removed legacy systems: colony/population growth, passive funds, Astrophage, infinite stars, practice/altitude money generation, automatic point-to-point planetary flight, over-100% thrust and powered extreme warp. Pre-conversion browser progress is retained in an exportable backup.

## Hosting and saves

`../spacecraft.html` is the self-contained client export. `worker.mjs` includes client assets and account-save endpoints. The Worker requires the existing Sites project, trusted dispatch identity, and an R2 binding named BUCKET. Never expose it directly to untrusted identity headers. Cloud writes check Origin and saved revisions; imports require validation and explicit application. Login is supplied by Sites and no credentials are stored in source.

## Validation

Tests cover 3D tree compilation, offsets changing center of mass and engine torque, angular/fuel response, preservation of flight geometry, subtree rotation, duplicate/delete behavior, malformed tree rejection, stage mass/geometry removal, save validation, and assembled-part launch cost. Existing checks cover science and duplicate protection, analytic coast, EVA crew conservation, docking mass/momentum, paid ignition, no idle income and authenticated save isolation/CSRF/conflicts. Browser checks verified numeric transforms, mouse-axis dragging, symmetry, undo, English switching and launching the assembled model with the new flight instruments.
