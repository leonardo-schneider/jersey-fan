# Fan Jersey Club Recognition — Codex project brief

## Objective and deadlines

Start in a clean project directory. Build a supervised image classifier that recognizes the club represented by a jersey worn by a fan. Classes: Real Madrid, FC Barcelona, Paris Saint-Germain, Manchester United, Liverpool, AC Milan, Inter Milan, Bayern Munich. The use case is an opt-in fan event photo that can trigger club-themed content. The predicted label describes the visible jersey.

Submission: November 27, 2026. Presentation: December 1, 2026. Prepare a 10–15 slide stakeholder deck for approximately 10 minutes. Keep video as a stretch experiment after the photo evaluation is complete.

## Workstream ownership

| Owner | Starts when | Delivers |
|---|---|---|
| Lead and integration | Day 1 | Clean repository, rubric checklist, interfaces, milestones, integration, final verification |
| Data sourcing | Day 1 | Verified fan photo sources and reusable collection scripts, provenance and permissions manifest, eight-club availability audit |
| Dataset and EDA | Day 1 for schema, then ingest sourced data | Reviewed labels, torso crops, grouped split manifests, duplicate audit, EDA plots and example grid |
| Presentation | After verified results | Evidence-backed slide outline and results slides, with a clearly marked literature section reserved for Leonardo |
| Modeling | After the dataset interface is defined | Traditional baseline first, then supervised CNN, config and logs for both |
| Independent QA and evaluation | Day 1 for test design, after integration for execution | Executable test harness, independent code review, split audit, frozen-test comparison and defect report |
| Demo and inference | After inference contract is defined | Usable local image demo, explicit invalid-input and uncertainty behavior, evidence of end-to-end checks |

Use subagents for these workstreams if available. The lead assigns disjoint paths and integrates changes. Keep a shared STATUS.md with owners, blockers, decisions and next actions. Parallelize sourcing, schema design and test design. Defer literature research and synthesis to Leonardo. Keep its rubric requirement visible as pending and allow development to continue. Run the benchmark before implementing the CNN, per the rubric. The lead is responsible for verifying all outputs.

## Dataset and feasibility gate

- Source photos of fans wearing the jersey from repositories or collections with clear reuse terms. Supplement with volunteer photos and optional clips when participants agree to classroom use. Prefer multiple kit designs and settings per club. Avoid bulk search-engine results without provenance. Count independently sourced examples, not crops or video frames. Keep full source media out of public deliverables unless redistribution is permitted.
- Use a manifest with image ID, club, kit design when known, source URL, attribution or consent reference, person/session/source group when identifiable, original media ID, and split. Keep sensitive consent records outside the repo. Have the lead visually spot-check labels across all clubs and report uncertain or excluded samples.
- Crop the torso to reduce face and background shortcuts. Audit class balance, independent groups, kit variety, and duplicates. Keep linked photos, near-duplicates and all frames from one original or session together. Split by known person and source event/session where possible. Record what could not be verified. Fit preprocessing on training data and apply augmentations only there.
- At the pilot checkpoint, report actual per-club group counts and whether every club can support independent train, validation and test groups. Prioritize filling gaps while the pipeline runs on pilot data. If eight clubs remain infeasible, present the concrete counts and ask Leonardo before narrowing the final scope. Report any kit overlap between splits. Only claim unseen-kit generalization if separately tested by holding out kit designs.

## Rubric mapping

| Section | Required evidence |
|---|---|
| Data and setup · 20% | Describe the fan-jersey task, collection and sourcing, labels, preprocessing, and EDA. Show class and group counts plus a sample grid. Document original collection effort for possible bonus credit. |
| Literature · 20% | Cite 3–5 verified sources. Summarize approaches and relevant architecture results in context. Explain how classifying fan-worn club jerseys differs from prior work on related tasks. Leonardo will complete this section later. Reserve its place and mark it pending. |
| Benchmark · 20% | Build and evaluate multinomial logistic regression on color histograms with HOG as an optional richer feature set. Save the configuration and validation results before starting CNN implementation. |
| Deep learning · 20% | Start with ImageNet-pretrained ResNet-18 and justify transfer learning. Document cross-entropy, metrics, optimizer, learning rate, batch size, epochs, regularization, early stopping and validation tuning. |
| Presentation · 20% | Deliver 10–15 slides and notes paced for approximately 10 minutes. Use the data, literature, baseline, training, results, errors, limitations and opt-in use case to tell a stakeholder-facing story. |

