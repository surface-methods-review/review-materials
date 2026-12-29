# Materials for double-anonymized review

Code, data, model weights and archived numerical results for a study of surface-based rock-fragment measurement in blast muckpiles. The field observations are provided in local metric coordinates.

## Start here

1. Download [Review_Code_and_Results.zip](https://github.com/surface-methods-review/review-materials/releases/download/review-materials/Review_Code_and_Results.zip) (approximately 52 MB). Extract it and open `code/README.md`, `code/REPRODUCE.md` and `code/docs/VERIFICATION.md`.
2. From the extracted `code/` directory, run `python scripts/check_results.py`. This checks the deposited results without network inference or a GPU.
3. For a visual walkthrough, run `python scripts/visualize_results.py --output outputs/results.html` and open the HTML. For a rerun, choose the appropriate section of `code/REPRODUCE.md` and download the relevant inputs below.

## Downloads

| File | Contents | Use |
| --- | --- | --- |
| [Review_Code_and_Results.zip](https://github.com/surface-methods-review/review-materials/releases/download/review-materials/Review_Code_and_Results.zip) | Source code, settings, frozen measurements, masks, three validation crops and 888 annotations, CT-derived records, results and figures | Inspect results and rerun individual stages |
| [UAV_Training_Dataset.zip](https://github.com/surface-methods-review/review-materials/releases/download/review-materials/UAV_Training_Dataset.zip) | 10 de-identified source photographs, 39 training tiles, 7 training-time validation tiles, 46 polygon label files, mapping and configuration | Reproduce the training setup |
| [segmentation_checkpoint.pt](https://github.com/surface-methods-review/review-materials/releases/download/review-materials/segmentation_checkpoint.pt) | YOLO11m-seg review checkpoint; model tensor storage preserved | Run segmentation and field-window evaluation |
| [Study_DOM.zip](https://github.com/surface-methods-review/review-materials/releases/download/review-materials/Study_DOM.zip) | Study orthophoto and matching world file | Rebuild site measurements |
| [Validation_DOM.zip](https://github.com/surface-methods-review/review-materials/releases/download/review-materials/Validation_DOM.zip) | Separate validation orthophoto and matching world file | Inspect field-evaluation window locations |
| [BlockB.laz](https://github.com/surface-methods-review/review-materials/releases/download/review-materials/BlockB.laz) · [BlockY.laz](https://github.com/surface-methods-review/review-materials/releases/download/review-materials/BlockY.laz) | Registered study-area point clouds | Rebuild local geometric measurements |
| [SHA256SUMS.txt](https://github.com/surface-methods-review/review-materials/releases/download/review-materials/SHA256SUMS.txt) · [Model license](https://github.com/surface-methods-review/review-materials/releases/download/review-materials/SEGMENTATION_MODEL_LICENSE.txt) | File integrity and reuse terms | Check downloaded bytes and permissions |

## What can be checked

| Task | Inputs | Evidence to compare |
| --- | --- | --- |
| Archived numerical results | Code archive only | 113,082 candidate masks; 69,433 volume-estimable fragments |
| Segmentation evaluation | Bundled windows, annotations and checkpoint | 888 references; 854 coarse and 860 multiscale matches. For the 0.15–<0.25 m group, recall 197/220 to 209/220 and mean mask IoU 0.704 to 0.802 on 190 common matches. |
| CT calibration | Bundled 465 derived mesh records; external meshes for reconstruction | 69 test meshes; raw/constant/LightGBM MAPE 53.59%, 7.22%, 6.08% |
| Site geometry and volume | Study orthophoto, both point clouds and bundled masks/features | Representative geometry checks; raw, baseline and shift-trained totals 1,512.12, 1,035.90 and 1,580.49 m³ |
| Size-distribution replay | Bundled site features and calibration files | Maximum CDF gap 0.438 percentage points for the three tested schemes on the same fragment set |

The full-site rerun and full network retraining were not repeated as part of the representative verification. Training-time validation tiles are distinct from the three annotated field windows; four source photographs contributed tiles to both training/validation splits. Calibration results on the external closed CT meshes do not establish absolute field-volume accuracy.

## Data placement and reuse

Keep `DOM.tif` and `DOM.tfw` together. Extract the contents of `study_area/` into `code/data/study_site/`, put both LAZ files into `code/data/study_site/point_cloud/`, and keep the validation orthophoto in a separate directory. Put the model in `code/models/segmentation_checkpoint.pt`. Verify all assets against the [release checksums](https://github.com/surface-methods-review/review-materials/releases/download/review-materials/SHA256SUMS.txt). The original external CT meshes are available from [Zenodo](https://doi.org/10.5281/zenodo.14850374). Code and checkpoint are AGPL-3.0; field data and UAV training images and annotations are CC BY 4.0; see the bundled license notes and external attribution.
