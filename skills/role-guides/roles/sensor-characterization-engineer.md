# Role guide: Sensor characterization engineer

Assistive only; never contact candidates, set comp or pass marks, use protected-characteristic signals, ask about past pay, or give legal advice. Boundary: `role-guides` covers what is unique to one role; shared field knowledge lives in the matching domain skill.

## What the role really is
- Measures how a sensor behaves across process, voltage and temperature (PVT) and across physical stimuli. The results set datasheet limits and production guardbands (AEC-Q003 Rev-A, 2013, for integrated circuits) and the calibration and compensation models.
- Splits into two tracks: component-level (wafer probers, eval boards, correlation between the bench and automated test equipment, ATE) and system-integrated (wearables, vehicles, or modules where housing stress, contact force, and ambient coupling dominate).
- Modality-specific stimulus chains create the real ramp wall: radiometric integrating spheres and photon transfer for CMOS/optical (EMVA 1288, 2021), rate tables and shakers for inertial MEMS (IEEE Std 1293-2018 for accelerometers; IEEE Std 952-2020, written for fiber optic gyros, for rate-table and Allan variance methods), dew-point references and dwell loops for humidity/gas, or shielded low-frequency setups for magnetic sensor noise.
- Title confusion: "Validation," "Design Evaluation," and "Test & Characterization" blur across employers. Separate analytical corner characterization (mapping distributions and margins) from functional pass/fail verification and high-volume ATE throughput optimization.

## Adjacent and alternative roles
- Product and semiconductor applications engineers who built bench evaluation setups, ran bench-to-ATE correlation, and isolated silicon-vs.-fixture anomalies convert well.
- Calibration-lab and test-and-measurement instrument engineers bring GUM uncertainty budgeting (JCGM 100:2008) and traceable reference-standard rigor, though they may need ramp time on multi-lot PVT productization.
- High-volume ATE test engineers can convert if they have owned physical stimulus design and continuous corner mapping rather than pass/fail test-time optimization alone.
- Experimental physics or optics PhDs fit novel metrology and new transducer physics; for multi-lot productization and ATE correlation, BS/MS bench engineers with repeatable corner-lot habits often ramp faster.

## Where to source and the signals that matter
- Standards and frameworks that signal real metrology depth: JCGM 100:2008 (GUM Type A vs. Type B uncertainty), JCGM 200:2012 (VIM definitions), EMVA 1288 (photon transfer, PRNU/DSNU), IEEE Std 952 and 1293 (Allan variance), and AEC-Q003 Rev-A (matrix lots, ANOVA, Cpk, guardbands).
- Technical venues: International Image Sensor Workshop (IISW), IEEE MEMS, and IEEE SENSORS (look for papers owning experimental testbeds, not only device simulation).
- Concrete bench-craft signals: low-level guarding, shielding, Kelvin 4-wire sensing, lock-in or DC-reversal cancellation of thermoelectric EMFs, and instrument-control scripts that log the full setup with the data.
- Calibration-boundary clarity: owns physical error decomposition and compensation-model derivation, and can isolate whether a fault lives in the transducer, analog front end, or firmware API.

## What's commonly mistaken
- Confusing automated sweeping with valid metrology: automation without reference-plane checks, calibration traceability, and metadata logging just collects biased data faster.
- Over-indexing on automation-software polish over measurement physics and circuit intuition: instrument scripting is faster to teach on the job than separating the physics of the device under test (DUT) from parasitics and ambient coupling.
- Assuming calibrated instruments guarantee unbiased readings: unmodeled thermal gradients, thermoelectric EMFs, fixture losses, and inactive-site crosstalk can dominate bias even with in-cal gear.
- Applying generic reliability stress profiles blindly to exposed sensors (for example, unrated temperature/humidity or flux-submersion steps on capacitive humidity or unencapsulated MEMS elements), corrupting baseline characterization.
- Treating every ATE retest as a red flag: governed unit retest handles real socket/handler contact false fails; the actual risk is silent, unlogged "test until pass" retrying.

