# Orbital Space Program

Live app: https://orbital-forge-jihoon.levelscone.chatgpt.site/

`../spacecraft.html` is the self-contained client export. `worker.mjs` is the hosted Worker bundle including all client assets and authenticated cloud-save endpoints.

The backend requires Sites dispatch authentication, which supplies verified `oai-authenticated-user-id` and `oai-authenticated-user-email` headers. Do not expose this Worker directly without an equivalent trusted identity gateway that strips untrusted identity headers. Configure the Sites hosting manifest with the existing project ID and `"r2": "BUCKET"` (no static field). Sites provides the sign-in and sign-out routes and the R2 binding. No OAuth credentials or passwords are stored in source.

Cloud saves are isolated by hashed user ID, require authentication, validate Origin for writes and use conditional revisions to prevent accidental concurrent overwrites. Guest play remains local. Cloud imports require preview and explicit application, with the previous progress retained in the existing undo backup.

Space center features: six accepted contracts with funds/science/reputation, five research nodes, axial stage assembly and symmetric attachments, craft recovery, per-body/environment experiments, and a rotatable two-body orbit predictor with planned prograde/radial/normal delta-v. Maneuver planning never changes velocity or fuel automatically. It excludes atmospheric drag, other bodies and finite-duration burns. Free asymmetric 3D part placement is not implemented.
