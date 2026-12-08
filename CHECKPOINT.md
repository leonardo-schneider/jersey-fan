# Restart checkpoint

## Latest — executed notebook for recent work

The executed notebook at notebooks/current_results_2026_11_24.ipynb now consolidates the November 23–24 ZIP intakes, model and training-score comparisons, and the exploratory 150-image scene test. All six code cells executed without errors and the notebook embeds no private photos. The original main notebook retains its saved training outputs and links to this continuation. Regenerate the new notebook source with scripts/build_current_results_notebook.py, then execute it with the Jersey Fan GPU kernel; heavy GPU retraining is disabled by default in the notebook.

## Latest — 2026-11-24 exploratory 150-image scene test

After prior quarantine of 24/200 external ZIP entries and a fresh exact hash/URL check against the expanded training pool, a fixed stratified 150-image subset was scored once with the saved ResNet-18. Result: 71/150 accuracy (47.3%), macro F1 0.442. The images mostly show stadiums, flags and crowds rather than fan jersey torsos; this is a scene-level stress test, not final jersey accuracy. See `reports/modeling/external_test_150.md` and frozen selection/predictions in `reports/modeling/`.

## Latest — 2026-11-24 seven-ZIP model comparison

Seven new ZIPs contributed 2,626 eligible weak player images (2,628 entries; two over the pixel cap), bringing the weak pool to 7,103. Best saved ResNet-18: 8/14 validation, macro F1 0.625; EfficientNet-B0 frozen feature probe plus logistic regression: 8/14, macro F1 0.508. The ResNet F1 increase did not add a correct prediction; it removed a false Barcelona prediction. All 38 tests passed, artifacts reloaded, and test photos remained untouched. See `reports/modeling/red_psgmilan_model_comparison.md`.

## Latest — 2026-11-24 top-up ZIPs

Two supplied top-up ZIPs contain 511 images; one PSG file exceeds the decoder pixel cap. The 510 eligible player photos joined the exploratory weak pool (4,477 weak rows total). A two-epoch ResNet-18 GPU fine-tune scored 8/14 validation and macro F1 0.600 in both epochs, with the same predictions as the previous Pinterest model. No improvement was measured and no test image was evaluated. See `reports/modeling/topup_players_pilot.md`; checkpoint reload and boundary verification passed, as did 38/38 host tests.

## Latest — 2026-11-23 Pinterest intake

The new 340-image Pinterest ZIP is hardlinked into `train_pic/`, indexed without extraction, and screened via contact sheets. The exploratory weak-label pool gained 317 rows; 23 obvious unsuitable or repeated frames were excluded. A two-epoch CUDA last-block fine-tune from the prior filtered checkpoint scored 8/14 validation, macro F1 0.600, unchanged from the previous best. No test image was scored. `scripts/verify_pinterest_pilot.py` passed checkpoint, hash, prediction, and test-isolation checks; the host suite passed 38/38. See `reports/modeling/pinterest_screened_pilot.md`. Remaining work for a final result: source/person/event evidence, a defensible grouped split, and one-time test evaluation.

A follow-up emphasizing the reviewed event crops over the Pinterest pool scored 8/14 validation, macro F1 0.583. It changed only one validation prediction, which remained wrong. The quick weighting change did not improve the model; see the follow-up section of the modeling report.

## Latest — 2026-11-16 filtered GPU notebook

Agents resumed and recovered the completed broad all-ZIP padded run: 3,681 weak ZIP images + 61 reviewed train crops; best 14-image validation macro F1 0.308. The separate executed `notebooks/weak_label_tuning.ipynb` ran a filtered last-block follow-up with 3,650 weak images and reviewed crops repeated 16 times; best epoch 2 gave **8/14 validation accuracy, macro F1 0.600**. These are exploratory because person/event groups remain unknown and the validation set is tiny; internal test rows were not scored. Read `reports/modeling/weak_filtered_tuning.md`, `reports/qa/filtered_tuning_qa.md` and latest `STATUS.md`. Filtered independent QA passed 38/38 host tests, 83-row integrity, checkpoint reload, validation metrics and test-isolation checks. The next useful work is source/person/event evidence and more reviewed fan crops, followed by a defensible split and one-time test evaluation.

