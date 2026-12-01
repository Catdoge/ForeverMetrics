# ForeverMetrics 0.9.5 — beta candidate
Release date: 2026-12-01. Free, unofficial, virtual character planning for WoW: Forever. Your character. Your build. Your decisions.

## Distribution hold
The two local packages contain third-party data. Do not publicly redistribute or host them until the applicable data rights and game operator policies are reviewed. The tester kit contains only project documentation; it may be used to recruit testers for a future authorized release. No public hosting or release has occurred.

## Install and update
1. Exit WoW. Back up WTF/Account/<account>/SavedVariables/TankMetrics.lua (and any .bak) privately. Do not share these files.
2. Extract the addon ZIP into the Forever client's Interface/AddOns directory so TankMetrics/TankMetrics.toc exists. Replace the old TankMetrics directory, not SavedVariables. Enable the addon at character selection.
3. Launch WoW and use the minimap button or /fm. The launcher should report 0.9.5. Reload UI is available outside combat.
4. Before updating the website, use Saved builds to download a library backup. Extract the website ZIP into a folder and open index.html in Chrome or Edge. Restore the library if necessary. Local file browser storage can change with the file path.
5. To roll back, exit the game and restore the previous addon directory and, if necessary, your private SavedVariables backup. Restore the previous website and build library. 

## First build
Capture actual stats and gear in TankMetrics. Capture the actual talent baseline before changing a virtual plan. Choose a build objective in Build Architect, set constraints, generate candidates, review trade-offs and apply virtually. Use /fmbuild or the Architect export to move FM1 between the addon and website. Do not assume suggestions are equipable until verified in-game.

## Known limits
The optimizer is heuristic, not globally optimal. Item eligibility, set data, talent stacking, stat conversions, ability coefficients and conditional regeneration need broader live verification. No rotation or encounter simulation. NPC data only includes approved identifying fields, level and classification; live addon health is API-reported and may be normalized. Manual calibration is supported; automatic combat-log recording is disabled. Conditional Recovery is a scenario, not guaranteed healing. The website and addon can select different candidates. Keep notes free of identifiers; review FM1 and FMCAL1 exports before sharing. FM1 checksums detect corruption, not authenticity.
