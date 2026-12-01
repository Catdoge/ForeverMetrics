# 0.9.6.2 — December 1, 2026 balance revision

For maintainers: edit game-rules.json, then run python sync_rules.py from the maintenance source folder. The generator updates addon/TankMetrics/GameRules.lua, TOC version and the rules block/version label of web/index.html. The .inc files contain the matching Lua and JavaScript rule helpers. No Python is required for players.

Fresh gear captures identify the current rules revision and record total stamina. Above 20 stamina the default projected conversion is 15 HP/stamina; below the threshold the previous 1 HP/stamina assumption is retained. Form/talent interactions remain provisional; remeasure before treating them as calibrated. Old imports retain their historical conversion; recapture equipment to update. Incoming damage scenarios are optional and expect PRE-hotfix raw hits (low 1x, high 1.1x, outdoor 1.2x); do not apply them to already-updated hits. Addon: /tm damage current|low|high|outdoor. Website: scenario selector. These are general scenarios, not boss damage profiles.

Class and shared ring restrictions are applied through item ID overrides. Plated Armorfish is a food-buff exception; no automatic food-buff calculation is claimed. Consumable and bleed changes are documented but not simulated. Data redistribution permissions are still outstanding; local development only.

Validation: Lua syntax, JS syntax, reference arithmetic, 99 healing/147 damage rank smoke tests, optimizer and constraints on existing FM1, calibration comparison, 1,051 set-bonus parity fixtures, and new hotfix helper tests passed. Full browser interaction and live game verification pending.
