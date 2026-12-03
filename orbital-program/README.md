# Orbital Space Program

Live app: https://orbital-forge-jihoon.levelscone.chatgpt.site/

This is an original simplified browser simulation inspired by KSP 1, Making History, Breaking Ground, and KSP 2's playable science progression. It is not a full implementation or an official KSP product.

Removed: population/colony growth, passive currency, pooled Astrophage, infinite procedural stars, repeat practice/altitude bonuses, automatic point-to-point planetary flight, unlimited thrust and powered extreme time warp. Original local progress is retained in a pre-conversion backup that can be exported from Flight Systems > Game Mode. Pre-conversion flight saves are rejected with a compatibility message; they are not silently applied or erased.

Added: 17-body Kerbol-inspired system, circular planetary ephemerides and patched-conic frame transitions; analytic elliptic coast warp; 0–100% liquid throttle and non-shutdown solid ignition; atmosphere/heat/impact limits; battery/solar/eclipse power, monopropellant RCS, SAS direction modes, equipment mass and launch cost, crew capacity, EVA and boarding, hardware/environment science collection with transmission/recovery, deployed solar science, research-gated robotics and rover controls, multiple vessels, docking/undocking with geometry/velocity/alignment checks and momentum conservation, custom single-goal missions with no career payouts, and Career/Science/Sandbox choices.

Limitations: assembly remains axial with symmetric attachments. Terrain, biomes, robot joint dynamics, rotor aerodynamics, antenna links and thermal/structural behavior are simplified. Robot controls are a single servo/piston assembly and repeating controller, not the full KAL editor. Custom missions have one goal and do not reproduce Making History's node graph or historical mission pack. The original full part catalogue, aircraft editor, precision wheels, inventory/construction, all contracts and full KSP 2 content are not implemented. Planetary orbits are circular approximations, not exact stock orbital elements. Maneuver nodes remain a coast prediction tool; they do not auto-burn. Displayed and simulated units use SI.

`../spacecraft.html` contains the self-contained client export. `worker.mjs` includes assets and account-save API. Hosting requires the existing Sites project, trusted dispatch authentication, and an R2 binding named BUCKET. Do not expose the Worker directly to untrusted identity headers. Authentication is supplied by Sites; no credentials are in source.

Validation: no passive currency, science collection versus credit and duplicate rejection, 10-orbit analytic coast, legacy save rejection, power-consuming robotics, EVA crew conservation, docking/undocking mass and momentum, distant docking rejection, real paid ignition, account isolation, CSRF denial and revision conflict handling. Browser checks covered paid launch/fuel decrease, mission creation, hardware science collection and transmission.
