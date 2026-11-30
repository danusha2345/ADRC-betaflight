## Test plan

- [x] Local sync candidate `db7a04ce0a` (ADRC `e11be6f8` plus master `071ca709`): 114 test executables passed. Includes PID (42), ADRC (64), gate e2e (44, including the shared PID cases), mixer (20), CLI (31), Blackbox (15), encoding (6), and EEPROM (2). Generic F405, G474 and F411 builds linked with ADRC enabled.
- [x] Host regressions cover the PID-profile version change, armed CLI profile/type guards, ADRC Blackbox capture, and controller reset through Crash Flip. The classic PID control law follows upstream. The CLI intentionally refuses profile changes while armed for CLASSIC and ADRC; profile queries remain available.
- [x] Previous flight evidence: [Air65 on 912827d69](https://github.com/betaflight/betaflight/pull/15400#issuecomment-6563767455) and [two 5-inch recordings on e11be6f8](https://github.com/betaflight/betaflight/pull/15400#issuecomment-7051953390). The 5-inch pilot reported expected handling with the fitter output and might try linear b0 scaling on that craft.
- [ ] Upstream CI after the sync lands in #15400: record the actual PR head, tested merge SHA, run URL, and test/build results.
- [ ] Hardware evidence on the synced build: PID profiles reset when upgrading from version 1. Verify the intended profile, controller and tune after restore/save/reboot, and reselect the debug mode by name. No flight on the synced candidate has been reported.
- [ ] F411 runtime cost (ADRC-012): measure loop timing and headroom on hardware at the intended rate. ADRC-036 motor-lag testing remains a separate fork experiment.
