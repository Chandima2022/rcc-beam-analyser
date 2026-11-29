RCC Continuous Beam Analyser

A free, browser-based tool for analysing and designing continuous reinforced concrete (RCC) beams. Enter spans, supports and loads, and get bending moment and shear force diagrams, support reactions, and a BS 8110 reinforcement and deflection check.

Everything runs in the browser. There is no server, no installation and no data is sent anywhere.

Features
Spans: 1 to 12 spans, each with its own length, relative EI and dead / live UDL.
Supports: each node is Pinned or Free (use Free at an end for a cantilever).
Loads: UDLs, point loads and applied moments, each entered as dead and live.
Point load position: distance a is measured from the node you choose (for example, from B or from C).
Safety factors: editable γ Dead and γ Live, with presets for IS 456, BS 8110 and Eurocode.
Beam and loading diagram: spans, pin / free supports and loads drawn to scale (metres horizontally, kN and kN/m on the vertical axes). View unfactored, factored, dead only or live only.
Results: bending moment diagram, shear force diagram, and support reactions (dead, live, unfactored D+L and factored), plus maximum values.
Design (BS 8110): per span, for sagging (bottom) and hogging (top) sections:
k, lever arm Z, As required, minimum As, compression steel As′
bars provided (choose diameter and number, or leave the number blank for auto), clear gap check
shear: v, vc and link spacing
deflection: span/d check with modification factor
Project report: project name, beam number and date, with Save as PDF (uses the browser print dialog).
How to use
Open index.html in any modern browser, or open the hosted page.
Enter the project name, beam number and date.
Set the number of spans, the support types and the safety factors.
Enter span lengths, EI (leave equal for a uniform beam) and the dead and live UDLs.
Add point loads or moments if needed, and choose which node each distance is measured from.
Enter the section and material data (b, h, cover, link and bar diameters, fcu, fy, fyv), then pick the bars provided for each span.
Read the diagrams, reactions and design checks. Click Save as PDF and choose "Save as PDF" in the print dialog to keep a report.
Sign conventions and units
Loads act downward. Reactions are positive upward.
Applied moments are positive when clockwise.
Bending moments are plotted with sagging downward (tension side).
Units: m, kN, kN/m, kN·m, mm and N/mm².
Method
Analysis by the direct stiffness method for a continuous beam, solved separately for unfactored and factored load cases. Reactions, shear and moment diagrams come from the member end forces.
EI is relative: results depend only on the ratios of EI between spans.
Design follows the BS 8110 beam procedure in the reference spreadsheet: K′ = 0.156, Z limited to 0.95d, vc from 100As/bd and 400/d, and the span/d modification factor from tension steel stress.
Limitations and assumptions
Self-weight is not added automatically; include it in the dead UDL.
Pattern (alternate-span) live loading is not applied. A continuous beam is normally also checked for it.
Design is for a rectangular section with one b × h for the whole beam.
Shear steel is checked using the span's maximum shear and the tension steel provided; link spacing is capped at 0.75d and rounded down to the nearest 25 mm.
Minimum reinforcement percentage is user-set (default 0.25% of bh).
This is a calculation aid. Results should be checked and approved by a qualified structural engineer before use in design or construction.
Publish on GitHub Pages
Create a public repository and upload index.html.
Go to Settings → Pages.
Under Build and deployment, choose Deploy from a branch, select main and / (root), then Save.
After a few minutes the app is live at https://YOUR-USERNAME.github.io/REPOSITORY-NAME/.
