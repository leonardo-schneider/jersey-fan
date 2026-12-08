# Can you recognize the club from the shirt?

**Deep Learning Final Project · Leonardo Schneider**

Recognizing which of eight football clubs a fan is wearing, from a single photo, with transfer learning.

| Model (same train / validation / test images) | Test accuracy | Test macro F1 |
|---|---:|---:|
| Majority class | 12.4% (25/201) | 0.028 |
| Gaussian Naive Bayes on RGB color histograms | 29.4% (59/201) | 0.260 |
| **Benchmark:** logistic regression on RGB color histograms | 38.3% (77/201) | 0.361 |
| **Deep learning:** EfficientNet-B0, fully fine-tuned | **82.1% (165/201)** | **0.823** |

* The CNN more than doubles the benchmark's macro F1 on 201 independently collected test photos: **+0.46, bootstrap 95% CI +0.40 to +0.53**.
* Half of the 36 test errors (18) are confusions inside the red-shirt group: Manchester United, Liverpool and Bayern. Liverpool predicted as Bayern is the most common error (8).
* Answering only its 50% most confident photos, the model is right 98.0% of the time; at 75% coverage, 94.7%.

**Presentation:** [`docs/presentation/Jersey_Club_Recognition_Final_Presentation.pptx`](docs/presentation/Jersey_Club_Recognition_Final_Presentation.pptx)
**Full analysis (executed):** [`notebooks/final_project.ipynb`](notebooks/final_project.ipynb)
**Literature review:** [`LITERATURE_REVIEW.md`](LITERATURE_REVIEW.md)

---

## 1. Problem

Supervised image classification: one photo in, one of eight clubs out.

Clubs: Real Madrid, FC Barcelona, Paris Saint-Germain, Manchester United, Liverpool, AC Milan, Inter Milan, Bayern Munich.

Main metric: **macro F1**, so every club counts equally (the training set is imbalanced about 2.1 : 1).

Intended uses, all with opt-in photos: fan-engagement features (tag the fan's club at a matchday booth or app), merchandising analytics (share of each club's shirts in a fan zone) and sponsor reporting.

## 2. Data

The dataset was assembled for this project, not downloaded ready-made.

| Source | Images kept | Processing |
|---|---:|---|
| Wikimedia Commons API (8 "Supporters of …" categories + text queries) | 4 of 242 candidates | License and attribution checked per file (`src/jersey_fan/acquisition/`) |
| Club image archives (original + "extra" ZIPs) | 3,650 | Integrity audit, SHA-256 dedup, visual review |
| Pinterest archive | 317 of 340 | Visual screening, 23 removed |
| Targeted top-ups for weaker clubs | 3,136 | Audit; 3 over the pixel cap removed |
| Hand-reviewed fan torso crops | 83 | Manually cropped and labeled |
| **Independent test archive** (`jersey-test-set.zip`) | **201** | Collected separately; hash-checked against all training data |

Every image passes a decode check, a 40-megapixel safety cap, exact-duplicate removal by SHA-256 and a leakage check. Archive images carry **weak labels** taken from their folder name; the 83 crops are hand-verified.

**Final split** (`data/manifests/final_split.csv`):

| Split | Images | Use |
|---|---:|---|
| Train | 6,454 | Weak archive pool (90%, stratified, seed 2026) + 61 reviewed crops |
| Validation | 710 | Model and hyperparameter selection only |
| Test | 201 | Independent archive, **scored once** after every choice was frozen |
| Reviewed extra | 22 | Hand-verified crops, reported separately (CNN 18/22, benchmark 10/22) |

No image's exact bytes appear in more than one split.

**Preprocessing:** letterbox (pad, not crop) to 224×224, because 75% of images are landscape · ImageNet normalization · random horizontal flip, small shifts and mild color jitter (training only).

> The raw images are **not included** in this repository: they are web-collected photos of people, used for classroom purposes only. The manifests record every image's source, label and SHA-256 hash.

## 3. Models

**Benchmark (traditional ML).** 48 features: a 16-bin histogram for each of the R, G and B channels. Logistic regression with class-balanced weights, `C = 1.0` chosen on validation. Majority class and Gaussian Naive Bayes are reported as floors.

**Deep learning.** EfficientNet-B0 pretrained on ImageNet, all layers fine-tuned (4.0M parameters), dropout 0.3, 8-way softmax.

Fixed for every run: class-weighted cross-entropy · AdamW, weight decay 1e-4 · batch 32 · mixed precision · up to 10 epochs, early stopping with patience 3 · seed 2026.

**Hyperparameter search** (manual grid, selected on validation macro F1 only):

| Configuration | Learning rate | Trainable params | Best epoch | Val. macro F1 |
|---|---:|---:|---:|---:|
| ResNet-18, classifier head only | 1e-3 | 0.004M | 7 | 0.632 |
| ResNet-18, last block | 3e-4 | 8.4M | 10 | 0.854 |
| ResNet-18, last block | 1e-4 | 8.4M | 8 | 0.853 |
| ResNet-18, full network | 1e-4 | 11.2M | 6 | 0.890 |
| ResNet-18, full network | 3e-5 | 11.2M | 10 | 0.892 |
| ResNet-18, full network, no dropout | 1e-4 | 11.2M | 8 | 0.886 |
| **EfficientNet-B0, full network (selected)** | **3e-4** | **4.0M** | **8** | **0.902** |

