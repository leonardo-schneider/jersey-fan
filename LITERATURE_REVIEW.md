# Literature Review

Recognizing a football club from a photo of a fan's shirt sits between three lines of work: **sports video analytics** (jersey numbers and team identity), **transfer learning for image classification**, and **clothing recognition and learning from noisy web data**. This review covers what each contributes and where this project differs.

## 1. Sports vision: jerseys and teams

**Gerke, Müller & Schäfer (2015)** recognized jersey numbers in soccer broadcast video with a CNN. On a semi-automatically annotated set of 8,281 jersey numbers, their best CNN reached a recognition rate of 0.83, against 0.40 for a histogram-of-oriented-gradients + SVM pipeline. This is the same comparison this project makes: learned features against a hand-crafted baseline on jerseys.

**Istasse, Moreau & De Vleeschouwer (2019)** trained a CNN to produce a pixel-wise embedding that is similar for players of the same team and different for opposing teams, on basketball scenes. Because the embedding is not tied to specific kits, it needs no per-game training. This shows team identity can be learned from appearance.

**Koshkina, Pidaparthy & Elder (2021)** separated hockey players into teams with an unsupervised contrastive CNN, reaching 94% accuracy after training on a single frame and 97% within 500 frames. Like Istasse et al., the method splits players into team A and team B within one game; it does not name the team.

**Somers et al. (2024)** introduced SoccerNet Game State Reconstruction, a benchmark and open-source baseline that tracks every player in broadcast football video and recovers position, role, team affiliation and jersey number. Team affiliation there is a side of the pitch (left or right), not a specific club.

**Gap.** All of this work recognizes **players in broadcast video**, and most of it only separates the two teams of one game. None of it names a specific club from a single still photo of a fan in a replica shirt.

## 2. Methods this project builds on

**Color histograms as a baseline.** **Swain & Ballard (1991)** showed that color histograms are a fast cue for recognizing objects that is stable across viewpoint. This is the basis of the benchmark here: a 48-feature RGB histogram with logistic regression. A histogram records which colors appear but not where, so it cannot see a crest, stripes or a sponsor; it scores 0.00 F1 on AC Milan, whose red-and-black stripes look like the other red clubs.

**Pretrained CNN backbones.** **He et al. (2016)** introduced residual networks (ResNet), and **Tan & Le (2019)** introduced EfficientNet, which scales depth, width and resolution together for better accuracy per parameter. Both are compared here; EfficientNet-B0 scored best on validation (macro F1 0.902) with about a third of ResNet-18's parameters (4.0M vs 11.2M).

**How much to fine-tune.** **Kornblith, Shlens & Le (2019)** found that ImageNet accuracy predicts transfer accuracy well, but that fixed ImageNet features transfer less well than fine-tuning, and that on some fine-grained datasets pretraining gave little benefit over training from scratch. This matches the tuning here: a frozen ResNet-18 backbone reached 0.632 validation macro F1, while fine-tuning the whole network reached 0.890. Crests and sponsors are not ImageNet categories, so the deeper features have to adapt.

**Learning from noisy web labels.** **Krause et al. (2016)** showed that large sets of noisily labeled web images can train strong fine-grained classifiers without manual annotation. About 99% of the training images here carry weak labels from archive folder names, plus a small hand-verified set.

**Clothing recognition and domain shift.** **Liu et al. (2016)** (DeepFashion) showed that clothing recognition is hard when shop photos and real-world "street" photos differ, and **Saenko et al. (2010)** showed that classifiers trained on web images degrade on photos from a different camera domain. This is why the test set here is a separately collected archive of 201 photos, hash-checked against all training images and scored once.

## 3. How this project differs

| | Prior sports work | This project |
|---|---|---|
| Target | Team A vs team B in one game, or jersey number | One of eight named clubs |
| Subjects | Players in broadcast video | Fans in replica shirts |
| Input | Video frames, fixed camera setups | Single still photos, uncontrolled light and pose |
| Labels | Manually annotated | Weak web labels plus a hand-verified subset |
| Evaluation | Within-benchmark splits | 201 independently collected photos, scored once |

## References

1. Gerke, S., Müller, K., & Schäfer, R. (2015). Soccer jersey number recognition using convolutional neural networks. *IEEE International Conference on Computer Vision Workshops (ICCVW)*, 734–741. https://doi.org/10.1109/ICCVW.2015.100
2. Istasse, M., Moreau, J., & De Vleeschouwer, C. (2019). Associative embedding for team discrimination. *IEEE/CVF Conference on Computer Vision and Pattern Recognition Workshops (CVPRW)*. https://doi.org/10.1109/CVPRW.2019.00303
3. Koshkina, M., Pidaparthy, H., & Elder, J. H. (2021). Contrastive learning for sports video: Unsupervised player classification. *CVPR Workshops*, 4528–4536. https://doi.org/10.1109/CVPRW53098.2021.00510
4. Somers, V., Joos, V., Cioppa, A., Giancola, S., et al. (2024). SoccerNet Game State Reconstruction: End-to-end athlete tracking and identification on a minimap. *CVPR Workshops*, 3293–3305. https://arxiv.org/abs/2404.11335
5. Swain, M. J., & Ballard, D. H. (1991). Color indexing. *International Journal of Computer Vision*, 7(1), 11–32.
6. He, K., Zhang, X., Ren, S., & Sun, J. (2016). Deep residual learning for image recognition. *CVPR*. https://arxiv.org/abs/1512.03385
7. Tan, M., & Le, Q. V. (2019). EfficientNet: Rethinking model scaling for convolutional neural networks. *ICML*. https://arxiv.org/abs/1905.11946
8. Kornblith, S., Shlens, J., & Le, Q. V. (2019). Do better ImageNet models transfer better? *CVPR*. https://arxiv.org/abs/1805.08974
9. Krause, J., Sapp, B., Howard, A., Zhou, H., Toshev, A., Duerig, T., Philbin, J., & Fei-Fei, L. (2016). The unreasonable effectiveness of noisy data for fine-grained recognition. *ECCV*. https://arxiv.org/abs/1511.06789
10. Liu, Z., Luo, P., Qiu, S., Wang, X., & Tang, X. (2016). DeepFashion: Powering robust clothes recognition and retrieval with rich annotations. *CVPR*.
11. Saenko, K., Kulis, B., Fritz, M., & Darrell, T. (2010). Adapting visual category models to new domains. *ECCV*.
