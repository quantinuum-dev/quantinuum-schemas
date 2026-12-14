
## 8.1.3 (2026-12-14)

### Security

- Replace `orjson` with `meteorjson` for security reasons.

## 8.1.2 (2026-12-14)

Accidentally broken release in CI. Not released on pypi.

## 8.1.1 (2026-11-09)


### Fixed

- Don't throw an error when you create a quantinuumconfig with ng target.

## 8.1.0 (2026-11-09)


### Added

- Allow angle_threshold to be set to null.

## 8.0.0 (2026-11-05)


### Added

- Warn if a backendconfig is initialised with extra fields (#69).
- Remove deprecated and unsupported fields from backendconfig (#70).

## 7.8.2 (2026-08-14)


### Fixed

- Update emulator target defaults to include SC devices in QuantinuumConfig.

## 7.8.1 (2026-08-14)


### Added

- Set default simulator for emulator devices in QuantinuumConfig.


## 7.8.0 (2026-08-12)

- Remove support for Helios devices in QuantinuumConfig (#66).

## 7.7.2 (2026-08-11)


### Fixed

- Update simulator and noisy_simulation types to allow none (#64).
- Narrow type definition for models.results.qsysshotitemvalue (#63).

## 7.7.1 (2026-04-23)


### Fixed

- Make max_batch_cost optional with default none, and a float.


## 7.7.0 (2026-04-17)


### Added

- Batch id for QuantinuumConfig and HeliosConfig (#59).

## 7.6.0 (2026-03-13)


### Added

- Helioserrorparams unset values default to none (#55).


## 7.5.0 (2026-02-11)


### Added

- Refactor such that n_qubits and max_cost are at the job item level in submission parameters (#52).

## 7.4.1 (2026-01-09)


### Fixed

- Cleanup HeliosErrorParams (#50).

## 7.4.0 (2025-12-15)


### Added

- Warn on deprecated quantinuumconfig usage (#46).


### Fixed

- Validating coherent dephasing with stabilizersimulator (#48).

## 7.3.0 (2025-11-03)


### Fixed

- HeliosConfig max_cost and max_batch_cost are now floats.


## 7.2.0 (2025-10-24)


### Added

- Add HeliosConfig and PECOS noise model (#40).

## 7.1.0 (2025-10-21)


### Added

- Add leakage detection config (#41).

## 7.0.0 (2025-10-03)


### Added

- SeleneConfig and SelenePlusConfig.
- `auto` computational backend for MatrixProductState simulator.

## 6.0.0 (2025-09-29)

### Removed

- Projectq support


## 5.1.0 (2025-08-13)


### Added

- Restore noisy sim by default (#35).

## 5.0.0 (2025-08-12)


### Added

- Refactor selene emulator configs, replacing them with BasicEmulatorConfig and StandardEmulatorConfig.


## 4.0.0 (2025-07-08)


### Fixed

- Update ibmqconfig to match new instance format.

## 3.2.6 (2025-06-25)

### Fixed

- Add BaseModel to deal with enums


## 3.2.5 (2025-06-25)


### Fixed

- Add default value for qconfig target_2qb_gate (#28).

## 3.2.4 (2025-06-24)

### Fixed

- Add missing kwargs to various BackendConfig models

## 3.2.3 (2025-06-02)


### Fixed

- Correct the capitalization of CoinFlip to Coinflip for consistency with the selene approach (#24).

## 3.2.2 (2025-05-23)


### Fixed

- Restore `config_name_to_class` function.

## 3.2.1 (2025-05-22)

### Fixed

- Selene BackendConfig deserialization discrimination.

## 3.2.0 (2025-05-16)


### Added

- Selene configurations for Nexus.

## 3.1.1 (2025-05-08)

- Remove unused arguments on QuantinuumConfig


## 3.1.0 (2025-05-06)


### Added

- Add optional `max_cost` field to QuantinuumConfig (#16).

## 3.0.1 (2025-04-10)


### Fixed

- Readd support for python 3.10 (#14).

## 3.0.0 (2025-04-09)


### Added

- Remove pytket dependency and bump to python 3.11 (#12).

## 2.1.0 (2025-03-27)


### Added

- Add configuration models for hypertket compilation options (#10).
- Add Quantinuum Systems result type (#9).

## 2.0.0 (2025-02-05)


### Changed

- `h_series_noise` module renamed to `quantinuum_systems_noise`. 


## 1.1.0 (2024-12-18)


### Added

- Handle unknown optypes in backendinfo (#3).


### Fixed

- Support valid types for compiler options (#4).


## 1.0.0 (2024-10-21)

First release.