How deep to fine-tune mattered most: a frozen backbone tops out at 0.63; fine-tuning everything reaches about 0.89–0.90. Per-run settings and epoch histories are in `runs/final/<config>/run.json`.

## 4. Results

On the 201 test photos (`notebooks/final_project.ipynb`, section 5):

| Club | Benchmark F1 | CNN F1 | Test photos |
|---|---:|---:|---:|
| Real Madrid | 0.627 | 0.931 | 28 |
| Barcelona | 0.348 | 0.837 | 24 |
| PSG | 0.359 | 0.920 | 25 |
| Manchester United | 0.364 | 0.846 | 25 |
| Liverpool | 0.267 | 0.652 | 25 |
| AC Milan | 0.000 | 0.870 | 25 |
| Inter Milan | 0.591 | 0.894 | 24 |
| Bayern Munich | 0.333 | 0.633 | 25 |

Cost: about 8.7 minutes of training on an RTX 4050 laptop GPU and about 17 ms per image at inference.

**Error analysis.** 36 errors in total; 18 fall inside the Manchester United / Liverpool / Bayern group, where the base color is the same and the deciding crest and sponsor are small. Away kits are the second pattern (for example a white Inter away shirt read as Real Madrid), because the training data is mostly home kits.

**Interpretation.** Grad-CAM heat maps sit on the chest and crest, not the face or the crowd, for both correct and wrong predictions. Confidence is usable for routing: 98.0% accuracy on the 50% most confident photos, 94.7% on the 75% most confident.

Figures used in the presentation: `reports/final_deck_figures/`.

## 5. Limitations and future work

* About 99% of training labels are weak (folder names); some images show players or product shots rather than fans.
* Near-duplicates and the same person or event across train and validation are not fully ruled out (exact duplicates are).
* 201 test photos is about 25 per club, so per-club scores have wide intervals.
* Mostly home kits; away, third and retro kits are under-represented.
* Closed set: any shirt is forced into one of the eight clubs.

Next steps: collect away and third kits; detect and crop the torso before classifying; try a higher input resolution for crest detail; add an "other / unknown" option; try noisy-label training methods.

## 6. Repository layout

```
notebooks/final_project.ipynb   Executed submission notebook (all sections, outputs included)
src/jersey_fan/                 Package: acquisition, dataset, modeling, verify, demo
  modeling/final_pipeline.py    Final split, image cache, training, prediction, Grad-CAM
scripts/
  final_build_cache.py          Build the final split and decode images into runs/final_cache/
  final_train_grid.py           Train the seven-configuration grid
  build_final_notebook.py       Generate notebooks/final_project.ipynb
  build_deck_figures.py         Render the presentation figures
  (other scripts)               Earlier data audits and exploratory pilots
runs/final/<config>/run.json    Settings, epoch history and validation scores per configuration
runs/final/efficientnet_b0_full_lr3e-4/weights.pt   Selected model weights (16 MB)
data/manifests/                 Image manifests and the final split (no images)
reports/                        EDA, modeling and QA reports; presentation figures
tests/                          pytest suite for the data and evaluation contracts
docs/presentation/              Final presentation (.pptx)
LITERATURE_REVIEW.md            Related work and positioning
STATUS.md, CHECKPOINT.md, DECISIONS.md, docs/development_log.md
                                Development history, including the pilot stages
```

## 7. Reproducing the results

Python 3.11 with a CUDA GPU (developed on an RTX 4050 laptop GPU, Windows).

```bash
python -m venv .venv
.venv\Scripts\activate                     # Windows; use source .venv/bin/activate elsewhere
pip install torch==2.11.0 torchvision==0.26.0 --index-url https://download.pytorch.org/whl/cu130
pip install -r requirements-notebook.txt nbconvert   # requirements-notebook.txt includes requirements.txt
```

The image archives are not in the repository. With the archives in `train_pic/` and the test archive at `~/Downloads/jersey-test-set.zip` (paths set in `src/jersey_fan/modeling/final_pipeline.py`):

```bash
python scripts/final_build_cache.py        # split + decode once into runs/final_cache/
python scripts/final_train_grid.py         # train the grid (about 1 hour total on the GPU above)
python scripts/build_final_notebook.py
python -m nbconvert --to notebook --execute --inplace notebooks/final_project.ipynb
python scripts/build_deck_figures.py reports/final_deck_figures
```

Only the selected EfficientNet-B0 weights are committed. Training skips any configuration whose `run.json` already exists, so the notebook reuses the saved grid results and needs only the selected model's weights; delete a `runs/final/<config>/` folder to retrain it. Tests: `python -m pytest tests`.

## 8. Project history

The project started from an 83-photo hand-reviewed pilot (validation macro F1 0.29 for the color baseline, 0.49 for ResNet-18), moved through weak-label experiments, and reached 67.7% test accuracy with an earlier ResNet-18 protocol before the final pipeline above. The 14-image pilot validation set was too noisy to choose models, which is why the final pipeline uses a 710-image validation set. Details: appendix A of the presentation, `STATUS.md` and `docs/development_log.md`.
