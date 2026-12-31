# Materials for double-anonymized review

This repository provides review materials for a study that uses UAV orthophotos and registered point clouds to measure exposed rock fragments in blast muckpiles. The analysis compares aggregate volume and volume-weighted size distributions under three weighting schemes applied to the same set of fragments.

All downloads are listed on the [review release page](https://github.com/surface-methods-review/review-materials/releases/tag/review-materials).

## Start here

- **Check the reported results.** Download and extract the [code and results bundle](https://github.com/surface-methods-review/review-materials/releases/download/review-materials/Review_Code_and_Results.zip). From the extracted `code/` directory, run `python scripts/check_results.py`. This checks the supplied results without running network inference or requiring a GPU.
- **Rerun the segmentation evaluation.** Use the three annotated field windows in the code bundle and download the segmentation checkpoint. The UAV training dataset contains the source photographs, tiles and labels used to train the segmentation model.
- **Recalculate site measurements.** Use the study-area orthophoto, both registered point-cloud blocks and the masks in the code bundle. The separate validation orthophoto shows where the annotated evaluation windows are located.
- **Choose a reproduction task.** Open `code/REPRODUCE.md` for dependencies and commands and `code/docs/VERIFICATION.md` for the checks performed. To browse the saved results, run `python scripts/visualize_results.py --output outputs/results.html` and open the resulting HTML file.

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

Verification includes checks of the archived outputs and representative reruns. The field segmentation evaluation uses three partially annotated windows from a separate muckpile. The segmentation training and training-time validation sets share four source photographs, with distinct tiles assigned to the two splits. Independent measurements of complete field fragment volumes would be needed to assess the absolute accuracy of the field estimates.

## Data placement and reuse

Keep `DOM.tif` and `DOM.tfw` together. Extract the contents of `study_area/` into `code/data/study_site/`, put both LAZ files into `code/data/study_site/point_cloud/`, and keep the validation orthophoto in a separate directory. The study orthophoto and point clouds share a local metric coordinate system. The validation orthophoto has its own local coordinate system. Put the model in `code/models/segmentation_checkpoint.pt`. Verify all assets against the [release checksums](https://github.com/surface-methods-review/review-materials/releases/download/review-materials/SHA256SUMS.txt). The original external CT meshes are available from [Zenodo](https://doi.org/10.5281/zenodo.14850374). Code and checkpoint are AGPL-3.0; field data and UAV training images and annotations are CC BY 4.0; see the bundled license notes and external attribution.