## How the loop should differ
- Clarify component-level vs. system-integrated scope and primary stimulus modality before the technical loop so exercises test the right physics.
- Replace generic algorithm coding with a live noisy-dataset and metrology-safe automation review (extracting physical parameters, spotting outliers, checking metadata and false-pass guards).
- Favor short, structured live troubleshooting (fixture/uncertainty teardown or anomalous-plot critique) over lengthy unpaid take-home assignments, which can drive away experienced bench engineers.
- Test boundary fault-isolation explicitly: prove whether an error stems from sensor drift, fixture/ambient coupling, compensation math, or firmware configuration.

## Role-unique questions or exercises
- **Uncertainty budget build:** write the measurement equation for characterizing sensor sensitivity against a reference standard; separate Type A and Type B terms, flag correlated errors, and compute combined and expanded uncertainty (JCGM 100:2008).
- **DUT vs. fixture/ambient isolation:** given an intermittent offset or mains-frequency pickup on microvolt-level readings, design a single-variable isolation sequence (known-good unit swap, guarding, Kelvin 4-wire, DC reversal or lock-in bandwidth) to prove whether the signature follows the unit or the station.
- **Modality-specific plot critique:** walk through an anomalous Photon Transfer Curve (mean-variance vs. log-log slope disagreement, two-frame FPN subtraction; Janesick, 2007; EMVA 1288, 2021), an Allan deviation plot (slope regimes, and whether unexplained noise comes from the test setup; IEEE Std 952-2020), or an RH hysteresis-vs.-permanent-drift dwell loop.
- **Bench-to-ATE guardbanding:** design a gauge repeatability and reproducibility (GR&R) study and correlation sample to set +25 °C ATE screening limits from -40 °C to +125 °C bench data without needlessly killing yield (AEC-Q003 Rev-A, 2013).
- **Example (Northwind Devices, fictional wearables maker):** for a system-level optical heart-rate (PPG) sensor characterization engineer, share a noisy 30-minute wrist-sensor CSV with two contact-force steps and indoor lighting flicker; run a 30-minute live session to separate ambient-light from contact-pressure artifacts (Fine et al., 2021), sketch a Type A/B uncertainty budget, and define the fixture checks before blaming the photodiode.

## Red flags
- Conflates accuracy, bias, precision, repeatability, and reproducibility (for example, calling short-term standard deviation "accuracy").
- Quotes raw instrument digits as ground truth without checking calibration state, reference planes, fixture losses, or noise floor.
- Hides bench marginality behind silent, unlogged retries instead of tracking failure rates and separating socket/fixture faults from DUT behavior.
- Reports single nominal-unit numbers instead of PVT/process-corner distributions and worst-case failure corners.
- Blames silicon or the transducer immediately without disabling inactive test sites, swapping cables/fixtures, or checking thermal and EMI coupling.

## Sources
- Technical standards (cited here only): JCGM 100:2008, *Guide to the Expression of Uncertainty in Measurement (GUM)* (2008); JCGM 200:2012, *International Vocabulary of Metrology (VIM)*, 3rd ed. (2012); EMVA, *EMVA Standard 1288*, Release 4.0 Linear and General (2021); IEEE Std 952-2020, *IEEE Standard for Specifying and Testing Single-Axis Interferometric Fiber Optic Gyros* (2020); IEEE Std 1293-2018, *IEEE Standard Specification Format Guide and Test Procedure for Linear Single-Axis, Nongyroscopic Accelerometers* (2018); Automotive Electronics Council, *AEC-Q003 Rev-A* (2013).
- Books and studies (also in `docs/SOURCES.md`): James R. Janesick, *Photon Transfer* (2007); Jesse Fine et al., "Sources of Inaccuracy in Photoplethysmography for Continuous Cardiovascular Monitoring", *Biosensors* 11(4):126 (2021).
