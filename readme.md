## This library controls [FED3](https://github.com/KravitzLabDevices/FED3), a device for training mice. 
<p>
The files on this Github repository should be considered "beta", for the most recent stable release please install the FED3 library from the Arduino IDE as decribed below.  See the [Wiki](https://github.com/KravitzLabDevices/FED3_library/wiki) for documentation on how to use the library.   This library is in development, please report bugs using Issues. 

### Please see the [Getting Started](https://github.com/KravitzLabDevices/FED3_library/wiki/Get-started) page for help getting going with FED3!

### Version 1.17.4 — timeout and poke logging fixes

- Fixed the right-poke handler in `Timeout()` to wait for the **right** sensor to clear, rather than the left sensor. Previously, a sustained right poke could produce repeated timeout events, report a near-zero duration, and repeatedly reset a resetting timeout.
- Standardized the left timeout event label to `LeftinTimeout` (previously `LeftinTimeOut`), matching the CSV logger so left timeout poke durations are recorded.
- Fixed `RightWithPellet` counting in the first 60 seconds after pellet delivery to respect `countAllPokes`, matching the left side. The event is still logged when counting is disabled.
- Made the timeout handlers use the same ordering for poke timing and counting, and refresh the display at the end of the timeout rather than refreshing it additionally for right pokes.

**Notes for previously collected data:** Older firmware may contain the legacy left timeout event spelling, missing left timeout durations, zero or near-zero right timeout durations, redundant right timeout events, or extra right-poke counter increments while a pellet was present. The right-poke timeout bug could also affect the duration of resetting timeouts. These fixes do not reconstruct historical poke durations or counts. For tasks such as Bandit with `countAllPokes = false`, use regular choice event labels (`Left` / `Right`) rather than cumulative counters when calculating choice metrics. Check the library version and actual firmware used for each session.

The public API, CSV column layout, and existing timeout reset-on-poke-onset behavior are unchanged. Poke handling remains blocking; this patch does not redesign event acquisition or timing.