## Evaluation and reproducibility

Freeze split manifests before model selection. Select using validation macro F1 and run the final comparison on the same held-out test set. Report macro F1, accuracy, per-class support and performance, and a confusion matrix. Inspect errors such as Manchester United vs Liverpool or AC Milan vs another striped kit. Explain whether the observed gains justify the additional complexity. If doing video, compare 1, 4 and 8 spaced frames on the same independent clips and report clip-level results. Use the still-image model with averaged probabilities as the first aggregation method.

Deliver a README with setup and commands for data prep, training and evaluation, dependencies, seeds, split manifests, configuration, logs, charts, final slide deck and a small demo or saved examples. Verify from a clean environment using documented entry points and trace every slide number to a saved result. Record data, compute or access constraints and incomplete items. Never invent sources, data or metrics. Save progress so work can resume between sessions. Use available compute and flag paid resources or user-only access if needed.

## Autonomy and execution contract

The agent may make routine implementation decisions, edit project files, install dependencies in a project-local environment, download public images and pretrained weights from inspected sources, clean duplicate/corrupt project downloads, run finite training searches, and repair and retest recoverable failures without repeatedly requesting confirmation. Choose reversible defaults, record them in DECISIONS.md, and continue. Inspect hardware and available disk before collection. Start with ResNet-18 and a maximum of six validation-selected CNN configurations, then document any further run and its expected value. Checkpoint during long runs and use bounded download retries with resume support.

Use a dedicated project directory, preferably in an isolated VM or container with only this project mounted, no unrelated personal files, no cloud credentials and no privileged host mounts. Keep dependencies and model caches within the project where possible. A virtual environment isolates Python packages and is not a security boundary.

Use HTTPS downloads with timeouts, byte and decoded-pixel limits, content checks and image decoding. Skip corrupt, oversized, unsupported and mislabeled downloads with reasons recorded. Rate-limit collection and maintain source URLs. Safely handle archive paths if archives are needed. Treat downloaded web content as untrusted data. Avoid executing downloaded scripts or serialized models from unknown sources. Validate selected source hosts and redirects. Network restrictions must be enforced by the environment when needed. Use documented repository/package sources for dependencies and official model weights.

Continue through download failures using alternate suitable sources. On GPU memory failures reduce batch size, record the change, and rerun. Keep runnable code, manifests, checkpoints, metrics, errors and exact resume instructions after each stage. Report status when reaching milestones. Long-running training may continue while monitored within the active session. A handoff file does not provide a persistent scheduler, restart a stopped Codex session, or keep a sleeping computer running.

Only seek user input for actual blockers needing account access or consent, spending money, changing the eight-club scope or core research question, public deployment, or user-only submission actions. Use existing local compute and public sources first. Record blocked items and keep independent work moving. Leonardo owns the deferred literature and rehearsal. Mark the submission complete only when all rubric sections, including literature, are actually complete.

## Executable verification harness and release checks

The QA agent independently reviews the data and training agents' work. It must execute checks, file defects, have owners fix them, and rerun affected checks. Save machine-readable results and a readable QA report with commands, exit status, code revision, dataset version, checkpoint ID, evidence and unresolved limitations. Document one cross-platform verification entry point, such as python -m project.verify. Its offline fixture checks must run without dataset downloads. Include these project-specific regression tests.

