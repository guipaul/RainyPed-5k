# RainyPed-5K: A Pedestrian Detection Dataset for Rainy Scenarios

> **中文版本 / Chinese version:** [README.md](README.md)

RainyPed-5K is a pedestrian detection dataset designed specifically for rainy-day scenarios. It contains **5,000 images** captured under diverse rain intensities, lighting conditions, and urban environments, with bounding-box annotations for pedestrian instances.

---

## 1. Overview

Rain is one of the most challenging conditions for autonomous driving, intelligent surveillance, and robotic perception. Rain streaks, water droplets on the lens, ground reflections, low illumination, and shape changes caused by umbrellas or raincoats can significantly degrade the performance of conventional pedestrian detectors.

RainyPed-5K was built to address these challenges. It focuses on **pedestrian detection in rainy weather**, covering various rain levels, day/night conditions, and typical urban scenes, with unified-format annotations. Potential use cases include:

- Training and evaluating pedestrian detectors under adverse weather
- Domain adaptation and robustness research for detection models
- Joint rain removal and detection methods
- Validation of algorithms for small and occluded objects

> ⚠️ **Note**: This is a dataset description template. Replace all fields marked `[TODO: ...]` with the actual values before publishing the repository. The split ratios, class definitions, and annotation rules below are suggested defaults and can be adjusted.

---

## Obtaining the dataset

The full dataset (5,000 images and annotations) is too large for a Git repository and is hosted on a dedicated dataset platform:

- Train: `https://huggingface.co/datasets/[TODO: username]/RainyPed-5K/resolve/main/rainyped_train.tar.gz`
- Val: `https://huggingface.co/datasets/[TODO: username]/RainyPed-5K/resolve/main/rainyped_val.tar.gz`
- Test: `https://huggingface.co/datasets/[TODO: username]/RainyPed-5K/resolve/main/rainyped_test.tar.gz`
- Checksums: `https://huggingface.co/datasets/[TODO: username]/RainyPed-5K/resolve/main/SHA256SUMS.txt`

Run `sha256sum -c SHA256SUMS.txt` after downloading to verify integrity. This GitHub repository contains code, sample annotations and documentation only.

> For upload strategies, platform limits and step-by-step instructions, see [UPLOAD_GUIDE.md](UPLOAD_GUIDE.md); for the concrete upload flow tailored to this dataset's 2.3 GB size, see [UPLOAD_2.3GB.md](UPLOAD_2.3GB.md); for uploading the test / train / val folders separately to GitHub Releases, see [UPLOAD_FOLDERS.md](UPLOAD_FOLDERS.md); for step-by-step instructions in Windows + Git Bash, see [UPLOAD_GITBASH.md](UPLOAD_GITBASH.md).

---

## 2. Dataset Statistics

| Item | Description |
| --- | --- |
| Total images | 5,000 |
| Task | Object detection (pedestrian) |
| Number of classes | 1: `pedestrian` |
| Total bounding boxes | `[TODO: fill in]` |
| Image resolution | `[TODO: e.g., 1920x1080 / 640x480, or varying]` |
| Data source | `[TODO: e.g., self-collected / filtered from public datasets / web-crawled, with license details]` |
| Capture devices | `[TODO: e.g., vehicle camera, fixed surveillance, handheld]` |
| Collection period | `[TODO: fill in]` |

### 2.1 Scene and condition distribution (fill in with actual counts)

| Dimension | Categories | Images | Ratio |
| --- | --- | --- | --- |
| Rain intensity | Light / Moderate / Heavy | `[TODO]` | `[TODO]` |
| Time of day | Day / Dusk / Night | `[TODO]` | `[TODO]` |
| Scene | Street / Intersection / Crosswalk / Campus / Parking lot, etc. | `[TODO]` | `[TODO]` |
| Viewpoint | Vehicle front view / Surveillance / Handheld | `[TODO]` | `[TODO]` |

### 2.2 Split

Default split: **7:2:1** (modify if needed):

| Split | Images | Purpose |
| --- | --- | --- |
| `train` | 3,500 | Model training |
| `val` | 1,000 | Hyperparameter tuning and in-training validation |
| `test` | 500 | Final evaluation (recommended to use only once) |

> If a different split is used, update the paths in `data.yaml` accordingly.

---

## 3. Directory Structure

```text
RainyPed-5K/
├── README.md                 # Chinese documentation
├── README_en.md              # English documentation
├── UPLOAD_GUIDE.md           # Large-dataset upload guide
├── UPLOAD_2.3GB.md           # Step-by-step for the 2.3 GB dataset
├── UPLOAD_FOLDERS.md         # Upload the three folders separately
├── LICENSE
├── data.yaml                 # YOLO-format dataset configuration
├── images/
│   ├── train/                # 3,500 training images
│   ├── val/                  # 1,000 validation images
│   └── test/                 # 500 test images
├── labels/
│   ├── train/                # .txt annotations matching images/train
│   ├── val/
│   └── test/
├── annotations/              # Optional: VOC XML / COCO JSON
│   └── instances_test.json
└── scripts/
    └── split_dataset.py      # Optional: dataset split script
```

