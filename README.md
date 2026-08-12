COdet-Open

COdet-Open is the release repository for the COdet multi-sensor *Camellia oleifera* orchard-perception image collection. It hosts documentation, manifests, split definitions, calibration metadata, baseline code, and small reproducible examples. The complete image and annotation archive belongs in a DOI-backed repository and can be linked here after approval.

## Release Status

The repository is a pre-release scaffold. The manuscript reports 8,200 retained files, including 6,000 RGB images, 1,200 thermal images, and 1,000 depth images. These values require reconciliation against the release manifest before version `1.0.0`.

## Partial Public Release

The recommended first public version is `COdet-Sample v0.1`, not the full archive. It should contain only author-approved, non-sensitive RGB examples, matching labels, a sample manifest, a data card, and a minimal loader or visualization script. The sample release demonstrates format and annotation conventions. It is not a benchmark test set and must not contain images from a held-out evaluation split.

Read [`docs/PARTIAL_RELEASE_GUIDE.md`](docs/PARTIAL_RELEASE_GUIDE.md) before adding any image or annotation file. The guide defines the approval gate, the public repository layout, the required metadata, and the GitHub/DOI division of responsibility.

Do not use the current repository as a benchmark until all of the following artifacts are released:

- `metadata/retained_files_manifest.csv`
- `metadata/annotation_inventory.csv`
- `metadata/pairs_manifest.csv`
- `metadata/splits/group_disjoint_v1.csv`
- Calibration and registration files with a quality report
- Versioned baseline code and raw evaluation outputs
- A licence and a DOI-backed archive

For a partial sample release, do not claim that the above benchmark artifacts are complete.

## Evidence Freeze Workflow

Keep the raw release candidate outside this repository at:

```text
../COdet_data_work/
  images/
  labels/
  calibration/
  provenance/
  experiment_logs/
```

The directory must contain a read-only copy of the final release candidate. Do not modify images or labels after generating hashes. First build `metadata/retained_files_manifest.csv`, then complete its provenance, pairing, calibration, and split columns. Export `metadata/annotation_inventory.csv` from the frozen labels and `metadata/pairs_manifest.csv` from the pairing records. Finally run `tools/validate_release_metadata.ps1`; its summary provides the counts and integrity checks required to update the manuscript.

Example validation command:

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File tools/validate_release_metadata.ps1 `
  -RetainedManifestPath metadata/retained_files_manifest.csv `
  -AnnotationInventoryPath metadata/annotation_inventory.csv `
  -PairsManifestPath metadata/pairs_manifest.csv `
  -ReportPath metadata/validation_report.json
```

## Planned Layout

```text
COdet-Open/
  DATA_CARD.md
  CITATION.cff
  metadata/
  splits/
  calibration/
  code/
  examples/
  sample/
  docs/
```

## Citation

Do not cite this unreleased scaffold. The final dataset citation, version, authorship, licence, and DOI will appear in `CITATION.cff` at release. A sample-only release must identify itself as `COdet-Sample` and must not reuse the citation of a future full dataset release.

## Licence

No licence has been selected. No material in this directory is released for reuse until the project owners add an approved licence. Data, code, and documentation may require different licences.