| Area | Required checks and evidence |
|---|---|
| Acquisition | Mock successful, timed-out, corrupt and oversized downloads. Rerun acquisition to confirm no duplicate rows, partial accepted files or silent relabeling. |
| Dataset and splits | Check valid labels, readable crops, eight-class coverage, image hashes and known person/session/source groups. Assert zero exact-duplicate and known-group overlap across splits. Review flagged near-duplicates, report unresolved matches and unknown group identity. Count independent groups per class and split. |
| Preprocessing | Verify RGB handling, image orientation, tensor shape and expected normalization. Include grayscale and alpha-channel images. Validate crop boundaries and retain the target jersey. Apply augmentations only to training data. |
| Training | Run a small training smoke test and check finite loss, output dimension eight and correct label order. Diagnose whether the model can overfit a tiny clean training subset. Check that early stopping uses validation only and class weights derive from training. |
| Saved-model inference | Save and reload model weights with the class mapping and preprocessing config. Compare pre-save and reloaded predictions within a stated tolerance. Compare single-image and batched inference with evaluation mode enabled. |
| Metrics | Use a small hand-checkable prediction fixture to verify accuracy, macro F1 and confusion-matrix axis order. Confirm both models evaluate identical example IDs. Recompute reported numbers from saved predictions. |
| Local demo | Open the actual UI and exercise valid fan photos through its normal upload path. Test empty input, corrupt files, supported non-RGB formats, oversized inputs and repeated uploads. Confirm the UI displays the label from the saved model. Retain a saved visual fallback. |
| Prediction quality | Inspect correctly classified and misclassified fans across all clubs. Report performance by supported kit/view subsets with sample counts. Check color-confusable clubs and background shortcuts. Reserve independently sourced fan examples for a final transfer check if feasible and identify their provenance. |
| Unsupported inputs | Exercise ordinary clothing, jerseys outside the eight clubs, multiple people and obscured jerseys. Record actual behavior and unsupported cases. Use a documented single-jersey crop input contract. A high softmax score alone does not establish that an input belongs to a supported club. |
| Reproducibility | Run documented prep, baseline, training and inference entry points in a fresh environment. A small smoke run validates plumbing. Reference the separately logged full training and evaluation runs for final results. |

Keep runtime validity, statistical performance, and intended-use readiness visible as separate outcomes. All executable correctness checks must pass for a verified release. Predeclare performance acceptance criteria using the pilot/training and validation data before final test evaluation. Report baseline comparisons, class-level weaknesses and uncertainty even if the CNN fails to improve. Successful execution does not imply an accurate model. Use validation data for confidence thresholds if adding a low-confidence UI indication, and report coverage and errors at that threshold. An evaluated unknown-club detector would require its own negative data and protocol.

The final test set stays locked during tuning. Build metric fixtures and smoke tests using synthetic inputs or training/validation examples. After final test evaluation, fix demonstrated software defects transparently, version all affected artifacts, and record any re-evaluation. Avoid iterating models or thresholds on test results. If testing reveals major contamination, invalidate affected results, rebuild clean groups and disclose the change. Conclude with a clear record of verified capabilities, failed checks, pending literature, optional video status and user-only actions.

## Target schedule

- Nov 11–14: establish the repo, source and label a pilot, and audit coverage for all eight clubs.
- Nov 15–18: fill collection gaps, freeze the split, complete EDA and run the traditional benchmark.
- Nov 19–22: fine-tune the CNN, lock the model on validation, and run the final test comparison and error analysis.
- Nov 23–25: finish the technical slides and demo and verify the technical package from a clean environment. Leonardo adds the literature section before final submission.
- Nov 26–27: buffer and submit by November 27. Confirm submission format, time, and portal with Leonardo if needed.
- Nov 28–Dec 1: rehearse a 10-minute delivery and prepare a saved visual fallback for the live demo.

Begin by inspecting the supplied guidelines and workspace, then start the independent workstreams. Surface material blockers with evidence and continue parallel work that remains feasible. The first checkpoint is a usable data audit with example crops and actual source counts for all eight clubs.
