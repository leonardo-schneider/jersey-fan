# Decisions

## 2026-11-10

- Use Docker Desktop's Linux engine and a project-only bind mount at `/workspace` for durable code, downloads, caches, logs and checkpoints.
- Use a separate named Docker volume for `CODEX_HOME`; do not mount host authentication files.
- Run as UID/GID 10001, bind the demo host port to `127.0.0.1`, drop Linux capabilities, and apply `no-new-privileges`.
- Cap the container at four CPUs and 5 GiB RAM based on Docker's 16 CPUs and 7.6 GiB available memory. Host C: free space was 65.6 GB.
- Request the host RTX 4050 through Docker Compose. A disposable container confirmed `nvidia-smi` sees all 6141 MiB of VRAM. Defer CUDA PyTorch installation and CNN work until the traditional benchmark has been evaluated.
- Pin Codex CLI to the verified 0.167.1 build by default; override `CODEX_VERSION` deliberately when updating.
- Keep source photo counts at zero until actual fan-worn images are visually reviewed and their reuse terms recorded.
- Reserve literature synthesis and rehearsal for Leonardo as directed in the handoff.

## 2026-11-12

- Preserve all ten supplied ZIP archives in `train_pic/` as raw inputs. Read individual members in place and store only references plus metadata in `data/manifests/archive_index.csv`.
- Keep all archive entries pending. The archive README describes a mix of fan photos and product shots, and its manifest does not establish licenses, person/session groups, or visual review status. Apply the existing approval, crop and grouped split gates before training.
- Reuse the existing Docker container when Engine is available; its host VHDX is under `C:\Users\leona\AppData\Local\Docker\wsl\disk\docker_data.vhdx`. Do not build or copy the full ZIP dataset into an image or volume.
- When four licensed Commons originals returned HTTP 429, use bounded 960px Commons variants for visual review and pilot crops. Record the variant URL and SHA-256 beside each accepted image; retain the original file page for license attribution. Treat different views of the same Lebanon supporter event as one group.

## User dataset attestation — 2026-11-13 UTC

- In this conversation, the user answered that they have permission or consent to use the supplied `train_pic` photos for classroom model training and presentation, and clarified that it covers **all images** in the ZIPs. Use the reference `user-attestation-2026-11-13-all-train-pic` in selected manifest rows. No separate document or individual rights record was supplied; keep the original source URL and provenance in the candidate log. This attestation is limited to the stated classroom use and does not authorize publishing the raw photos.
- Continue to require a visible fan-worn target-club jersey, a reviewed torso crop, and conservative source/person/event grouping before approving any ZIP entry. Folder labels and permission alone do not establish image suitability or independent examples.
- Treat URL-derived `source_group` values as provisional. The dataset split function refuses to freeze approved rows whose group still begins `url-`; replace those IDs only after an evidence-backed person/event review. This keeps the three-image PSG and AC Milan pilot from yielding an apparently valid but unsubstantiated held-out test set.
- Allow an explicit `--exploratory-provisional` split solely for plumbing and data-feasibility checks. A 70-image URL-group pilot split and logistic baseline were saved before CNN implementation; its validation metric is not the independent final benchmark. The eight provisional test rows remain untouched.

## New extra ZIPs — 2026-11-14

- The user's current request supplied eight new club ZIPs in Downloads for continued class-project work. Record the scoped reference `user-provided-2026-11-14-extra-zips-class-project` on visually selected rows. This is evidence of the user's request to use those files in this project, not a claim about depicted-person consent, original image provenance, license or public redistribution rights. Keep raw images and previews out of GitHub.
- Hardlink the new ZIPs into `train_pic/` on the same drive. This gives the existing ZIP loader project-relative paths without extraction or a second 531 MB copy. Keep the originals intact.
- Treat the 1,600 filename labels as pending. Promote only 13 lead-reviewed adult fan-jersey crops. Use blank source URLs and `provisional-extra-*` source groups because no embedded manifest or person/event metadata exists. The final split gate refuses these provisional groups.
- Preserve all 14 v1 validation and eight internal test IDs in exploratory v2; add the 13 selected extras to training only. Run both baseline and CNN in the Jupyter notebook on the same v2 partition, report results as exploratory, and leave the test rows untouched.

## Broad weak-label experiment — 2026-11-16 recovery

- Honor the user's request to try all available ZIP examples as a **separate exploratory weak-label experiment**. Keep `source.csv` and `cropped.csv` limited to visually reviewed fan jerseys. Build only a paths/labels/hash index for pending raw images; exclude exact duplicates, decoder failures, fixed validation/test hash or source-URL links, and four documented age-sensitive holds. Do not extract ZIPs.
- Use 224-pixel letterbox padding to preserve aspect ratio, training-only augmentation, a pretrained ResNet-18 and validation macro F1 checkpoint selection. Cache only padded 224-pixel images in memory after first decode; raw media and the index remain unchanged.
- The broad frozen-head run did not improve validation (macro F1 0.308 versus 0.488 for the reviewed-crop v2 CNN). A padding-only evaluation of the reviewed checkpoint yielded 0.433, so do not attribute the broad drop to labels alone. Run at most one bounded filtered, reviewed-weighted last-block follow-up on the same 14 validation IDs, then prioritize data quality and independent groups over repeated tuning on this tiny slice.