Each image `images/<split>/<image_id>.jpg` has a corresponding annotation file `labels/<split>/<image_id>.txt`.

---

## 4. Annotation Format

### 4.1 YOLO format (default)

Each line represents one pedestrian:

```text
<class_id> <x_center> <y_center> <width> <height>
```

- `class_id`: class index, `0` for all pedestrians
- `x_center, y_center, width, height`: normalized to `[0, 1]` relative to image width/height

**Example**: for a 640x480 image with a bounding box from (120, 80) to (280, 400):

```text
0 0.312500 0.500000 0.250000 0.666667
```

Computed as: `x_center = 200/640`, `y_center = 240/480`, `width = 160/640`, `height = 320/480`.

### 4.2 Annotation rules (suggested; adjust to actual policy)

- Annotate only pedestrians with a visible height of at least `[TODO: e.g., 20]` pixels.
- For occluded pedestrians, label the visible region; heavily occluded instances (visible ratio < `[TODO: e.g., 30%]`) may be skipped.
- Do not annotate pedestrian-like figures on posters, billboards, or statues.
- Riders of bicycles/e-bikes: `[TODO: specify "included" or "excluded"]`.
- Bounding boxes should tightly fit the pedestrian outline, `[TODO: state whether umbrellas are included]`.

### 4.3 Quality control

Double annotation is recommended: randomly re-annotate `[TODO: e.g., 10%]` of images and require a box IoU of at least `[TODO: e.g., 0.8]`; disagreements are resolved by a third reviewer.

---

## 5. Usage

### 5.1 `data.yaml`

```yaml
path: ./RainyPed-5K
train: images/train
val: images/val
test: images/test

nc: 1
names:
  0: pedestrian
```

### 5.2 Training example (Ultralytics YOLO)

```bash
pip install ultralytics
```

```python
from ultralytics import YOLO

model = YOLO("yolov8n.pt")
model.train(data="data.yaml", epochs=100, imgsz=640)
metrics = model.val(data="data.yaml", split="test")
print(metrics.box.map50, metrics.box.map)
```

### 5.3 Conversion to COCO format (optional)

If COCO-style evaluation is needed, use the conversion script in `scripts/` (`[TODO: script name and usage]`) to generate `annotations/instances_{split}.json`.

---

## 6. Evaluation Metrics and Baselines

Recommended metrics:

- `Precision`, `Recall`
- `mAP@0.5`
- `mAP@0.5:0.95`

**Baseline results** (fill in with your own experiments):

| Model | Input size | mAP@0.5 | mAP@0.5:0.95 | Notes |
| --- | --- | --- | --- | --- |
| YOLOv8n | 640 | `[TODO]` | `[TODO]` | Evaluated on the test split |
| Faster R-CNN | — | `[TODO]` | `[TODO]` |  |
| `[TODO]` |  |  |  |  |

---

## 7. Limitations

- The dataset is limited in scenes and capture devices; generalization to extreme rain, unlit nighttime, or snowy conditions remains unverified.
- Rain intensity levels are manually judged and may contain subjective variation.
- Some targets are motion-blurred, causing minor pixel-level annotation errors.
- No video/temporal information is provided, so tracking-based methods are not supported.

---

## 8. License and Citation

### License

`[TODO: choose one and state it here]`

- `CC BY 4.0`: permits any use, including commercial use, with attribution.
- `CC BY-NC-SA 4.0`: non-commercial use only; derivatives must share the same license.

> If images originate from public datasets or third-party platforms, state the original license terms and the basis for redistribution here to avoid infringement.

### Citation

```bibtex
@misc{rainyped5k_2026,
  title  = {RainyPed-5K: A Pedestrian Detection Dataset for Rainy Scenarios},
  author = {[TODO: authors]},
  year   = {2026},
  url    = {https://github.com/[TODO: username]/RainyPed-5K}
}
```

---

## 9. Changelog

| Version | Date | Description |
| --- | --- | --- |
| v1.0 | 2026-12-14 | Initial release: 5,000 images with pedestrian bounding boxes |

---

## 10. Feedback and Contributions

- Found a wrong annotation or image? Please open an **Issue** with the file name and a description.
- Contributions of conversion scripts, baseline results, or documentation improvements via **Pull Request** are welcome.
- Contact: `[TODO: email, optional]`.

---

## Pre-upload Checklist

- [ ] Replace all `[TODO: ...]` placeholders
- [ ] Verify that image and annotation file names match one-to-one
- [ ] Ensure LICENSE is consistent with image source licenses
- [ ] Check file sizes and repository capacity (use Git LFS for large files)
- [ ] Exclude temporary files and caches in `.gitignore`
- [ ] Run the `data.yaml` example locally to verify paths