## Latest — 2026-11-14 extra ZIPs

Open `notebooks/fan_jersey_classifier.ipynb` with the project `.venv` `Jersey Fan GPU` kernel, or regenerate with `python scripts/build_notebook.py` and execute it again. Eight new `*-extra.zip` archives are hardlinked from Downloads into `train_pic/`; keep both links and originals, and do not extract the full set. The pending index is `data/manifests/extra_archive_index.csv` (1,600 images, 200/club, two oversized PSG images). Thirteen lead-reviewed crops were promoted by `python scripts/promote_extra_pilot.py`, yielding 83 approved rows. `python scripts/extend_exploratory_split.py` preserves the v1 validation/test IDs and assigns new rows to exploratory train (61/14/8). Both commands reran idempotently. The notebook ran baseline and ResNet-18 on GPU; v2 validation is 3/14, F1 0.292 versus 6/14, F1 0.488, respectively. These are exploratory and no test rows were scored. QA: 37/37 tests, source/crop integrity pass, checkpoint reload pass. Read `reports/modeling/exploratory_extra_v2.md`, `reports/qa/extra_archive_review.md`, and latest `STATUS.md`. Next: verify person/event/source information, freeze a defensible split, and review the external test archive before a one-time final evaluation.

## Current checkpoint — 2026-11-14

Latest continuation: use `.\.venv\Scripts\python.exe -m notebook notebooks/fan_jersey_classifier.ipynb` and select `Jersey Fan GPU`. The RTX 4050 CUDA environment works. The executed notebook trained an eight-epoch exploratory ResNet-18 and saved its best checkpoint at epoch 7; validation was 6/14, macro F1 0.433, on the same tiny provisional validation slice as the logistic baseline (6/14, macro F1 0.425). See `reports/modeling/exploratory_cnn.md`. This is not final accuracy. `reports/qa/test_quarantine.md` flags 24 test ZIP entries and leaves 176 metadata-clear but unreviewed. `reports/eda/expanded_event_review.md` records a possible Real Madrid event link and no new verified independent groups. Next: obtain/verify independent person-event groups, freeze a clean split, rerun both models, then one-time evaluate a reviewed test set.

The primary runnable artifact is `notebooks/fan_jersey_classifier.ipynb`; execute it from the repository root with the packages in `requirements-notebook.txt`. It was executed locally on the 70 reviewed crops: all notebook cells completed, the exploratory logistic baseline reproduced 6/14 validation accuracy (0.429) and 0.425 macro F1, and no private sample photos are embedded. ResNet-18 training code is present but gated until person/event groups and a final split are reviewed. New `Downloads/psg.zip` and `real-madrid (1).zip` add zero novel hashes. `Downloads/test-set.zip` has 21 exact training-pool hash overlaps and is locked out of final evaluation. See the newest `STATUS.md` section and `reports/qa/new_archive_review.md`. Docker Engine and in-container checks remain unverified.

## 2026-11-12 update

Ten supplied ZIPs are indexed without extraction at `data/manifests/archive_index.csv`. A direct ZIP image loader and crop path are in place. Host smoke decoded one image per club; 27/27 offline tests pass. Full audit found 2,387 decodable images, three over the pixel cap, and 224 exact duplicate pairs. `data/manifests/archive_review_queue.csv` flags them; 2,163 distinct decodable entries remain **unreviewed candidates**. See `reports/eda/ARCHIVE_REVIEW.md` and `STATUS.md`. The earlier four Commons photos are still the only approved rows. Docker Desktop starts but Engine calls stall, so in-container access and auth volume are unverified. Resume with the Docker check and full-resolution/provenance review; do not freeze a split or train yet.

