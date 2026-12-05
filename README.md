# The Energy Resolution Integrity Trap — FlexMeasures

![Constant 4 kW for two hours: 8 kWh expected, 2, 4 or 32 kWh reported](figures/01-energy-resolution-trap.png)

**Same power. Same two hours. Different energy.**

In FlexMeasures' `PandasReporter`, a constant 4 kW input over two hours should always come out as 8 kWh. In documented synthetic cases it came out as **2 kWh, 4 kWh or 32 kWh**, depending only on the sensor's time resolution and the report's time resolution. When the two resolutions are equal, the result is correct.

This is a public summary of a completed private verification study by VolMax Studio Lab d.o.o. (22 November 2026). It is a **technical showcase, not a reproduction package**: the verification code is not included. A minimal reproducer is already public in the upstream issue [FlexMeasures/flexmeasures#2868](https://github.com/FlexMeasures/flexmeasures/issues/2868).

## What happens

`PandasReporter.fetch_data` first resamples input power to the report resolution. It then converts power (kW) to energy (kWh) using the sensor's **original** time step, not the time step of the resampled data. Under energy-preserving resampling and nonzero expected energy (`E_expected ≠ 0`), the energy therefore scales by the ratio of the two:

> **E_observed / E_expected = Δt_sensor / Δt_report** *(under energy-preserving resampling, E_expected ≠ 0)*

Resampling 15 min data to 60 min and multiplying each hourly value by 0.25 h gives a quarter of the energy. Resampling 60 min data to 15 min and multiplying each 15 min value by 1 h gives four times the energy.

The 4× case arises without unusual configuration. In a multi-sensor report (a 60 min power sensor with a 15 min price sensor) where the caller leaves the resolution unset, the report resolution defaults to the finest input resolution, 15 min.

## Audited software

| Item | Value |
| --- | --- |
| Upstream | [FlexMeasures/flexmeasures](https://github.com/FlexMeasures/flexmeasures), Apache-2.0 |
| Frozen commit | `8d59a64c9c79135a8fdcc2596f38d6e317013e0b` |
| Component | `flexmeasures/data/models/reporting/pandas_reporter.py`, `PandasReporter.fetch_data` (input conversion; default resolution selection) |
| Runtime | Python 3.12.3, pandas 2.3.3, pint 0.26.2, timely-beliefs 4.4.1 |
| Upstream status | Issue [#2868](https://github.com/FlexMeasures/flexmeasures/issues/2868), opened 14 Nov 2026. Open, with no maintainer response as of 5 Dec 2026. **Not confirmed upstream.** |

## Counterexamples

The upstream `PandasReporter` code was executed. Input is 4.0 kW constant for 2 h (8.0 kWh), except in C1-D.

| Case | Sensor → report | Expected | Observed | Ratio |
| --- | --- | ---: | ---: | ---: |
| C1-A | 60 min → 15 min (resolution left unset in a multi-sensor report) | 8.0 kWh | **32.0 kWh** | 4.00× |
| C1-B | 15 min → 60 min | 8.0 kWh | **2.0 kWh** | 0.25× |
| C1-C | 30 min → 60 min | 8.0 kWh | **4.0 kWh** | 0.50× |
| C1-D | 15 min → 60 min, non-uniform profile `[0, 8, 0, 8, 0, 0, 0, 0]` kW | 4.0 kWh | **1.0 kWh** | 0.25× |

## Positive controls

| Control | Conversion | Expected | Observed |
| --- | --- | ---: | ---: |
| Same resolution | 15 min kW → 15 min kWh | 8.0 kWh | 8.0 kWh ✓ |
| Unit prefix only | 15 min kW → 60 min MW (no energy conversion) | 8.0 kWh equivalent | 8.0 kWh equivalent ✓ |
| AggregatorReporter (after upstream PR #2648) | 15 min → 60 min and 60 min → 15 min | 8.0 kWh | 8.0 kWh in both directions ✓ |

The AggregatorReporter control matters. FlexMeasures' own `AggregatorReporter` conserves energy in the same conversions, which suggests that the expected behaviour is already the project's convention elsewhere.

## Mathematical result

The relation was also checked with the Z3 SMT solver on an **abstract model of the conversion**, for all positive powers, windows and durations:

1. Converting resampled power with the report's duration always conserves energy. **Proved.**
2. Under energy-preserving resampling with nonzero expected energy, converting with the sensor's duration conserves energy **if and only if** the two durations are equal; otherwise the energy ratio is exactly Δt_sensor / Δt_report. **Proved.**
3. For any 15 min profile of eight values, hourly resampling gives the correct energy with a 1 h duration and exactly 0.25× with a 15 min duration. **Proved.**
4. Concrete instances matching the 4.00×, 0.25× and 0.50× runtime cases exist and agree with the observed values. **Confirmed.**

The Z3 result concerns the mathematics of the conversion, not the Python, pandas or timely-beliefs implementation. The implementation's behaviour is shown by the runtime cases above.

An internal adversarial review, conducted read-only by a separate AI agent within VolMax Studio Lab, returned **VERIFIED WITH LIMITATIONS**. This was not an external independent review or peer review.

## Limits of these conclusions

- **Synthetic, documented cases.** Database reads were replaced by in-memory data with the same resampling behaviour. No live PostgreSQL database or HTTP endpoint was exercised.
- **One frozen version.** Results refer to commit `8d59a64c`. Later versions were not tested.
- **Narrow scope.** Only the input power-to-energy conversion in `PandasReporter.fetch_data` was examined. Nothing is claimed about the rest of FlexMeasures.
- **No production frequency.** How often affected configurations occur in real installations, and with what financial effect, was not established.
- **Not confirmed upstream.** Maintainers have not yet said whether they consider this behaviour intended.

## Contents

| Path | Content |
| --- | --- |
| `README.md` | This summary |
| `figures/01-energy-resolution-trap.png`, `.svg` | Headline figure |
| `data/verification-summary.json` | Case values and formal results (copied from frozen evidence) |
| `PROVENANCE.md` | Where the numbers come from |
| `RIGHTS.md` | Rights and attribution |
| `SHA256SUMS` | Package manifest |

## Attribution

FlexMeasures is developed by the FlexMeasures contributors under the Apache-2.0 license. This package contains no FlexMeasures source code. It names files, functions and a commit of the audited version to identify what was examined. Z3 is developed by Microsoft Research. Naming these projects does not imply endorsement by their authors.

---

VolMax Studio Lab d.o.o. · Independent Technical Verification · [www.volmax-studio.rs](https://www.volmax-studio.rs) · volmax.core@gmail.com
Copyright © 2026 VolMax Studio Lab d.o.o. All rights reserved. See [RIGHTS.md](RIGHTS.md).
