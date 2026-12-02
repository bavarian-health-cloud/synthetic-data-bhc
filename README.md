# synthetic-data-bhc

2,000 synthetic patient records in HL7 FHIR R4, one patient per file.

**All data in this repository is synthetic. It does not describe any real person.**

## Source

- **Generator:** [Synthea](https://github.com/synthetichealth/synthea), a synthetic patient generator.
- **Variant:** [medblocks/synthea_highmed](https://github.com/medblocks/synthea_highmed) (Apache-2.0), image digest `sha256:a4ccae9ffa84a2cddcc55aa1f36f216b14cc0704bf814e11a58eaaf1246e8d5a`.
- **Runs:** four runs of 500 patients with seeds 20261201 to 20261204. The runs returned 2,377 patients. The first 2,000 in generation order are included. No record was edited.

## Contents

| Path | Content |
|---|---|
| `data/patients/` | `patient-0001.json` to `patient-2000.json`, one FHIR transaction Bundle each, grouped in folders of 100 |
| `data/reference/` | Hospital and practitioner resources, one set per generator run. Load a run's reference files before its patients. |
| `manifest.csv` | Per file: patient id, run, seed, size in bytes, SHA-256 |
| `LICENSE` | Apache License 2.0 |

## Verify

```bash
shasum -a 256 -c <(awk -F, 'NR>1 {print $6"  "$1}' manifest.csv)
```

## Limitations

- Clinical content is simulated. It is not clinically validated and must not be used for patient care.
- Telephone numbers and identifiers are random and were not checked against any register.

## Licence

- **Data** (`data/`, `manifest.csv`): [Creative Commons Attribution 4.0 International](LICENSE-DATA) (CC-BY-4.0). Attribution: Bavarian Health Cloud GmbH, generated with Synthea (MITRE Corporation) via medblocks/synthea_highmed.
- **Code and documentation** (`README.md`): [Apache License 2.0](LICENSE).