Agent continuation: 24 full-resolution ZIP examples reviewed (11 plausible fan crops, 11 out of scope, two unclear), with reuse unverified for all. ZIP-backed independent QA and source URL grouping now pass 30/30 host fixture tests. See `reports/eda/candidate_review.md` and `reports/qa/archive_pipeline.md`. The sourcing workstream is searching for clearly reusable examples; no archive row has been approved.

Lead integration added a synthetic eight-class baseline smoke test; the host suite passes 31/31. Docker recovery is documented in `reports/qa/docker_recovery.md`: Desktop and WSL run, but the Engine API stalls, so container/volume checks remain open. No real-data baseline has run.

Three 960px licensed Commons variants were visually reviewed, added and cropped: Real Madrid `commons-49092423` and `commons-68642950` (separate events), Bayern Munich `commons-19516995`. The second Lebanon lead remains pending. The pilot now has 7 approved photos/crops; independent host QA passed integrity and 31/31 fixture tests. PSG and AC Milan remain at zero approved photos, so the split/baseline gate remains closed. See the latest section of `STATUS.md`.

Acquisition export now preserves the seven-row pilot on rerun and rejects conflicting source identities; the host suite passes 32/32. A further 12-preview Commons search did not yield an approvable PSG or AC Milan torso crop. Await recorded permission/consent scope for the supplied ZIPs or additional independently licensed/volunteer photos; see `STATUS.md`. Docker Engine API remains unavailable for in-container checks.

Latest (2026-11-13): the user attested classroom-use permission for all `train_pic` images. A resumed bounded ZIP review produced 24 visually approved fan-jersey entries, three per club, with ZIP-backed source references and torso crops. Combined pilot: 31 approved images/crops; source and crop integrity audits pass, 34/34 host tests pass. See `reports/eda/pilot_feasibility.md` and latest `STATUS.md`. The ZIP groups are provisional URL components with unknown person/event identity, so no split or real-data baseline has been run. Docker Engine still stalls; see `reports/qa/docker_retry.md`.

The split CLI now blocks the 24 provisional `url-` groups; a dry attempt wrote no split. Source and crop verification pass 35/35 host tests and 31-image integrity. Event/person link review is underway in `reports/eda/pilot_event_review.*`.

Updated 2026-11-10. Read this with STATUS.md, DECISIONS.md, reports/qa/QA_REPORT.md, and the handoff before continuing.

## Completed

- Docker image built once with Python, Git, Node.js and Codex CLI; non-root UID 10001, two mounts only, localhost demo binding, 4 CPU/5 GiB limits, and project/auth-volume persistence passed live checks.
- A disposable image with `--gpus all` ran `nvidia-smi` and detected the RTX 4050 (6141 MiB). Compose now requests GPU access; verify it again in the rebuilt workspace container.
- Dataset schema, grouped splits, crop/EDA commands, acquisition scripts, baseline CLI, and independent QA harness exist.
- Offline QA suite passed 26/26 after owners fixed grouped-split and acquisition defects; added demo invalid-input fixtures.
- Commons discovery saved 242 candidate metadata records across eight categories. Accepted reviewed fan photos: zero. An initial four-image original-media pilot received HTTP 429; its rejected rows are saved. No final split, baseline result, CNN result, or slides yet.

## Immediate continuation

1. The rebuilt image is running. Non-root UID, Git in `/workspace`, GPU (`nvidia-smi`), Python imports, mount/port/limit inspection and 26/26 offline tests passed in the actual container.
2. Have the sourcing workstream review the 242 candidates for fan-worn jerseys and actual reuse terms, then download a bounded pilot. Do not count metadata candidates as accepted examples.
3. Produce actual eight-club group counts, reviewed torso crops and an example grid. Freeze grouped splits only after auditing source/person/session links.
4. Run and save the traditional validation benchmark before any CNN implementation, as the rubric requires.
5. Continue the handoff workstreams through model evaluation, local demo, technical slides and final QA. Leonardo owns literature and rehearsal.

The test set remains locked through model selection. Do not invent source counts or metrics.
