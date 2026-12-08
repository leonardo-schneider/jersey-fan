# Rubric evidence checklist

| Section | Required artifact | Current state |
|---|---|---|
| Data and setup (20%) | Provenance/permission manifest, reviewed labels, torso crops, eight-class counts, EDA grid | Schema and collection code exist; zero reviewed images |
| Literature (20%) | 3–5 verified cited sources, related architectures and task difference | Reserved for Leonardo; pending |
| Benchmark (20%) | Multinomial logistic regression on color histograms, validation results saved before CNN implementation | Code exists; no reviewed dataset or run |
| Deep learning (20%) | Pretrained ResNet-18, training choices, validation selection, same frozen test comparison | Pending baseline gate |
| Presentation (20%) | 10–15 stakeholder slides with notes and traceable figures | Pending verified results and Leonardo's literature |

## Release gates

- Freeze split manifests after auditing known person/session/source groups and exact/near duplicates.
- Predeclare model acceptance criteria from training/validation data before the final test set is opened.
- Evaluate benchmark and CNN on identical held-out IDs; save predictions, macro F1, accuracy, per-class support/performance, and confusion matrix.
- Separate executable correctness, measured performance, and intended-use readiness in the final report.
- Record unsupported inputs and actual demo behavior; a softmax score alone does not prove the jersey is among the eight clubs.
- Require every offline and integrated executable QA check to pass before calling the technical release verified.
